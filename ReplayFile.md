# Class: ReplayFile

## Implements

- `FileStat`

## Table of contents

### Properties

- [\_content](../wiki/ReplayFile#_content)
- [\_data](../wiki/ReplayFile#_data)
- [\_onDidChangeContent](../wiki/ReplayFile#_ondidchangecontent)
- [onDidChangeContent](../wiki/ReplayFile#ondidchangecontent)

### Accessors

- [content](../wiki/ReplayFile#content)
- [ctime](../wiki/ReplayFile#ctime)
- [data](../wiki/ReplayFile#data)
- [fileName](../wiki/ReplayFile#filename)
- [label](../wiki/ReplayFile#label)
- [mtime](../wiki/ReplayFile#mtime)
- [origUri](../wiki/ReplayFile#origuri)
- [originalContent](../wiki/ReplayFile#originalcontent)
- [size](../wiki/ReplayFile#size)
- [type](../wiki/ReplayFile#type)
- [uri](../wiki/ReplayFile#uri)

### Methods

- [revert](../wiki/ReplayFile#revert)

## Properties

### \_content

• `Protected` **\_content**: `string`

___

### \_data

• `Protected` **\_data**: [`ReplayFileData`](../wiki/ReplayFileData)

___

### \_onDidChangeContent

• `Protected` **\_onDidChangeContent**: `EventEmitter`<[`ReplayFileChangeEvent`](../wiki/ReplayFileChangeEvent)\>

___

### onDidChangeContent

• **onDidChangeContent**: `Event`<[`ReplayFileChangeEvent`](../wiki/ReplayFileChangeEvent)\>

## Accessors

### content

• `get` **content**(): `string`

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

### ctime

• `get` **ctime**(): `number`

#### Returns

`number`

#### Implementation of

FileStat.ctime

___

### data

• `get` **data**(): [`ReplayFileData`](../wiki/ReplayFileData)

#### Returns

[`ReplayFileData`](../wiki/ReplayFileData)

___

### fileName

• `get` **fileName**(): `string`

#### Returns

`string`

___

### label

• `get` **label**(): `string`

#### Returns

`string`

___

### mtime

• `get` **mtime**(): `number`

#### Returns

`number`

#### Implementation of

FileStat.mtime

___

### origUri

• `get` **origUri**(): `Uri`

#### Returns

`Uri`

___

### originalContent

• `get` **originalContent**(): `string`

#### Returns

`string`

___

### size

• `get` **size**(): `number`

#### Returns

`number`

#### Implementation of

FileStat.size

___

### type

• `get` **type**(): `FileType`

#### Returns

`FileType`

#### Implementation of

FileStat.type

___

### uri

• `get` **uri**(): `Uri`

#### Returns

`Uri`

## Methods

### revert

▸ **revert**(): `void`

#### Returns

`void`
