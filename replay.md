# Namespace: replay

A namespace serving as the entry point for functionality having to do with the replay capability.

## Table of contents

### Variables

- [logLangId](../wiki/replay#loglangid)
- [origUriScheme](../wiki/replay#origurischeme)
- [uriScheme](../wiki/replay#urischeme)

### Functions

- [activate](../wiki/replay#activate)
- [getActive](../wiki/replay#getactive)
- [getFiles](../wiki/replay#getfiles)
- [refreshFiles](../wiki/replay#refreshfiles)
- [run](../wiki/replay#run)

### Events

- [onDidChangeActive](../wiki/replay#ondidchangeactive)
- [onDidChangeFiles](../wiki/replay#ondidchangefiles)

## Variables

### logLangId

• `Const` **logLangId**: ``"jjreplaylog"``

The language ID for the log output.

___

### origUriScheme

• `Const` **origUriScheme**: ``"jjreplayorig"``

The URI scheme used by the replay system for original content of files.

___

### uriScheme

• `Const` **uriScheme**: ``"jjreplay"``

The URI scheme used by the replay system for file content.

## Functions

### activate

▸ **activate**(`build`): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Activates a build for replay.
This will supersede any existing active build and replace it with the given build. Any existing files
will be abandoned and the new active build's files will be loaded.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `build` | `undefined` \| [`Build`](../wiki/Build) | The build to activate. If this is undefined, the replay system is disabled. |

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### getActive

▸ **getActive**(): `undefined` \| [`Build`](../wiki/Build)

Retrieves the currently active replay build.

#### Returns

`undefined` \| [`Build`](../wiki/Build)

The build that is currently active in the replay system.

___

### getFiles

▸ **getFiles**(): [`ReplayFile`](../wiki/ReplayFile)[]

Retrieves the files retrieved for the active replay job.

#### Returns

[`ReplayFile`](../wiki/ReplayFile)[]

___

### refreshFiles

▸ **refreshFiles**(): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Refreshes the files for the currently active replay build.

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

___

### run

▸ **run**(): [`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

Starts replay for the currently active job.

#### Returns

[`Promise`]( https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise )<`void`\>

## Events

### onDidChangeActive

▸ **onDidChangeActive**(`listener`, `thisArgs?`, `disposables?`): [`Disposable`]( https://code.visualstudio.com/api/references/vscode-api#Disposable )

Event fired when the active replay build changes.

#### Parameters

| Name | Type |
| :------ | :------ |
| `listener` | (`e`: `undefined` \| [`Build`](../wiki/Build)) => `any` |
| `thisArgs?` | `any` |
| `disposables?` | [`Disposable`]( https://code.visualstudio.com/api/references/vscode-api#Disposable )[] |

#### Returns

[`Disposable`]( https://code.visualstudio.com/api/references/vscode-api#Disposable )

___

### onDidChangeFiles

▸ **onDidChangeFiles**(`listener`, `thisArgs?`, `disposables?`): [`Disposable`]( https://code.visualstudio.com/api/references/vscode-api#Disposable )

Event fired when the list of replay files changes.

#### Parameters

| Name | Type |
| :------ | :------ |
| `listener` | (`e`: [`ReplayFilesEvent`](../wiki/ReplayFilesEvent)) => `any` |
| `thisArgs?` | `any` |
| `disposables?` | [`Disposable`]( https://code.visualstudio.com/api/references/vscode-api#Disposable )[] |

#### Returns

[`Disposable`]( https://code.visualstudio.com/api/references/vscode-api#Disposable )
