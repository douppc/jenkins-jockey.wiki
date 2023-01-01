# Jenkins Jockey

The Visual Studio Code extension for running and debugging Jenkins pipeline scripts.

**`Remarks`**

The Jenkins Jockey extension provides the API documented here, which can be accessed by other extensions
within Visual Studio Code.

This API can be accessed from the Visual Studio Code API as follows:
```ts
import {extensions} from 'vscode';

const jenkinsJockey = extensions.getExtension('doupp.jenkins-jockey');
jenkinsJockey.exports.commands.connectServer();
```

There are several [commands](../wiki/commands) that can be called as well as some API clases.

## Table of contents

### Namespaces

- [commands](../wiki/commands)
- [model](../wiki/model)
- [replay](../wiki/replay)

### Enumerations

- [JobItemLoadState](../wiki/JobItemLoadState)
- [JobObjectType](../wiki/JobObjectType)
- [ReplayFileChangeType](../wiki/ReplayFileChangeType)

### API Response Classes

- [BuildData](../wiki/BuildData)
- [BuildListingData](../wiki/BuildListingData)
- [HealthReportData](../wiki/HealthReportData)
- [IncrementalLogData](../wiki/IncrementalLogData)
- [JobContainerData](../wiki/JobContainerData)
- [JobData](../wiki/JobData)
- [JobListingData](../wiki/JobListingData)
- [ReplayFileData](../wiki/ReplayFileData)
- [ServerData](../wiki/ServerData)

### Event Classes

- [JobItemChangeEvent](../wiki/JobItemChangeEvent)

### Model Classes

- [Build](../wiki/Build)
- [Job](../wiki/Job)
- [JobContainer](../wiki/JobContainer)
- [JobContainerBase](../wiki/JobContainerBase)
- [JobItem](../wiki/JobItem)
- [Server](../wiki/Server)
- [Servers](../wiki/Servers)
- [UnknownItem](../wiki/UnknownItem)

### Other Classes

- [Config](../wiki/Config)

### Replay Classes

- [ReplayFile](../wiki/ReplayFile)

### Replay Events

- [ReplayFileChangeEvent](../wiki/ReplayFileChangeEvent)
- [ReplayFilesEvent](../wiki/ReplayFilesEvent)

### Type Aliases

- [ServerConfig](../wiki/Exports#serverconfig)

## Type Aliases

### ServerConfig

Ƭ **ServerConfig**: `Object`

A server entry in the configuration.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `label` | `string` | The label shown for the server in the UI. |
| `url` | `string` | The URL for the server. This should be URL.host when calling this API to get consistent matches. |
