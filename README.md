# Azure SDK for Xo

A community Azure SDK for the Xo language. Not affiliated with or
endorsed by Microsoft. Microsoft and Azure are trademarks of the
Microsoft group of companies.

## Coverage

What this repo ports of Go's `github.com/Azure/azure-sdk-for-go/sdk`,
checked against Go's own code (full table:
[docs/reports/azure-go-coverage.md](docs/reports/azure-go-coverage.md)):

- **ARM (resource manager): 330 of Go's 331 modules Go-verified.**
  Every module is generated from the spec Go's own release pins, and
  every call of every client of a Go-verified module is checked against
  a local Go program's requests and results over a fake transport; the
  other one, armvideoanalyzer, compiles (a service Microsoft retired on
  2022-12-01, whose Go release needs pre-1.0 azcore for its vectors).
- **Data plane: 28 of Go's 36 library modules ported** (the other 4
  of its 40 are support and sample modules), each at Go's latest
  release: azcore, azidentity, Storage (blob, Data Lake, files,
  queues), Cosmos DB, Tables, App Configuration, Service Bus, Event
  Hubs, Event Grid, Web PubSub, Key Vault, Monitor query and ingestion,
  Container Registry, Batch, tracing/azotel and Azure OpenAI's Azure
  types. Each is checked against Go's vectors from the released code
  and local fakes.
- **Not ported yet:** azidentity/cache's per-OS protected file (see
  decision [0012](docs/decisions/0012-persistent-token-cache.md)); the
  other 7 are modules Go marks deprecated.
- No test calls Azure: every check runs against fakes and recorded Go
  output.

## Install

Every module is tagged v0.1.0 (the first release, with Xo 0.46.0). Get
the modules your program uses; each requires the root:

    xo get github.com/xo-lang/azure@v0.1.0
    xo get github.com/xo-lang/azure/azidentity@v0.1.0
    xo get github.com/xo-lang/azure/storage/azblob@v0.1.0

Requires Xo 0.45.0 or later. Release notes:
[docs/releases/v0.1.0.md](docs/releases/v0.1.0.md).

## Using a client

Blob Storage with an account key (`storage/azblob`):

```
use github.com/xo-lang/azure/storage/azblob

fn main(os: Os) -> () ! Error {
  let account = os.env.get("AZURE_STORAGE_ACCOUNT") ?? ""
  let key = os.env.get("AZURE_STORAGE_KEY") ?? ""
  let cred = azblob.new_shared_key_credential(account, key)?
  let c = azblob.new_client_with_shared_key_credential(os.net, os.clock, os.rand, "https://${account}.blob.core.windows.net/", cred)
  c.create_container("notes")?
  c.upload_buffer("notes", "a.txt", b"hello", content_type: "text/plain")?
  let d = c.download_buffer("notes", "a.txt")?
  os.stdio.println(d.body.to_str_lossy())
  var pages = c.new_list_blobs_flat_pager("notes", prefix: "a")
  while pages.more() {
    for b in pages.next_page()?.blobs {
      os.stdio.println("${b.name} ${b.content_length}")
    }
  }
  Ok(())
}
```

Every client takes the program's `Net`, `Clock` and `Rand`, and its
calls return a typed error (`azcore.CallErr`). `new_client` takes an
`azidentity` token credential instead of the key, and
`new_client_with_no_credential` a URL that carries a SAS. For Azurite,
the service URL is `http://127.0.0.1:10000/devstoreaccount1` with its
public development account and a `Net` limited to loopback
(`os.net.only(["127.0.0.1", "localhost"])`)
(`scripts/integration-azurite.sh`). A token credential is sent over
plain HTTP only with
`azblob.ClientOptions{insecure_allow_credential_with_http: true}`. Each module's README lists what it
ports.

Design: accepted ([docs/decisions](docs/decisions/README.md),
2026-11-05).

Hand-written code stays only in the core that Go hand-writes too:
azcore, azidentity, the runtime and policies, the ARM extras, and the
service signing. Everything else is generated, and refreshed from Go's
releases by one command
([decision 0011](docs/decisions/0011-refresh-from-go.md)):

    XO_CLI=/path/to/xo scripts/refresh.sh [module dir ...]

It derives each module's row from Go's module, fetches the specs,
regenerates, writes and runs Go's vector program for each module (a
fake transport, no network), runs the tests, and rewrites the coverage
report's status. A failure is fixed in the generator, never in one
module.

Go names that are Xo keywords are renamed: each module's README lists
its renames, and the generated modules add a trailing `_` (`Type` is
`type_`; see [codegen](codegen/README.md)).
