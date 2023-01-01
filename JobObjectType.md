# Enumeration: JobObjectType

The possible types of job objects.

**`Remarks`**

These job object types are used to instantiate a concrete class for these in the [model](../wiki/model), so that
there can then be specific functionality supplied to it. Since Jenkins Jockey employs lazy loading of the
graph, it only knows the listing information of an item in the tree until that item has been fully
expanded. This can take considerable time, or may never even happen if the user hasn't actually seen the
object (i.e. the parent was expanded via API and the children weren't visible in the tree view). Without
the lazy loading, it may cause completely unnecessary API calls for objects the user doesn't see and would
make tree node expansion terribly slow, at least on large servers with huge lists of jobs.

To facilitate this lazy loading, the type is derived from the class associated to a child in the listing on
the parent. Jenkins API has a `jobs` property that lists the children, which Jenkins Jockey uses to expand
the children. A new [Job](../wiki/Job) or [JobContainer](../wiki/JobContainer) is created for each entry in that list, but to know
which class to create, it uses the `_class` property from that listing to determine whether it is a
container or a job. While we have knowledge of a few plugins that provide job containers and jobs, it is
impossible to guarantee which for plugins we've never seen. To combat this, we provide a facility to
configure additional classes that can be considered [Job](../wiki/Job) and [JobContainer](../wiki/JobContainer) via the
[getExtraJobClasses](../wiki/config#getextrajobclasses) and [getExtraJobContainerClasses](../wiki/config#getextrajobcontainerclasses) functions, respectively.

If a class is encountered that Jenkins Jockey does not recognize, the label will have an " (unknown)"
suffix and there will be two commands in the contextual menu that allow the user to say whether that object
is a job or job container. This is ultimately shorthand for adding those classes to the configuration by
hand or by calling the [addExtraJobClass](../wiki/config#addextrajobclass) or [addExtraJobContainerClass](../wiki/config#addextrajobcontainerclass)
functions to add them automatically.

## Table of contents

### Enumeration Members

- [build](../wiki/JobObjectType#build)
- [invalid](../wiki/JobObjectType#invalid)
- [job](../wiki/JobObjectType#job)
- [jobContainer](../wiki/JobObjectType#jobcontainer)
- [server](../wiki/JobObjectType#server)

## Enumeration Members

### build

• **build** = ``3``

The object represents a build and its data is a BuildData

___

### invalid

• **invalid** = ``4``

The object is an invalid type

___

### job

• **job** = ``2``

The object represents a job and its data is a JobData

___

### jobContainer

• **jobContainer** = ``1``

The object represents a container of jobs and its data is a JobContainerData

___

### server

• **server** = ``0``

The object represents a server and its data is a ServerData.
