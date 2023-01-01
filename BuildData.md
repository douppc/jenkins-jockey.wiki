# Class: BuildData

The data for a build supplied by the API endpoint.

## Table of contents

### Accessors

- [building](../wiki/BuildData#building)
- [data](../wiki/BuildData#data)
- [description](../wiki/BuildData#description)
- [displayName](../wiki/BuildData#displayname)
- [duration](../wiki/BuildData#duration)
- [estimatedDuration](../wiki/BuildData#estimatedduration)
- [fullDisplayName](../wiki/BuildData#fulldisplayname)
- [id](../wiki/BuildData#id)
- [number](../wiki/BuildData#number)
- [result](../wiki/BuildData#result)
- [timestamp](../wiki/BuildData#timestamp)
- [url](../wiki/BuildData#url)

## Accessors

### building

• `get` **building**(): `boolean`

Indicates whether or not the build is currently still building.

#### Returns

`boolean`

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

A description for the build (may be empty).

#### Returns

`string`

___

### displayName

• `get` **displayName**(): `string`

A display name for the build (may be empty).

#### Returns

`string`

___

### duration

• `get` **duration**(): `number`

The duration of the build in seconds.

#### Returns

`number`

___

### estimatedDuration

• `get` **estimatedDuration**(): `number`

The estimated duration of the build in seconds.

#### Returns

`number`

___

### fullDisplayName

• `get` **fullDisplayName**(): `string`

The full display name of the build (may be empty).

#### Returns

`string`

___

### id

• `get` **id**(): `string`

The ID of the build (usually same as the build number)

#### Returns

`string`

___

### number

• `get` **number**(): `number`

The build number.

#### Returns

`number`

___

### result

• `get` **result**(): `string`

The result of the build, only valid if the build is finished.

#### Returns

`string`

___

### timestamp

• `get` **timestamp**(): `number`

The timestamp when the build was triggered.

#### Returns

`number`

___

### url

• `get` **url**(): `string`

The URL for the build.

#### Returns

`string`
