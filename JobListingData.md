# Class: JobListingData

The data for a job listing supplied by the container of that job.

## Table of contents

### Accessors

- [className](../wiki/JobListingData#classname)
- [data](../wiki/JobListingData#data)
- [name](../wiki/JobListingData#name)
- [type](../wiki/JobListingData#type)
- [url](../wiki/JobListingData#url)

## Accessors

### className

• `get` **className**(): `any`

The class name for the listing.

#### Returns

`any`

___

### data

• `get` **data**(): `any`

The raw data retrieved from the API end point.

**`Remarks`**

This data has been verified to provide at least the properties defined on this class, but there may be
more data in response that is useful elsewhere.

#### Returns

`any`

___

### name

• `get` **name**(): `string`

The name of the job in the listing.
This can be used for labelling the job without fetching the entire job.

#### Returns

`string`

___

### type

• `get` **type**(): [`JobObjectType`](../wiki/JobObjectType)

The type of the job listing.
This indicates whether the child is a job container or a job. The type is determined from the class on
the listing, using a built-in mapping of class names to listing and a configurable extra list of class
names for those Jenkins Jockey is not aware of. See the documentation for [JobObjectType](../wiki/JobObjectType) for
more details.

#### Returns

[`JobObjectType`](../wiki/JobObjectType)

___

### url

• `get` **url**(): `URL`

The URL for the job in the listing.

#### Returns

`URL`
