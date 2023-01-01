# Class: IncrementalLogData

The data for an incremental log request from the API endpoint.

## Table of contents

### Accessors

- [data](../wiki/IncrementalLogData#data)
- [more](../wiki/IncrementalLogData#more)
- [offset](../wiki/IncrementalLogData#offset)

## Accessors

### data

• `get` **data**(): `string`

The current chunk of log data, which could be empty if nothing was written since the last poll.

#### Returns

`string`

___

### more

• `get` **more**(): `boolean`

True if the build is still producing data, false otherwise.
This is useful to stop polling since there won't ever be any more data when this is false.

#### Returns

`boolean`

___

### offset

• `get` **offset**(): `number`

The offset to give for the next fetch of data.

#### Returns

`number`
