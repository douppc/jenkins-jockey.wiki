# Class: Config

Provides access to Jenkins Jockey configuration.

## Table of contents

### Constructors

- [constructor](../wiki/Config#constructor)

### Methods

- [addExtraJobClass](../wiki/Config#addextrajobclass)
- [addExtraJobContainerClass](../wiki/Config#addextrajobcontainerclass)
- [addServer](../wiki/Config#addserver)
- [getExtraJobClasses](../wiki/Config#getextrajobclasses)
- [getExtraJobContainerClasses](../wiki/Config#getextrajobcontainerclasses)
- [getServers](../wiki/Config#getservers)
- [hideDisabled](../wiki/Config#hidedisabled)
- [removeExtraJobClass](../wiki/Config#removeextrajobclass)
- [removeExtraJobContainerClass](../wiki/Config#removeextrajobcontainerclass)
- [removeServer](../wiki/Config#removeserver)
- [renameServer](../wiki/Config#renameserver)
- [setHideDisabled](../wiki/Config#sethidedisabled)

## Constructors

### constructor

• **new Config**()

## Methods

### addExtraJobClass

▸ `Static` **addExtraJobClass**(`className`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Adds a class to the list of extra job class names.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `className` | `string` | The new class name to be considered a job. See the remarks on [JobObjectType](../wiki/JobObjectType) for more details on what these class names are used for. If this class name was previously registered as a job container class, it is removed from that list. If it was already in this list, this function does nothing. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### addExtraJobContainerClass

▸ `Static` **addExtraJobContainerClass**(`className`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Adds a class to the list of extra job container class names.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `className` | `string` | The new class name to be considered a job containre. See the remarks on [JobObjectType](../wiki/JobObjectType) for more details on what these class names are used for. If this class name was previously registered as a job class, it is removed from that list. If it was already in this list, this function does nothing. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### addServer

▸ `Static` **addServer**(`url`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Adds a new jenkins server to Jenkins Jockey's job listing.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `url` | `URL` | The server's URL as a string. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### getExtraJobClasses

▸ `Static` **getExtraJobClasses**(): `string`[]

Retrieves the list of extra job class names.

#### Returns

`string`[]

The list of job class names that will be searched in addition to the built-in list of classes
to identify which classes to consider as jobs when expanding job listings. See the remarks on
[JobObjectType](../wiki/JobObjectType) for more details on what these class names are used for.

___

### getExtraJobContainerClasses

▸ `Static` **getExtraJobContainerClasses**(): `string`[]

Retrieves the list of extra job container class names.

#### Returns

`string`[]

The list of job container class names that will be searched in addition to the built-in list
of classes to identify which classes to consider as jobs when expanding job listings. This is
ultimately used in the [type](../wiki/JobListingData#type) property so that it expands properly.

___

### getServers

▸ `Static` **getServers**(): [`ServerConfig`](../wiki/Exports#serverconfig)[]

Retrieves the list of servers from the configuration.

#### Returns

[`ServerConfig`](../wiki/Exports#serverconfig)[]

The servers that have been added to the configuration.

___

### hideDisabled

▸ `Static` **hideDisabled**(): `boolean`

Indicates whether or not to hide disabled jobs in the job tree.

#### Returns

`boolean`

true if disabled jobs are hidden, false otherwise.

___

### removeExtraJobClass

▸ `Static` **removeExtraJobClass**(`className`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Removes a class from the list of extra job class names.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `className` | `string` | The class name to no longer consider a job. See the remarks on [JobObjectType](../wiki/JobObjectType) for more details on what these class names are used for. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### removeExtraJobContainerClass

▸ `Static` **removeExtraJobContainerClass**(`className`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Removes a class from the list of extra job container class names.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `className` | `string` | The class name to no longer consider a job container. See the remarks on [JobObjectType](../wiki/JobObjectType) for more details on what these class names are used for. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### removeServer

▸ `Static` **removeServer**(`url`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Removes a server from the Jenkins Jockey job list.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `url` | `URL` | The URL for the server to remove. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### renameServer

▸ `Static` **renameServer**(`url`, `newName`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Renames a server for display in the job browser.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `url` | `URL` | - |
| `newName` | `string` | The new name for the server. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### setHideDisabled

▸ `Static` **setHideDisabled**(`hide`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Sets whether disabled jobs are hidden in the job tree.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `hide` | `boolean` | true if the disabled jobs will be hidden, false otherwise. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>
