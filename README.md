# vamp_mongodb

A small Blood 0.0.24 document connector for MongoDB. Store, fetch, replace or remove a record by its exact string ID. Use a dedicated collection of application documents with the shape `{ "_id": "catalog:42", "value": ... }`. Replacing a record replaces the entire document. Keep existing collections with other schemas separate.

## Install

Install the 64-bit MongoDB C Driver 2.x development libraries (`libmongoc2` and `libbson2`) on the build and runtime hosts. Review the native dependency before granting FFI access. The connector is implemented in Blood. The native library can open network connections and read system configuration outside Blood's capability checks.

```sh
blood pkg add github:maplepreneur/vamp_mongodb@v0.0.1 --allow-ffi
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

This synchronous connector creates a client per operation. Use it in a worker with bounded concurrency. There is no pool, automatic retry policy in the adapter, multi-document transaction, change stream or SQL migration layer. Driver defaults still apply. This release was tested with MongoDB 8 on Linux x86-64. Managed MongoDB-compatible services require their own compatibility tests.

## Verify

```sh
blood check --frozen
blood lint
blood test --engine native
```

For the live case set `VAMP_TEST_MONGO_PORT` to an isolated disposable MongoDB server on loopback. It writes and deletes a fixed test record in `vamp_mongodb_tests.scratch`. The test skips without that variable. The suite also checks failure on an unavailable server and quoted IDs.
