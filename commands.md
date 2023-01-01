# Namespace: commands

Namespace containing the available commands that can be executed.

**`Remarks`**

This namespace contains all of the [functions](#functions) implementing commands in Jenkins Jockey. Each of
the functions in this namespace is a command and may be executed either directly:
```ts
import {extensions} from 'vscode';

const jenkinsJockey = extensions.getExtension('doupp.jenkins-jockey').exports;
let url = new URL('https://jenkins.mydomain.com');
jenkinsJockey.commands.connectServer();
```
or indirectly like any other command in Visual Studio Code via the [commands
API](https://code.visualstudio.com/api/references/commands):
```ts
import {commands} from 'vscode';

let url = new URL('https://jenkins.mydomain.com');
let success = await commands.excuteCommand('jenkins-jockey.connectServer', url);
```

## Table of contents

### Functions

- [activateReplay](../wiki/commands#activatereplay)
- [connectServer](../wiki/commands#connectserver)
- [disconnectServer](../wiki/commands#disconnectserver)
- [hideDisabled](../wiki/commands#hidedisabled)
- [openJobInBrowser](../wiki/commands#openjobinbrowser)
- [openReplayWorkspaceFile](../wiki/commands#openreplayworkspacefile)
- [refreshJob](../wiki/commands#refreshjob)
- [registerAsJob](../wiki/commands#registerasjob)
- [registerAsJobContainer](../wiki/commands#registerasjobcontainer)
- [renameServer](../wiki/commands#renameserver)
- [runReplay](../wiki/commands#runreplay)
- [setServerCredentials](../wiki/commands#setservercredentials)
- [showBuildLog](../wiki/commands#showbuildlog)
- [showDisabled](../wiki/commands#showdisabled)
- [showJson](../wiki/commands#showjson)
- [showReplayDiff](../wiki/commands#showreplaydiff)
- [showReplayWorkspaceDiff](../wiki/commands#showreplayworkspacediff)

## Functions

### activateReplay

▸ **activateReplay**(`item`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Activates replay for a given job or build.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `item` | [`Build`](../wiki/Build) \| [`Job`](../wiki/Job) \| `JobTreeItem` | The job tree item, build, or job to be set as active in the replay environment. If this is a job or the tree item for a job, the latest build in that job is the one used for the replay. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### connectServer

▸ **connectServer**(`urlIn`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Adds a new connection to a Jenkins server.

**`Remarks`**

This command will prompt for a URL and will add the connection to the server at the given URL to the
configuration for Jenkins Jockey.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `urlIn` | `undefined` \| `URL` | The URL for the new Jenkins server connection. If this is omitted, the user is prompted for it. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### disconnectServer

▸ **disconnectServer**(`server`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Disconnects from a Jenkins server.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `server` | `undefined` \| `TreeItem` \| `URL` \| [`Server`](../wiki/Server) | The server to be disconnected. This can be either the tree item, the data model object (a Server instance) representing the Jenkins server to disconnect, or the URL of the server to disconnect. If the nothing is supplied, a quick pick menu will display the list of servers so it can be chosen by the user. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### hideDisabled

▸ **hideDisabled**(): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Sets the hideDisabled configuration option to true.

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### openJobInBrowser

▸ **openJobInBrowser**(`item`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Command to open a job in a browser.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `item` | [`JobItem`](../wiki/JobItem) \| `JobTreeItem` | The job item to be opened in an external web browser. This may be the tree item for the job item to refresh or the job item itself. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### openReplayWorkspaceFile

▸ **openReplayWorkspaceFile**(`item`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Opens the file in the workspace that has the same filename as a replay file.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `item` | [`ReplayFile`](../wiki/ReplayFile) \| `ReplayTreeItem` | The tree item or replay file for which to show the workspace file. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### refreshJob

▸ **refreshJob**(`item`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Command to refresh a job item in the tree.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `item` | [`JobItem`](../wiki/JobItem) \| `JobTreeItem` | The job item to refresh. This may be the tree item for the job item to refresh or the job item itself. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### registerAsJob

▸ **registerAsJob**(`item`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Command to register an unknown job item's class as a job.

**`Remarks`**

This command goes along with the class to job object type mapping described in [JobObjectType](../wiki/JobObjectType).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `item` | [`UnknownItem`](../wiki/UnknownItem) \| `JobTreeItem` | The unknown job item whose class is to be registered as an extra class for a job. This may be the tree item or the job object itself. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### registerAsJobContainer

▸ **registerAsJobContainer**(`item`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Command to register an unknown job item's class as a job container.

**`Remarks`**

This command goes along with the class to job object type mapping described in [JobObjectType](../wiki/JobObjectType).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `item` | [`UnknownItem`](../wiki/UnknownItem) \| `JobTreeItem` | The unknown job item whose class is to be registered as an extra class for a job container. This may be the tree item or the job object itself. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### renameServer

▸ **renameServer**(`server`, `name`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Command to rename a Jenkins server.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `server` | `undefined` \| `TreeItem` \| `URL` \| [`Server`](../wiki/Server) | The server to rename. This may be the tree item for the server, the data model object ([Server](../wiki/Server)) for the server, or the URL of the server. If undefined, a quick pick is displayed so the user can select from the list of all servers. It is preferred to supply an actual server or tree item here if no name is given so the user can see what the hold label was. |
| `name` | `undefined` \| `string` | The new name for the server. If this is undefined, the user is prompted for the new name. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### runReplay

▸ **runReplay**(): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Starts a replay for the active replay build.

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### setServerCredentials

▸ **setServerCredentials**(`server`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Updates credentials for a Jenkins server.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `server` | `undefined` \| `TreeItem` \| `URL` \| [`Server`](../wiki/Server) | The server for which to set the credentials. This can be either the tree item or the data model object (a Server instance) representing the Jenkins server to set the credentials for. If the server is not supplied, a quick pick menu will display the list of servers so it can be chosen. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### showBuildLog

▸ **showBuildLog**(`item`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Command to show a build log.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `item` | [`Build`](../wiki/Build) \| `JobTreeItem` | The job tree item or build to show the log for. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### showDisabled

▸ **showDisabled**(): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Sets the hideDisabled configuration to false.

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### showJson

▸ **showJson**(`item`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Command to show the JSON for the given build object.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `item` | [`JobItem`](../wiki/JobItem) \| `JobTreeItem` | The job tree item or job item to show the JSON for. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### showReplayDiff

▸ **showReplayDiff**(`item`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Shows a diff between a replay file's current content and its original content.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `item` | [`ReplayFile`](../wiki/ReplayFile) \| `ReplayTreeItem` | The tree item or replay file for which to show the diff. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### showReplayWorkspaceDiff

▸ **showReplayWorkspaceDiff**(`item`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Shows a diff between a replay file's current content and the corresponding workspace file, if any.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `item` | [`ReplayFile`](../wiki/ReplayFile) \| `ReplayTreeItem` | The tree item or replay file for which to show the diff. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>
