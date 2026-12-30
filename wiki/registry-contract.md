# Registry contract

| Output | Meaning |
| --- | --- |
| `registryVersion` | Registry metadata format version |
| `hanixContract` | Core schema and supported systems |
| `hanixApps.<name>` | Versioned application metadata |
| `nixosModules.<name>` | Native NixOS module exports |
| `checks.<system>` | Evaluation and disposable VM checks |

Each app record includes schema and contract versions, stable ID, title,
description, upstream version, source revision, instance ID, supported systems,
capabilities and module export. Incompatible versions and duplicate IDs must
fail evaluation rather than being silently ignored.

The generated app manifest also includes `portal.embeddable`. The registry sets
it only for apps whose deployed route is explicitly configured to permit
framing from the HaNix Portal origin. Portal still applies the user's app grant before exposing
an app; this field only selects the in-portal presentation for an authorized
app. Apps that send restrictive `X-Frame-Options` or `frame-ancestors` policy
remain non-embeddable until their owning app is deliberately configured to
allow the Portal origin.

The current fixture contains a reference app, NFS provider, PostgreSQL provider
and ingress provider. Providers are independently tested and are not mandatory
core dependencies.
