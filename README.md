# vamp_mongodb

A small Blood 0.0.24 document connector for MongoDB. Store, fetch, replace or remove a record by its exact string ID. Use a dedicated collection of application documents with the shape `{ "_id": "catalog:42", "value": ... }`. Replacing a record replaces the entire document. Keep existing collections with other schemas separate.

## Install

The CLI skips the [local setup](https://github.com/VampiricHQ/web/blob/main/CONTRIBUTING.md#extension-setup) prompt because [setup.blood](setup.blood) declares no tasks. Configure the connection and collection in your app.

Install the 64-bit MongoDB C Driver 2.x development libraries (`libmongoc2` and `libbson2`) on the build and runtime hosts. Review the native dependency before granting FFI access. The connector is implemented in Blood. The native library can open network connections and read system configuration outside Blood's capability checks.

```sh
blood pkg add github:VampiricHQ/vamp_mongodb@v0.0.1 --allow-ffi
```

## Store a public catalog entry

At application startup, call `vamp_mongodb.initialize()` once under `provide { vamp_mongodb.Native }`. Call `vamp_mongodb.shutdown()` once after all workers have stopped. Keep this lifecycle outside individual requests. See the [driver initialization contract](https://mongoc.org/libmongoc/current/mongoc_init.html).

```blood
priv fn publish_card(uri: str) -> Option<str>
    needs { vamp_mongodb.Native } fails { vamp_mongodb.Error, std.json.Bad } {
    let cards = vamp_mongodb.Collection { uri: uri.clone(), database: "garden", name: "cards" }
    let card = std.json.decode<std.json.Value>(r#"{"title":"Night garden","published":true}"#)?
    vamp_mongodb.put(cards, "catalog:42", card)?
    vamp_mongodb.get(cards, "catalog:42")?
}
```

Pass a server-owned MongoDB URI from your secret provider, with appropriate TLS, connection and server selection timeouts and acknowledged writes. Authorize access before selecting IDs. Construct values from validated application data. The driver interprets [MongoDB Extended JSON](https://mongoc.org/libbson/current/bson_new_from_json.html) in value fields. Only fixed string IDs become selectors. Do not use arbitrary request documents for application policy.

- `put` uses a [single-document replacement with upsert](https://mongoc.org/libmongoc/current/mongoc_collection_replace_one.html). Last write wins. Values use up to 1 MiB of encoded input including the wrapper.
- `get` returns `.None` when absent and a relaxed Extended JSON string for a stored value, including `"null"`. Driver and decoding failures are separate errors.
- `delete` removes at most one record. Deleting an absent key succeeds.

The three exact-ID helpers create one synchronous client per operation. For repeated queries, the development branch also includes a worker-local collection layer. There is no pool, automatic retry policy in the adapter, multi-document transaction, change stream or SQL migration layer. Driver defaults still apply. This release was tested with MongoDB 8 on Linux x86-64. Managed MongoDB-compatible services require their own compatibility tests.

## Reuse a client in one worker

Use the same initialization and shutdown lifecycle as above. Inside the native provider, give each worker its own `Open` scope. It holds one native client and collection for the entire scope and releases both on exit. Use acknowledged writes. Define filters, fields and updates in application code and never accept query documents from web requests.

```blood
let order: Vec<vamp_mongodb.Order> = [.{ field: "points", descending: true }, .{ field: "id" }]
let all = std.json.decode<std.json.Value>("{}")?
provide { vamp_mongodb.Open(cards) } {
    vamp_mongodb.Documents.index("ranking", order, false)?
    let page = vamp_mongodb.Documents.find(all, order, 0, 10)?
}
```

Order fields name immediate properties inside the stored `value`. Filters and updates use full document paths such as `value.points`. The list of keys preserves the sort priority. Request 1–100 results with an offset of at most 1,000,000. The aggregate encoded result limit is 8 MiB. A cursor returns values as relaxed Extended JSON strings.

`Documents.update_one(key, guard, change)` combines the exact string ID and the supplied condition in one server-side update. It never upserts. An unmatched condition is a successful no-op. Read the resulting state before deciding whether another write is necessary. Keep updates confined to the application’s value fields.

## Verify

```sh
blood check --frozen
blood lint
blood test --engine native
```

For the live case set `VAMP_TEST_MONGO_PORT` to an isolated disposable MongoDB server on loopback. It writes and deletes fixed records in `vamp_mongodb_tests.scratch` and `vamp_mongodb_tests.queries` and creates a ranking index. The test skips without that variable. The suite also checks failure on an unavailable server and quoted IDs.

## Pooled clients and transactions in this working tree

The development API adds a bounded client pool, checked-out sessions and multi-document transactions. These operations require a replica set or a compatible cluster. The examples use a disposable one-member MongoDB 8.0 replica, majority reads and journaled majority writes with retryable writes disabled. The tagged exact-ID version above predates this API.

Install `Native` once around the program. Call `initialize()` before creating pools and call `shutdown()` after every client has returned and all pools have closed. Provide `Pooled(uri, database, capacity)` at process level. A task can provide `Checkout(false)` for normal operations or `Checkout(true)` for a snapshot transaction. The pool accepts 1–64 clients. A full pool reports `.Busy` without waiting.

Inside a checkout use `Session.index`, `Session.find`, `Session.insert`, `Session.get` and `Session.update_one` with server-defined keys and predicates. Call `Session.commit()` explicitly. Leaving a transaction without committing aborts it. A failed write prevents a partial commit. Treat `.UnknownCommit` as an instruction to read the durable application record on a new checkout before deciding whether to retry. See [usage in Nightwire](https://github.com/VampiricHQ/nightwire/tree/5f4dd4a93c2742e842fc3e9961edf0e295928862/mongodb).

To test with a local Docker daemon and cached `mongo:8.0` image, run `(cd replica && blood run replica.main --frozen)`. The [launcher](replica/main.blood) creates and initializes a temporary replica, runs the native tests, and removes the container. Use the supplied loopback port only for this disposable fixture.
