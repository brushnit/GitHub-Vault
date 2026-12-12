---
type: concept
aliases: []
tags:
  - concept
  - browser-storage
---
# IndexedDB

> [!note] General background
> This definition is general background. It is not taken from the project source.

IndexedDB is a browser database for structured data. It stores large objects such as files and blobs. It is asynchronous and works inside one site origin. `localStorage` is much smaller and holds only strings.

## Used in

- [[local-audio-files]]: `index.html` stores the audio library as blobs.
  - Database name `audio-demo`, version 1, object store `files`.
  - The store uses `keyPath: 'id'` with `autoIncrement: true`. Each record holds `{ file }`.
  - `add()` writes each file in a `readwrite` transaction. It then calls `navigator.storage.persist()` to ask the browser not to evict the data.
  - On start, `getAll()` in a `readonly` transaction restores the library.
  - "Clear library" empties the store and removes the `localStorage` key.
  - Reason: `localStorage` is too small for audio. Position, volume, mute and speed stay in `localStorage` under the key `audio-demo`.
