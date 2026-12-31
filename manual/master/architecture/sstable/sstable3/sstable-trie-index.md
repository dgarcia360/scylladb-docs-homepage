<a id="sstable-trie-index"></a>

# SSTable Trie-Based Index (ms/mt/mu format)

The `ms`, `mt` and `mu` formats use a trie-based partition index, replacing the previous
Cassandra 3.0 index format used by `me` and `md`.

## Benefits

Compared to the previous format, the trie-based index provides:

* **Reduced memory footprint** - less in-memory index data per SSTable.
* **Faster partition lookups** - more efficient index traversal.
* **Smaller on-disk index files** - shared key prefixes reduce redundant storage.

## Formats with a Trie-Based Index

`mt`
: The default format.

`mu`
: A variant of `mt` which does not need to keep the chunk offsets of compressed SSTables
  in memory. For details, see [SSTable mu Format](https://docs.scylladb.com/manual/master/architecture/sstable/sstable3/sstable-mu-format.md).

`ms`
: The first format with a trie-based index. It is superseded by `mt` and should not be used:
  its encoding of partition keys in the index cannot represent every valid SSTable.
  Existing `ms` SSTables remain readable. If `sstable_format` is set to `ms`,
  ScyllaDB writes `mt` SSTables instead.

## Configuring the Format

### New Clusters

Starting with ScyllaDB 2026.2, the default `scylla.yaml` sets `sstable_format` to `mt`.
New clusters use the `mt` format unless the configuration is changed.

### Upgraded Clusters

Clusters upgraded from an earlier version continue to use the format specified in their
`scylla.yaml`. If `scylla.yaml` does not specify `sstable_format`, the `mt` format is
used starting with ScyllaDB 2027.1, and the `me` format is used in earlier versions.

To switch to the `mt` format, set the following in `scylla.yaml`:

```yaml
sstable_format: mt
```

To use the `mu` format, set `sstable_format` to `mu` instead.

After the node configuration is updated, newly created SSTables will use the selected format.

Existing SSTables are not automatically converted. They will be rewritten in the selected format
during the next compaction. Conversion can be triggered using `nodetool upgradesstables -a`
after updating the node configuration.

## Related Topics

* [SSTable 3.0 Format in ScyllaDB](https://docs.scylladb.com/manual/master/architecture/sstable/sstable3/sstable-format.md) - overview of 3.x format variants
* [SSTable mu Format (Physical Index Positions)](https://docs.scylladb.com/manual/master/architecture/sstable/sstable3/sstable-mu-format.md)
