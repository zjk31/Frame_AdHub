# Supplemental snapshots

Each folder contains source-index.zip, objects-*.zip and manifest.json.
The index maps each project and version to relative file paths and SHA-256
content hashes. Extract the matching objects/<hash> entries from the object
archives into the paths listed by the index. Each manifest records archive
checksums. Identical file contents are stored once per supplemental folder.

These are selected source snapshots. Local configuration, signing material,
Git history and most binary dependencies are excluded from public archives.
