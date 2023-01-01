# Class: JobContainerData

The data for a job container supplied by the API endpoint.

## Table of contents

### Accessors

- [data](../wiki/JobContainerData#data)
- [description](../wiki/JobContainerData#description)
- [displayName](../wiki/JobContainerData#displayname)
- [fullDisplayName](../wiki/JobContainerData#fulldisplayname)
- [fullName](../wiki/JobContainerData#fullname)
- [jobs](../wiki/JobContainerData#jobs)
- [name](../wiki/JobContainerData#name)
- [url](../wiki/JobContainerData#url)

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

A textual description for the job container, may be empty.

#### Returns

`string`

___

### displayName

• `get` **displayName**(): `string`

A name that can be used to display the job container in the tree.

#### Returns

`string`

___

### fullDisplayName

• `get` **fullDisplayName**(): `string`

A longer display name that could be used in areas where longer strings can fit.

#### Returns

`string`

___

### fullName

• `get` **fullName**(): `string`

The full name of the job.

#### Returns

`string`

___

### jobs

• `get` **jobs**(): [`JobListingData`](../wiki/JobListingData)[]

The list of child jobs.

#### Returns

[`JobListingData`](../wiki/JobListingData)[]

___

### name

• `get` **name**(): `string`

The name of the job.

#### Returns

`string`

___

### url

• `get` **url**(): `string`

The URL for the job.

#### Returns

`string`
