# Enumeration: JobItemLoadState

The different load states of a JobItem.

## Table of contents

### Enumeration Members

- [error](../wiki/JobItemLoadState#error)
- [loaded](../wiki/JobItemLoadState#loaded)
- [loading](../wiki/JobItemLoadState#loading)
- [sparse](../wiki/JobItemLoadState#sparse)

## Enumeration Members

### error

• **error** = ``3``

An error occurred when trying to load the item.

___

### loaded

• **loaded** = ``2``

The JobItem has been fully loaded.

___

### loading

• **loading** = ``1``

The JobItem is currently loading.

___

### sparse

• **sparse** = ``0``

The JobItem has not been loaded from the server, only the listing from the parent.
