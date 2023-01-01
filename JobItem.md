# Class: JobItem

Represents a generic base class for all job items.

## Hierarchy

- **`JobItem`**

  ↳ [`Build`](../wiki/Build)

  ↳ [`JobContainerBase`](../wiki/JobContainerBase)

  ↳ [`Servers`](../wiki/Servers)

  ↳ [`UnknownItem`](../wiki/UnknownItem)

## Table of contents

### Events

- [onDidChangeData](../wiki/JobItem#ondidchangedata)

### Accessors

- [children](../wiki/JobItem#children)
- [description](../wiki/JobItem#description)
- [enabled](../wiki/JobItem#enabled)
- [expanded](../wiki/JobItem#expanded)
- [id](../wiki/JobItem#id)
- [label](../wiki/JobItem#label)
- [lastError](../wiki/JobItem#lasterror)
- [loadState](../wiki/JobItem#loadstate)
- [objectType](../wiki/JobItem#objecttype)
- [parent](../wiki/JobItem#parent)
- [root](../wiki/JobItem#root)
- [url](../wiki/JobItem#url)

### Methods

- [expand](../wiki/JobItem#expand)
- [getAllChildren](../wiki/JobItem#getallchildren)
- [refreshData](../wiki/JobItem#refreshdata)

## Events

### onDidChangeData

• `Readonly` **onDidChangeData**: `Event`<[`JobItemChangeEvent`](../wiki/JobItemChangeEvent)\>

Event fired when the data for the job item changes (properties, children, etc).

## Accessors

### children

• `get` **children**(): [`JobItem`](../wiki/JobItem)[]

The children of the job item.

#### Returns

[`JobItem`](../wiki/JobItem)[]

• `set` **children**(`newChildren`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `newChildren` | [`JobItem`](../wiki/JobItem)[] |

#### Returns

`void`

___

### description

• `get` **description**(): `string`

A description of the job item that may be useful for detailed information like a tooltip.
The default implementation returns an empty string.

#### Returns

`string`

___

### enabled

• `get` **enabled**(): `boolean`

Indicates whether the job item is enabled.
The default implementation assumes always enabled.

#### Returns

`boolean`

___

### expanded

• `get` **expanded**(): `boolean`

True if the item has been expanded (i.e. its children and data are available), false otherwise.

#### Returns

`boolean`

___

### id

• `get` **id**(): `number`

The unique ID of this instance of job item.
This can be useful for tracking connections to this specific instance of job item.

#### Returns

`number`

___

### label

• `Abstract` `get` **label**(): `string`

The label that can be used to display the item in a UI.
The default implementation returns the label that was set on construction. If this label changes

#### Returns

`string`

___

### lastError

• `get` **lastError**(): `string`

The last error that occurred during a refresh.
This is cleared the next time a refresh occurs.

#### Returns

`string`

___

### loadState

• `get` **loadState**(): [`JobItemLoadState`](../wiki/JobItemLoadState)

The load state of the JobItem.

#### Returns

[`JobItemLoadState`](../wiki/JobItemLoadState)

___

### objectType

• `get` **objectType**(): [`JobObjectType`](../wiki/JobObjectType)

Retrieves the object data type for this item.

#### Returns

[`JobObjectType`](../wiki/JobObjectType)

___

### parent

• `get` **parent**(): `undefined` \| [`JobItem`](../wiki/JobItem)

The parent of the job item. This is undefined if the job item is the [root](../wiki/JobItem#root).

#### Returns

`undefined` \| [`JobItem`](../wiki/JobItem)

___

### root

• `get` **root**(): [`JobItem`](../wiki/JobItem)

The root job item (with no parent) of this item.

#### Returns

[`JobItem`](../wiki/JobItem)

___

### url

• `Abstract` `get` **url**(): `URL`

The URL for the job item.

#### Returns

`URL`

## Methods

### expand

▸ **expand**(): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Expands the children and data of the node.
This should be overridden by deriving classes to actually expand the data.

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### getAllChildren

▸ **getAllChildren**(`type?`): [`JobItem`](../wiki/JobItem)[]

Retrieves the list of children of a certain type recursively.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `type` | `undefined` \| [`JobObjectType`](../wiki/JobObjectType) | `undefined` | The object data type for the children to retrieve. |

#### Returns

[`JobItem`](../wiki/JobItem)[]

___

### refreshData

▸ **refreshData**(): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Refreshes the data for the item as well as its list children (but not the children themselves).
This method does nothing if the object is not currently [expanded](../wiki/JobItem#expanded).

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>
