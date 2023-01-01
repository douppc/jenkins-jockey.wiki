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

### Enumerations

- [JobItemLoadState](../wiki/JobItemLoadState)
- [JobObjectType](../wiki/JobObjectType)

### API Response Classes

- [BuildData](../wiki/BuildData)
- [BuildListingData](../wiki/BuildListingData)
- [IncrementalLogData](../wiki/IncrementalLogData)
- [JobContainerData](../wiki/JobContainerData)
- [JobData](../wiki/JobData)
- [JobListingData](../wiki/JobListingData)
- [ReplayFileData](../wiki/ReplayFileData)
- [ServerData](../wiki/ServerData)

### Model Classes

- [Build](../wiki/Build)
- [Job](../wiki/Job)
- [JobContainer](../wiki/JobContainer)
- [JobContainerBase](../wiki/JobContainerBase)
- [JobItem](../wiki/JobItem)
- [Server](../wiki/Server)
- [Servers](../wiki/Servers)

### Other Classes

- [UnknownItem](../wiki/UnknownItem)
