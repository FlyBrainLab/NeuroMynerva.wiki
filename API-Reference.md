# Processor API
**TODO**

# Dirty State API
**TODO**

# Client API

In commit [db9eeed](https://github.com/FlyBrainLab/NeuroMynerva/commit/db9eeedb0db6a6fdd8c6359e35264c8c5206b722), a new API that tracks the status of `ClientConnection` was introduced. 

This API allows for the front-end to keep track of whether a `client` object is associated with the current front-end widget. 
The status of the client can be checked by the `hasClient` getter or set by the `setHasClient()` function call.
A call to `setHasClient` would always emit a `clientConnect` signal that emits a boolean flag of whether the widget has client. 

Additionally, to force a manual check, user can use the `checkForClient()` function which will communicated with the kernel to check for client.

The API has been used to change the Neu3DWidget's input search bar placeholder and disable the search bar when the client is not found.