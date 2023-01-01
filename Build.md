# Class: Build

Represents a build of a job in Jenkins.

## Hierarchy

- [`JobItem`](../wiki/JobItem)

  ↳ **`Build`**

## Table of contents

### Events

- [onDidChangeData](../wiki/Build#ondidchangedata)

### Accessors

- [children](../wiki/Build#children)
- [data](../wiki/Build#data)
- [description](../wiki/Build#description)
- [enabled](../wiki/Build#enabled)
- [expanded](../wiki/Build#expanded)
- [id](../wiki/Build#id)
- [label](../wiki/Build#label)
- [lastError](../wiki/Build#lasterror)
- [listing](../wiki/Build#listing)
- [loadState](../wiki/Build#loadstate)
- [objectType](../wiki/Build#objecttype)
- [parent](../wiki/Build#parent)
- [root](../wiki/Build#root)
- [status](../wiki/Build#status)
- [succeeded](../wiki/Build#succeeded)
- [url](../wiki/Build#url)

### Methods

- [expand](../wiki/Build#expand)
- [getAllChildren](../wiki/Build#getallchildren)
- [refreshData](../wiki/Build#refreshdata)

## Events

### onDidChangeData

• `Readonly` **onDidChangeData**: `Event`<[`JobItemChangeEvent`](../wiki/JobItemChangeEvent)\>

Event fired when the data for the job item changes (properties, children, etc).

#### Inherited from

[JobItem](../wiki/JobItem).[onDidChangeData](../wiki/JobItem#ondidchangedata)

## Accessors

### children

• `get` **children**(): [`JobItem`](../wiki/JobItem)[]

The children of the job item.

#### Returns

[`JobItem`](../wiki/JobItem)[]

#### Inherited from

JobItem.children

• `set` **children**(`newChildren`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `newChildren` | [`JobItem`](../wiki/JobItem)[] |

#### Returns

`void`

#### Inherited from

JobItem.children

___

### data

• `get` **data**(): `undefined` \| [`BuildData`](../wiki/BuildData)

The raw data retrieved from the Jenkins API endpoint for this build.

#### Returns

`undefined` \| [`BuildData`](../wiki/BuildData)

___

### description

• `get` **description**(): `string`

A description of the job item that may be useful for detailed information like a tooltip.
The default implementation returns an empty string.

#### Returns

`string`

#### Overrides

JobItem.description

___

### enabled

• `get` **enabled**(): `boolean`

Indicates whether the job item is enabled.
The default implementation assumes always enabled.

#### Returns

`boolean`

#### Inherited from

JobItem.enabled

___

### expanded

• `get` **expanded**(): `boolean`

True if the item has been expanded (i.e. its children and data are available), false otherwise.

#### Returns

`boolean`

#### Inherited from

JobItem.expanded

___

### id

• `get` **id**(): `number`

The unique ID of this instance of job item.
This can be useful for tracking connections to this specific instance of job item.

#### Returns

`number`

#### Inherited from

JobItem.id

___

### label

• `get` **label**(): `string`

The label that can be used to display the item in a UI.
The default implementation returns the label that was set on construction. If this label changes

#### Returns

`string`

#### Overrides

JobItem.label

___

### lastError

• `get` **lastError**(): `string`

The last error that occurred during a refresh.
This is cleared the next time a refresh occurs.

#### Returns

`string`

#### Inherited from

JobItem.lastError

___

### listing

• `get` **listing**(): [`BuildListingData`](../wiki/BuildListingData)

The listing on the parent job object that originated this build.
Unlike the [data](../wiki/Build#data) property, this is guaranteed to be defined.

#### Returns

[`BuildListingData`](../wiki/BuildListingData)

___

### loadState

• `get` **loadState**(): [`JobItemLoadState`](../wiki/JobItemLoadState)

The load state of the JobItem.

#### Returns

[`JobItemLoadState`](../wiki/JobItemLoadState)

#### Inherited from

JobItem.loadState

___

### objectType

• `get` **objectType**(): [`JobObjectType`](../wiki/JobObjectType)

Retrieves the object data type for this item.

#### Returns

[`JobObjectType`](../wiki/JobObjectType)

#### Inherited from

JobItem.objectType

___

### parent

• `get` **parent**(): `undefined` \| [`JobItem`](../wiki/JobItem)

The parent of the job item. This is undefined if the job item is the [root](../wiki/JobItem#root).

#### Returns

`undefined` \| [`JobItem`](../wiki/JobItem)

#### Inherited from

JobItem.parent

___

### root

• `get` **root**(): [`JobItem`](../wiki/JobItem)

The root job item (with no parent) of this item.

#### Returns

[`JobItem`](../wiki/JobItem)

#### Inherited from

JobItem.root

___

### status

• `get` **status**(): `BuildStatus`

The current status of the build.

#### Returns

`BuildStatus`

___

### succeeded

• `get` **succeeded**(): `undefined` \| `boolean`

Indicates whether the build succeeded.
This will be false until the build has finished.

#### Returns

`undefined` \| `boolean`

___

### url

• `get` **url**(): `URL`

The URL for the job item.

#### Returns

`URL`

#### Overrides

JobItem.url

## Methods

### expand

▸ **expand**(): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Expands the children and data of the node.
This should be overridden by deriving classes to actually expand the data.

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

#### Inherited from

[JobItem](../wiki/JobItem).[expand](../wiki/JobItem#expand)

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

[JobItem](../wiki/JobItem).[getAllChildren](../wiki/JobItem#getallchildren)

___

### refreshData

▸ **refreshData**(): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Refreshes the data for the item as well as its list children (but not the children themselves).
This method does nothing if the object is not currently [expanded](../wiki/JobItem#expanded).

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

#### Inherited from

[JobItem](../wiki/JobItem).[refreshData](../wiki/JobItem#refreshdata)
