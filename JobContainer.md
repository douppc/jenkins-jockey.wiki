# Class: JobContainer

Represents a container of jobs.

## Hierarchy

- [`JobContainerBase`](../wiki/JobContainerBase)

  ↳ **`JobContainer`**

## Table of contents

### Events

- [onDidChangeData](../wiki/JobContainer#ondidchangedata)

### Accessors

- [children](../wiki/JobContainer#children)
- [description](../wiki/JobContainer#description)
- [enabled](../wiki/JobContainer#enabled)
- [expanded](../wiki/JobContainer#expanded)
- [id](../wiki/JobContainer#id)
- [label](../wiki/JobContainer#label)
- [lastError](../wiki/JobContainer#lasterror)
- [loadState](../wiki/JobContainer#loadstate)
- [objectType](../wiki/JobContainer#objecttype)
- [parent](../wiki/JobContainer#parent)
- [root](../wiki/JobContainer#root)
- [url](../wiki/JobContainer#url)

### Methods

- [expand](../wiki/JobContainer#expand)
- [getAllChildren](../wiki/JobContainer#getallchildren)
- [refreshData](../wiki/JobContainer#refreshdata)

## Events

### onDidChangeData

• `Readonly` **onDidChangeData**: `Event`<[`JobItemChangeEvent`](../wiki/JobItemChangeEvent)\>

Event fired when the data for the job item changes (properties, children, etc).

#### Inherited from

[JobContainerBase](../wiki/JobContainerBase).[onDidChangeData](../wiki/JobContainerBase#ondidchangedata)

## Accessors

### children

• `get` **children**(): [`JobItem`](../wiki/JobItem)[]

The children of the job item.

#### Returns

[`JobItem`](../wiki/JobItem)[]

#### Inherited from

JobContainerBase.children

• `set` **children**(`newChildren`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `newChildren` | [`JobItem`](../wiki/JobItem)[] |

#### Returns

`void`

#### Inherited from

JobContainerBase.children

___

### description

• `get` **description**(): `string`

A description of the job item that may be useful for detailed information like a tooltip.
The default implementation returns an empty string.

#### Returns

`string`

#### Overrides

JobContainerBase.description

___

### enabled

• `get` **enabled**(): `boolean`

Indicates whether the job item is enabled.
The default implementation assumes always enabled.

#### Returns

`boolean`

#### Inherited from

JobContainerBase.enabled

___

### expanded

• `get` **expanded**(): `boolean`

True if the item has been expanded (i.e. its children and data are available), false otherwise.

#### Returns

`boolean`

#### Inherited from

JobContainerBase.expanded

___

### id

• `get` **id**(): `number`

The unique ID of this instance of job item.
This can be useful for tracking connections to this specific instance of job item.

#### Returns

`number`

#### Inherited from

JobContainerBase.id

___

### label

• `get` **label**(): `string`

The label that can be used to display the item in a UI.
The default implementation returns the label that was set on construction. If this label changes

#### Returns

`string`

#### Overrides

JobContainerBase.label

___

### lastError

• `get` **lastError**(): `string`

The last error that occurred during a refresh.
This is cleared the next time a refresh occurs.

#### Returns

`string`

#### Inherited from

JobContainerBase.lastError

___

### loadState

• `get` **loadState**(): [`JobItemLoadState`](../wiki/JobItemLoadState)

The load state of the JobItem.

#### Returns

[`JobItemLoadState`](../wiki/JobItemLoadState)

#### Inherited from

JobContainerBase.loadState

___

### objectType

• `get` **objectType**(): [`JobObjectType`](../wiki/JobObjectType)

Retrieves the object data type for this item.

#### Returns

[`JobObjectType`](../wiki/JobObjectType)

#### Overrides

JobContainerBase.objectType

___

### parent

• `get` **parent**(): `undefined` \| [`JobItem`](../wiki/JobItem)

The parent of the job item. This is undefined if the job item is the [root](../wiki/JobItem#root).

#### Returns

`undefined` \| [`JobItem`](../wiki/JobItem)

#### Inherited from

JobContainerBase.parent

___

### root

• `get` **root**(): [`JobItem`](../wiki/JobItem)

The root job item (with no parent) of this item.

#### Returns

[`JobItem`](../wiki/JobItem)

#### Inherited from

JobContainerBase.root

___

### url

• `get` **url**(): `URL`

The URL for the job item.

#### Returns

`URL`

#### Overrides

JobContainerBase.url

## Methods

### expand

▸ **expand**(): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Expands the children and data of the node.
This should be overridden by deriving classes to actually expand the data.

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

#### Inherited from

[JobContainerBase](../wiki/JobContainerBase).[expand](../wiki/JobContainerBase#expand)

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

#### Inherited from

[JobContainerBase](../wiki/JobContainerBase).[getAllChildren](../wiki/JobContainerBase#getallchildren)

___

### refreshData

▸ **refreshData**(): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Refreshes the data for the item as well as its list children (but not the children themselves).
This method does nothing if the object is not currently [expanded](../wiki/JobItem#expanded).

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

#### Inherited from

[JobContainerBase](../wiki/JobContainerBase).[refreshData](../wiki/JobContainerBase#refreshdata)
