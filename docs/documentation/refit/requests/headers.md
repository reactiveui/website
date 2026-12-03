---
Order: 5
description: "A service may need to know which app is calling, which reply format it should send, or which access token to check."
---
# Headers and authorization

[Run the complete page example](https://github.com/reactiveui/refit/blob/main/src/examples/Documentation/Pages/requests-headers/requests-headers.csproj).

A service may need to know which app is calling, which reply format it should send, or which
access token to check. HTTP headers carry those details alongside the request's URL and body.

With Refit, you can declare headers that every call shares and pass changing values with each
method call. This page shows both approaches, including how to obtain an authorization token.

## Build a request with headers

/// steps
1. **Put shared headers on the interface.** `Headers` takes strings such as `Accept: application/json`.
    A method can change or remove a header from the interface.
    Here, `Headers("X-Remove")` removes that header because the string has no value after a colon.

    ```csharp
    [Headers("Accept: application/json", "X-App: Delivery", "X-Remove: old")]
    internal interface IHeaderApi
    {
        [Get("/headers")]
        [Headers("X-Remove")]
        Task<HttpRequestMessage> BuildAsync(
            [Header("X-App")] string app,
            [HeaderCollection] IDictionary<string, string> headers,
            [Authorize] string token,
            [Property("tenant")] string tenant,
            [Property] int page);

        [Get("/header-person")]
        [Headers("Authorization: Bearer")]
        Task<Person> ReadAsync(CancellationToken cancellationToken);
    }
    ```

2. **Use parameters for values that change.** `Header` gives one parameter a header name.
    `HeaderCollection` sends the entries in a dictionary as headers.
    `Authorize` writes the `Authorization` header with the default `Bearer` scheme.

3. **Build the request and inspect the headers.** `api` is a generated `IHeaderApi` created from `httpClient`.
    In your app, get the access token from your authentication service.

    ```csharp
    string accessToken = "ada-access-token";
    using HttpRequestMessage request = await api.BuildAsync("Driver", new Dictionary<string, string> { ["X-Region"] = "north" }, accessToken, "customer-a", 1);
    Console.WriteLine(string.Join(",", request.Headers.GetValues("X-App"))); // Driver
    Console.WriteLine(string.Join(",", request.Headers.GetValues("X-Region"))); // north
    Console.WriteLine(request.Headers.Authorization); // Bearer ada-access-token
    Console.WriteLine(request.Headers.Contains("X-Remove")); // False
    ```
///

Run the complete [header example](https://github.com/reactiveui/refit/blob/main/src/examples/Documentation/Headers/Headers.cs)
to check overrides, removal, token lookup and validation.

## Get a token when sending

Declare an authorization scheme without a token, such as `Headers("Authorization: Bearer")`.
Set `RefitSettings.AuthorizationHeaderValueGetter` to the method that obtains the token.
The generated request calls it before sending. It passes the request and cancellation token to the getter.
The getter returns a `ValueTask<string>`.

```csharp
RefitSettings tokenSettings = new() { AuthorizationHeaderValueGetter = static (_, _) => ValueTask.FromResult("ada-access-token") };
IHeaderApi securedApi = RestService.ForGenerated<IHeaderApi>(httpClient, SampleJsonContext.Default, tokenSettings);
Person person = await securedApi.ReadAsync(cancellationToken); // sends "Authorization: Bearer ada-access-token"
Console.WriteLine(person.Name); // Ada
```

This example uses a supplied `HttpClient` and still invokes the getter.
The getter fills an empty token on a declared scheme. It does not replace a token already on the request.
An empty result removes the authorization header.
Use `Authorize("Basic")` or another scheme name when your service expects that scheme.
The attribute supplies the scheme. Your app supplies a token in the format that scheme needs.

## Header order and validation

Per-call values can override shared headers. A method's headers override its interface's headers.
More specific declarations on an inherited interface take priority over base declarations.
A null dynamic header value removes that header. An empty string is an empty header value.

`RefitSettings.ValidateHeaders` defaults to false. Refit then adds values without .NET's header validation.
True uses .NET validation and can reject an invalid header value.

The [header example](https://github.com/reactiveui/refit/blob/main/src/examples/Documentation/Headers/Headers.cs)
tries the malformed `User-Agent` value `broken(` in both modes. False preserves it; true
throws `FormatException` while building the request, before anything is sent.
Refit strips carriage returns and line feeds from header names and values in both modes.
Content headers belong to the request content. A request without a body cannot carry a content header.

| Attribute or property | Use |
| --- | --- |
| [`Headers(params string[] headers)`](https://github.com/reactiveui/refit/blob/main/src/Refit/HeadersAttribute.cs) / [`Headers`](https://github.com/reactiveui/refit/blob/main/src/Refit/HeadersAttribute.cs) | Shared interface or method headers. |
| [`Header(string header)`](https://github.com/reactiveui/refit/blob/main/src/Refit/HeaderAttribute.cs) / [`Header`](https://github.com/reactiveui/refit/blob/main/src/Refit/HeaderAttribute.cs) | One header value from a method argument. |
| [`HeaderCollection()`](https://github.com/reactiveui/refit/blob/main/src/Refit/HeaderCollectionAttribute.cs) | A header dictionary from a method argument. |
| [`Authorize(string scheme = "Bearer")`](https://github.com/reactiveui/refit/blob/main/src/Refit/AuthorizeAttribute.cs) / [`Scheme`](https://github.com/reactiveui/refit/blob/main/src/Refit/AuthorizeAttribute.cs) | An authorization token from a method argument. |
| `RefitSettings.AuthorizationHeaderValueGetter` | Obtains a missing token before a declared authorized request is sent. |
| `RefitSettings.ValidateHeaders` | Chooses whether .NET validates header values. |

Use [request context](request-context.md) for local values a handler needs.
Those values are not sent as headers or query entries.

## Choose an authorization scheme explicitly

`Authorize()` defaults to Bearer. `Authorize("Basic")` uses Basic and expects your app to supply
the already encoded credentials. This interface also sets context through an interface property.


```csharp
internal interface IContextApi
{
    [Property("tenant")]
    string Tenant { get; set; }

    [Get("/context")]
    [Headers("X-App: Delivery")]
    Task<HttpRequestMessage> BuildAsync([Authorize("Basic")] string token, [Header("X-App")] string? app);

    [Post("/context")]
    Task SaveAsync([Body] Person person, [Property("tenant")] string tenant, CancellationToken cancellationToken);
}
```

Here `api` is a generated `IContextApi`. The token is the Base64 text of `Ada:secret`.
Passing null for `app` removes the static header.

```csharp
api.Tenant = "client-tenant";

using HttpRequestMessage built = await api.BuildAsync("QWRhOnNlY3JldA==", null);
Console.WriteLine(built.Headers.Authorization); // Basic QWRhOnNlY3JldA==
Console.WriteLine(built.Headers.Contains("X-App")); // False

built.Options.TryGetValue(new HttpRequestOptionsKey<string>("tenant"), out string? tenant);
Console.WriteLine(tenant); // client-tenant
```

## Header attribute reference

| Member | Description | Parameters | Returns or value |
| --- | --- | --- | --- |
| [`AuthorizeAttribute(string scheme = "Bearer")`](https://github.com/reactiveui/refit/blob/main/src/Refit/AuthorizeAttribute.cs) | Declares that a method parameter supplies the token for an authorization header. | [string](https://learn.microsoft.com/dotnet/api/system.string) `scheme`: authorization scheme; default `"Bearer"`. | Creates an attribute that applies the scheme to a token parameter. |
| [`AuthorizeAttribute.Scheme`](https://github.com/reactiveui/refit/blob/main/src/Refit/AuthorizeAttribute.cs) | Gets the authorization scheme that Refit places before the token, such as `Bearer` or `Basic`. | None. Read-only. | [string](https://learn.microsoft.com/dotnet/api/system.string) scheme supplied to the constructor. |
| [`HeaderAttribute(string header)`](https://github.com/reactiveui/refit/blob/main/src/Refit/HeaderAttribute.cs) | Maps one method argument to a named request header. | [string](https://learn.microsoft.com/dotnet/api/system.string) `header`: header declaration. | Creates an attribute that maps one method argument to the named request header. |
| [`HeaderAttribute.Header`](https://github.com/reactiveui/refit/blob/main/src/Refit/HeaderAttribute.cs) | Gets the HTTP header name that receives the method argument value. | None. Read-only. | [string](https://learn.microsoft.com/dotnet/api/system.string) header declaration. |
| [`HeaderCollectionAttribute()`](https://github.com/reactiveui/refit/blob/main/src/Refit/HeaderCollectionAttribute.cs) | Marks an argument whose dictionary supplies multiple request headers. | None. | Marker attribute for a header dictionary parameter. |
| [`HeadersAttribute(params string[] headers)`](https://github.com/reactiveui/refit/blob/main/src/Refit/HeadersAttribute.cs) | Declares fixed headers that Refit adds to an interface or method request. | `params` [string[]](https://learn.microsoft.com/dotnet/api/system.string) `headers`: declarations; null becomes an empty array. | Creates shared interface or method headers from the supplied declarations. |
| [`HeadersAttribute.Headers`](https://github.com/reactiveui/refit/blob/main/src/Refit/HeadersAttribute.cs) | Gets the header declarations Refit applies to interface or method requests. | None. Read-only. | [string[]](https://learn.microsoft.com/dotnet/api/system.string) declarations supplied to the constructor. |

Production source: [AuthorizeAttribute.cs](https://github.com/reactiveui/refit/blob/main/src/Refit/AuthorizeAttribute.cs), [HeaderAttribute.cs](https://github.com/reactiveui/refit/blob/main/src/Refit/HeaderAttribute.cs), [HeaderCollectionAttribute.cs](https://github.com/reactiveui/refit/blob/main/src/Refit/HeaderCollectionAttribute.cs), and [HeadersAttribute.cs](https://github.com/reactiveui/refit/blob/main/src/Refit/HeadersAttribute.cs).

`HeadersAttribute.Headers` returns the supplied array, rather than a copy; a null array becomes an empty array.
`HeaderAttribute.Header` and `AuthorizeAttribute.Scheme` store their constructor strings without validation.
