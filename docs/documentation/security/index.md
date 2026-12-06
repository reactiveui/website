# Digital Signature Details

ReactiveUI NuGet packages are author-signed with a Certum code signing certificate. NuGet.org also adds its own repository signature. Use the details below to check that a package came from the ReactiveUI release pipeline.

## Check a package

```shell
dotnet nuget verify --all <package>.nupkg -v detailed
```

The output should show an `Author` signature whose certificate matches the SHA-256 fingerprint below.

## Signing certificate

| Field | Value |
|---|---|
| Subject | `CN=Glenn Andrew Watson, O=Glenn Andrew Watson, C=AU` |
| Issuer | `CN=Certum Code Signing 2021 CA, O=Asseco Data Systems S.A., C=PL` |
| Valid from | 23 May 2026 |
| Valid to | 25 August 2027 |
| SHA-256 fingerprint | `4D2DDD563BC0ECF5C9B438E1CE32E3FCC69DAADAFC2D1BD9CF858FD9E755CFB9` |
| SHA-1 fingerprint | `9605F50C096AC0387DDFFF0259E520D3FAD3A3DB` |

## Timestamp

Signatures are timestamped by Certum's RFC 3161 timestamp service at `http://time.certum.pl`. The timestamp keeps a signature valid after the certificate expires.

## Reporting a vulnerability

See the [security policy](https://github.com/reactiveui/ReactiveUI/security/policy) for how to report a vulnerability privately.
