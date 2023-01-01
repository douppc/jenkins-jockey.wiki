# Namespace: config

Provides access to Jenkins Jockey configuration.

## Table of contents

### Functions

- [addExtraJobClass](../wiki/config#addextrajobclass)
- [addExtraJobContainerClass](../wiki/config#addextrajobcontainerclass)
- [addServer](../wiki/config#addserver)
- [getExtraJobClasses](../wiki/config#getextrajobclasses)
- [getExtraJobContainerClasses](../wiki/config#getextrajobcontainerclasses)
- [getServers](../wiki/config#getservers)
- [hideDisabled](../wiki/config#hidedisabled)
- [removeExtraJobClass](../wiki/config#removeextrajobclass)
- [removeExtraJobContainerClass](../wiki/config#removeextrajobcontainerclass)
- [removeServer](../wiki/config#removeserver)
- [renameServer](../wiki/config#renameserver)
- [setHideDisabled](../wiki/config#sethidedisabled)

## Functions

### addExtraJobClass

▸ **addExtraJobClass**(`className`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Adds a class to the list of extra job class names.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `className` | `string` | The new class name to be considered a job. See the remarks on [JobObjectType](../wiki/JobObjectType) for more details on what these class names are used for. If this class name was previously registered as a job container class, it is removed from that list. If it was already in this list, this function does nothing. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### addExtraJobContainerClass

▸ **addExtraJobContainerClass**(`className`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Adds a class to the list of extra job container class names.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `className` | `string` | The new class name to be considered a job containre. See the remarks on [JobObjectType](../wiki/JobObjectType) for more details on what these class names are used for. If this class name was previously registered as a job class, it is removed from that list. If it was already in this list, this function does nothing. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### addServer

▸ **addServer**(`url`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Adds a new jenkins server to Jenkins Jockey's job listing.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `url` | `URL` | The server's URL as a string. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### getExtraJobClasses

▸ **getExtraJobClasses**(): `string`[]

Retrieves the list of extra job class names.

#### Returns

`string`[]

The list of job class names that will be searched in addition to the built-in list of classes
to identify which classes to consider as jobs when expanding job listings. See the remarks on
[JobObjectType](../wiki/JobObjectType) for more details on what these class names are used for.

___

### getExtraJobContainerClasses

▸ **getExtraJobContainerClasses**(): `string`[]

Retrieves the list of extra job container class names.

#### Returns

`string`[]

The list of job container class names that will be searched in addition to the built-in list
of classes to identify which classes to consider as jobs when expanding job listings. This is
ultimately used in the [type](../wiki/JobListingData#type) property so that it expands properly.

___

### getServers

▸ **getServers**(): [`ServerConfig`](../wiki/Exports#serverconfig)[]

Retrieves the list of servers from the configuration.

#### Returns

[`ServerConfig`](../wiki/Exports#serverconfig)[]

The servers that have been added to the configuration.

___

### hideDisabled

▸ **hideDisabled**(): `boolean`

Indicates whether or not to hide disabled jobs in the job tree.

#### Returns

`boolean`

true if disabled jobs are hidden, false otherwise.

___

### removeExtraJobClass

▸ **removeExtraJobClass**(`className`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Removes a class from the list of extra job class names.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `className` | `string` | The class name to no longer consider a job. See the remarks on [JobObjectType](../wiki/JobObjectType) for more details on what these class names are used for. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### removeExtraJobContainerClass

▸ **removeExtraJobContainerClass**(`className`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Removes a class from the list of extra job container class names.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `className` | `string` | The class name to no longer consider a job container. See the remarks on [JobObjectType](../wiki/JobObjectType) for more details on what these class names are used for. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### removeServer

▸ **removeServer**(`url`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Removes a server from the Jenkins Jockey job list.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `url` | `URL` | The URL for the server to remove. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### renameServer

▸ **renameServer**(`url`, `newName`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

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

▸ **setHideDisabled**(`hide`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Sets whether disabled jobs are hidden in the job tree.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `hide` | `boolean` | true if the disabled jobs will be hidden, false otherwise. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>
