# ForwardedSettings

When reading settings from a configuration file section, configuration options are interpreted as follows.  
The name of the section itself (`ForwardedSettings` below) is arbitrary; the implementation chooses which name to use.  

Because these settings are used to configure [ForwardedHeadersOptions](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.builder.forwardedheadersoptions?view=aspnetcore-11.0), please refer to that documentation as well.  

```json
{
    // …
    "ForwardedSettings": {
        "ClearDefaultNetworks": true,
        "ForwardedHeaders": "XForwardedFor, XForwardedProto",
        "ForwardLimit": 1,
        "KnownNetworks": [ "192.168.1.0/24" ],
        "KnownProxies": [ "192.168.1.100" ],
        "AllowedHosts": [ "*.myserver.localhost" ],
        "RequireHeaderSymmetry": true,
        "ForwardedForHeaderName": "X-Forwarded-For",
        "ForwardedHostHeaderName": "X-Forwarded-Host",
        "ForwardedProtoHeaderName": "X-Forwarded-Proto",
        "ForwardedPrefixHeaderName": "X-Forwarded-Prefix"
    },
    // …
}

```

| Key Name | Type | Description |
| --- | --- | --- |
| `ClearDefaultNetworks` | `boolean` | When `true`, clears default accepted network values (such as loopback addresses) before adding `KnownNetworks` or `KnownProxies`. |
| `ForwardedHeaders` | `string` | Specifies the forwarded headers to process as a comma-separated list. |
| `ForwardLimit` | `number` | Sets the maximum number of trusted proxy hops to traverse when processing headers. A negative value means no limit. |
| `KnownNetworks` | `string[]` | Specifies trusted networks in CIDR notation that are allowed to supply forwarded headers. |
| `KnownProxies` | `string[]` | Specifies IP addresses of trusted reverse proxies that are allowed to supply forwarded headers. |
| `AllowedHosts` | `string[]` | Specifies a list of allowed hostname patterns (wildcards supported). |
| `RequireHeaderSymmetry` | `boolean` | When `true`, validates consistency and symmetry across forwarded headers (such as matching header counts) and rejects mismatches. |
| `ForwardedForHeaderName` | `string` | Specifies the HTTP header name used to retrieve the client's source IP address. |
| `ForwardedHostHeaderName` | `string` | Specifies the HTTP header name used to retrieve the original request host. |
| `ForwardedProtoHeaderName` | `string` | Specifies the HTTP header name used to retrieve the original request protocol (`http` / `https`). |
| `ForwardedPrefixHeaderName` | `string` | Specifies the HTTP header name used to retrieve the base path (prefix) under a reverse proxy. |
