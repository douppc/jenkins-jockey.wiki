# Class: ReplayFile

A file included in a job replay.

**`Remarks`**

These files can be retrieved from [getFiles](../wiki/replay#getfiles) and represent each of the files that can be
modified when running the replay for the active build.

Each `ReplayFile` is effectively two files:
- current content: a file is provided at the URI provided by the [uri](../wiki/ReplayFile#uri) property that
  represents the current content of the file that will be submitted when the next replay is triggered.
- original content: a file is preovided at the URI provided by the [origUri](../wiki/ReplayFile#origuri) property that
  represents the original content of the file from the previous build.

These URIs can then be used to view the respective content, view diffs, etc.

## Table of contents

### Events

- [onDidChangeContent](../wiki/ReplayFile#ondidchangecontent)

### Accessors

- [content](../wiki/ReplayFile#content)
- [data](../wiki/ReplayFile#data)
- [fileName](../wiki/ReplayFile#filename)
- [label](../wiki/ReplayFile#label)
- [origUri](../wiki/ReplayFile#origuri)
- [originalContent](../wiki/ReplayFile#originalcontent)
- [uri](../wiki/ReplayFile#uri)

### Methods

- [revert](../wiki/ReplayFile#revert)

## Events

### onDidChangeContent

• **onDidChangeContent**: `Event`<[`ReplayFileChangeEvent`](../wiki/ReplayFileChangeEvent)\>

Event fired when the content or original content of this file changes.

## Accessors

### content

• `get` **content**(): `string`

The current content of the file.

#### Returns

`string`

• `set` **content**(`c`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `c` | `string` |

#### Returns

`void`

___

### data

• `get` **data**(): [`ReplayFileData`](../wiki/ReplayFileData)

The representation of the file retrieved from the API.

#### Returns

[`ReplayFileData`](../wiki/ReplayFileData)

___

### fileName

• `get` **fileName**(): `string`

The name of the file with the appropriate extension (<whatever>.groovy).

#### Returns

`string`

___

### label

• `get` **label**(): `string`

The label used to display the file in the tree, if relevant.

#### Returns

`string`

___

### origUri

• `get` **origUri**(): `Uri`

The URI that can be used to access the contents of the file from the previous build.

#### Returns

`Uri`

___

### originalContent

• `get` **originalContent**(): `string`

The content of the file from the previous build.

#### Returns

`string`

___

### uri

• `get` **uri**(): `Uri`

The URI that can be used access the curent contents of the file.

#### Returns

`Uri`

## Methods

### revert

▸ **revert**(): `void`

Reverts the current content of the file back to the original content from the previous build.

#### Returns

`void`
