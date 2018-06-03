# The Main and Renderer Process

In Electron there are two different processes: the main and renderer process. The main and renderer process have different duties. What is the duty of the main process, what is the duty of the renderer process and how does IPC work between these processes?

## The Main Process

The main process is a process where instances of the browser window, IPC events and additional features are handled. Furthermore, global variables can be set which are available in the renderer process. Only low-level features should be handled by the main process to avoid memory leaks. The main process loads a JavaScript file that is named main.js. In this JavaScript file all the node modules and Electron APIs are available so all these functions can be used inside the main process. 

## The Renderer Process

The renderer process has the duty to run the web-page that is instantiated in the main process. The renderer process is created after a webContents has been instantiated inside the browser window. The webContents is an EventEmitter and property of the Browser Window. Its duty is to render and control web pages. It gives the possibility to have node integration and Electron APIs inside the web page. 

When external HTML file is used which includes a webview, two renderer processes will be created. The renderer process of the HTML file and the renderer process of the webview. It is also possible to have more than one webview inside the HTML file. By loading in a remote web-application it will result into one renderer process. 
