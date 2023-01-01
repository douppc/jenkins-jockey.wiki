# Class: ServerData

The data for a server supplied by the API endpoint.

## Table of contents

### Accessors

- [data](../wiki/ServerData#data)
- [description](../wiki/ServerData#description)
- [jobs](../wiki/ServerData#jobs)
- [nodeDescription](../wiki/ServerData#nodedescription)
- [nodeName](../wiki/ServerData#nodename)
- [url](../wiki/ServerData#url)

## Accessors

### data

• `get` **data**(): `any`

The raw data retrieved from the API end point.

**`Remarks`**

This data has been verified to provide at least the properties defined on this class, but there may be
more data in response that is useful elsewhere.

#### Returns

`any`

___

### description

• `get` **description**(): `string`

A textual description of the server.

#### Returns

`string`

___

### jobs

• `get` **jobs**(): [`JobListingData`](../wiki/JobListingData)[]

The list of jobs in the root of the server.

#### Returns

[`JobListingData`](../wiki/JobListingData)[]

___

### nodeDescription

• `get` **nodeDescription**(): `string`

The description of the node hosting the server.

#### Returns

`string`

___

### nodeName

• `get` **nodeName**(): `string`

The name of the node hosting the server.

#### Returns

`string`

___

### url

• `get` **url**(): `string`

The URL for the server.

#### Returns

`string`
