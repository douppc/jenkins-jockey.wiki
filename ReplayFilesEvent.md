# Class: ReplayFilesEvent

Event fired when the files in the active replay change.

**`Remarks`**

This event can be used to monitor when files change due to activating a replay or if the files are updated
due the active replay building and encountering new files.

**`See`**

[onDidChangeFiles](../wiki/replay#ondidchangefiles)

## Table of contents

### Accessors

- [addedFiles](../wiki/ReplayFilesEvent#addedfiles)
- [removedFiles](../wiki/ReplayFilesEvent#removedfiles)

## Accessors

### addedFiles

• `get` **addedFiles**(): [`ReplayFile`](../wiki/ReplayFile)[]

The files that have been added since the last event was fired.

#### Returns

[`ReplayFile`](../wiki/ReplayFile)[]

___

### removedFiles

• `get` **removedFiles**(): [`ReplayFile`](../wiki/ReplayFile)[]

The files that have been removed since the last event was fired.

#### Returns

[`ReplayFile`](../wiki/ReplayFile)[]
