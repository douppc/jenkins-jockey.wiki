# Class: BuildListingData

The data for a build listing supplied by a job.

## Table of contents

### Accessors

- [data](../wiki/BuildListingData#data)
- [number](../wiki/BuildListingData#number)
- [type](../wiki/BuildListingData#type)
- [url](../wiki/BuildListingData#url)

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

### number

• `get` **number**(): `number`

The build number for the build in the listing.
This can be used to label the build before fetching the entirety of the build's data.

#### Returns

`number`

___

### type

• `get` **type**(): [`JobObjectType`](../wiki/JobObjectType)

The type of the listing. There is only one valid type for now.

#### Returns

[`JobObjectType`](../wiki/JobObjectType)

___

### url

• `get` **url**(): `URL`

The URL for the build.

#### Returns

`URL`
