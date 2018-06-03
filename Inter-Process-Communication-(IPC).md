# Inter-Process Communication (IPC)

To communicate between the main and renderer process, inter-process communication (IPC) is used in Electron. The working of the IPC is shown in Figure 1. The underlying engine for IPC are named pipes. A name for the pipe and the needed parameters need to be provided. For example, when sending certain information from the main process towards the rendering process, it's necessary to implement an IPC function in the main process which sends the information and a function in the renderer process that works like an event that waits for the function call in the main process. Both these functions need to have the same pipe name. Standardly IPC is asynchronous but it also has some synchronous APIs. 

[[images/ipc.jpg]]

_Figure 1: The working of IPC_

Since GUI modules like dialogs and menus are only available in the main process, IPC is necessary. There is also a way without using IPC by using the remote module that Electron provides. This way dialogs and menus can be easily requested from the main process. With the remote module, you can invoke methods of the main process object without explicitly sending inter-process messages, similar to Java's RMI. Therefore, everything can be done in the renderer process as shown in the code below.

```javascript
const remote = require('electron').remote;
const dialog = remote.require('dialog')
dialog.showErrorBox('My message', 'hi.');
```