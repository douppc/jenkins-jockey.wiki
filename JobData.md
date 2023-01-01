# Class: JobData

The data for a job supplied by the API endpoint.

## Table of contents

### Accessors

- [buildable](../wiki/JobData#buildable)
- [builds](../wiki/JobData#builds)
- [color](../wiki/JobData#color)
- [data](../wiki/JobData#data)
- [description](../wiki/JobData#description)
- [displayName](../wiki/JobData#displayname)
- [fullDisplayName](../wiki/JobData#fulldisplayname)
- [fullName](../wiki/JobData#fullname)
- [healthReport](../wiki/JobData#healthreport)
- [name](../wiki/JobData#name)
- [url](../wiki/JobData#url)

## Accessors

### buildable

• `get` **buildable**(): `boolean`

Indicates whether or not the job is buildable.

#### Returns

`boolean`

___

### builds

• `get` **builds**(): [`BuildListingData`](../wiki/BuildListingData)[]

The list of builds for the job.
This can be an empty list.

#### Returns

[`BuildListingData`](../wiki/BuildListingData)[]

___

### color

• `get` **color**(): `string`

The color reported by Jenkins for the job.
This is generally useful to see the status of the latest build for the job.

#### Returns

`string`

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

### description

• `get` **description**(): `string`

The description of the job, which can be empty.

#### Returns

`string`

___

### displayName

• `get` **displayName**(): `string`

The display name for the job, which can be empty.

#### Returns

`string`

___

### fullDisplayName

• `get` **fullDisplayName**(): `string`

The full display name for the job, which can be empty.

#### Returns

`string`

___

### fullName

• `get` **fullName**(): `string`

The full name of the job.

#### Returns

`string`

___

### healthReport

• `get` **healthReport**(): [`HealthReportData`](../wiki/HealthReportData)[]

The health report objects.

#### Returns

[`HealthReportData`](../wiki/HealthReportData)[]

___

### name

• `get` **name**(): `string`

The name of the job.

#### Returns

`string`

___

### url

• `get` **url**(): `URL`

The URL for the job.

#### Returns

`URL`
