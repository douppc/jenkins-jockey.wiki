# Class: JobItemChangeEvent

Represents a change to a JobItem.
This is emitted any time children or any properties of a JobItem have changed.

## Table of contents

### Accessors

- [changedProperties](../wiki/JobItemChangeEvent#changedproperties)
- [item](../wiki/JobItemChangeEvent#item)

### Methods

- [propertyChanged](../wiki/JobItemChangeEvent#propertychanged)

## Accessors

### changedProperties

• `get` **changedProperties**(): `undefined` \| `string`[]

Contains a list of names of properties that changed.
If this is undefined, it means that all properties should be considered changed.

#### Returns

`undefined` \| `string`[]

___

### item

• `get` **item**(): [`JobItem`](../wiki/JobItem)

The item that was changed.

#### Returns

[`JobItem`](../wiki/JobItem)

## Methods

### propertyChanged

▸ **propertyChanged**(`prop`): `boolean`

Indicates whether a given property has changed.
This is more convenient than checking the [changedProperties](../wiki/JobItemChangeEvent#changedproperties) property since
the property may be `undefined`, which indicates that all properties changed.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `prop` | `string` | The name of the property to check. |

#### Returns

`boolean`

true if the property changed, false otherwise.
