<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Creation of features](#creation-of-features)
  - [Angular Service Creation in Servoy Developer](#angular-service-creation-in-servoy-developer)
    - [Sending Information](#sending-information)
      - [Step 1.](#step-1)
      - [Step 2.](#step-2)
      - [Step 3.](#step-3)
  - [Retrieving information](#retrieving-information)
      - [Step 1.](#step-1-1)
      - [Step 2.](#step-2-1)
      - [Step 3.](#step-3-1)
  - [Feature creation in Electron](#feature-creation-in-electron)
    - [Retrieving information](#retrieving-information-1)
    - [Sending information](#sending-information)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Creation of features

This tutorial is a brief explanation of how to create features for the Servoy Electron Client. The first part will explain on how to create features from the solution side and the other part will explain on how to create features from Electron's side.

[[images/features.png]]


- [Angular Service Creation in Servoy Developer](#angular-service-creation-in-servoy-developer)
  - [Sending Information](#sending-information)
    - [Step 1.](#step-1)
    - [Step 2.](#step-2)
    - [Step 3.](#step-3)
  - [Retrieving information](#retrieving-information)
    - [Step 1.](#step-1-1)
    - [Step 2.](#step-2-1)
    - [Step 3.](#step-3-1)
- [Feature creation in Electron](#feature-creation-in-electron)
  - [Retrieving information](#retrieving-information-1)
  - [Sending information](#sending-information)


## Angular Service Creation in Servoy Developer


For making Electron work with a solution created with the Servoy Developer, an Angular Service needs to be created inside the solution. In this manual, all the steps for creating the Angular Service for Electron will be shown. To give the community the option to create additional features this manual will give an impression on how to make the communication work from the side of the solution.

### Sending Information

In the steps below, the implementation of creating an Angular Service and including its functions will be explained. Furthermore, the use of IPC will be shown to give a direction on how you can create an Angular Service with features for Electron.

#### Step 1.

Navigate to the Web Packages header in the Solution Explorer, which is stated under the current solution. Right click and you will see some options. Select “create service package project”.

[[images/tutorial-images/sending-information/1.png]]
_Figure 1.1.1: Create services package project._

Now an interface comes up. Fill in the name of the service project and the display name of the service project. Additionally, you can give a version and select which solutions need to include the new service project. For now we just select the servoy_training solution.

[[images/tutorial-images/sending-information/2.png]]
_Figure 1.1.2: Configure new Web-Service package._


Now under Web Packages the new service project is listed. In this case we called it “ElectronService”. Right click this service project and the option to create a new service will come up. Click on it. 

[[images/tutorial-images/sending-information/3.png]]
_Figure 1.1.3: Create new service inside Web-Service package._


Provide the name of the service you want to create. For now we just simply call it electron

[[images/tutorial-images/sending-information/4.png]]
_Figure 1.1.4: Provide a name for the service._


#### Step 2.

Now the service “electron” is created. With the creation of this service, two files are generated, which you can see in the left bottom of figure 1.2.1. A JavaScript file and a specification file. Click on “electron.js”.

[[images/tutorial-images/sending-information/5.png]]
_Figure 1.2.1: Generated files of created service._


In the electron.js file we see that there exists generated code, which is an angular module with a factory service. Inside the factory service we can use the ipcRenderer of Electron because it is injected globally from the Electron framework. We don’t have to define it. 

[[images/tutorial-images/sending-information/6.png]]
_Figure 1.2.2: Angular Module – Factory Service._


Inside the return statement we can create new functions. Let’s replace the “helloworld” function from figure 1.2.2 with the “sendToPrinter function” from figure 1.2.3. Inside this function we use the send function of the ipcRenderer. The named pipe is “selected-printer”. In Electron there needs to exist an on function with the same named pipe. This function will handle the action of the attached printer. 

[[images/tutorial-images/sending-information/7.png]]
_Figure 1.2.3: sendToPrinter function in Factory Service._

To use the function “sendToPrinter” we have to specify it in the generated specification file “electron.spec”. This specification is a json file. Let’s replace the helloworld function with its parameter in figure 1.2.4 with the sendToPrinter function with its parameters as in figure 1.2.5.

[[images/tutorial-images/sending-information/8.png]]
_Figure 1.2.4: Specification file of service._


[[images/tutorial-images/sending-information/9.png]]
_Figure 1.2.5: Specify sendToPrinter function inside specification file of service._


#### Step 3.

Now navigate to a form where you want the implementation of sending a message to the printer. Right click on the form and select Open in Form Editor. 

[[images/tutorial-images/sending-information/10.png]]
_Figure 1.3.1: Open Form Editor of a form._


To use the function to send a message to the printer we use a simple button. Let’s call it print hello. Add an onAction event to the created button.

[[images/tutorial-images/sending-information/11.png]]
_Figure 1.3.2: Create a button and create onAction event for this button._


We have to specify a name for the event method. Let’s call it onActionPrint. 

[[images/tutorial-images/sending-information/12.png]]
_Figure 1.3.3: Select Form from Select Method and specify method name._

Now navigate to “Open in Script Editor” as you can see in figure 1.3.4. The function onActionPrint exists inside the script. Here we can simply call the function from the factory service by writing: 

```javascript
plugins.electron.sendToPrinter(“TestPrinter”, “Hello”)
```
This is done with code completion.  

[[images/tutorial-images/sending-information/13.png]]
_Figure 1.3.4: Open Script Editor of the form._


[[images/tutorial-images/sending-information/14.png]]
_Figure 1.3.5: OnActionPrint method with code-completion of Web-Service package._



## Retrieving information

To understand how retrieving information from Electron works you should first read on how the implementation of sending information is done because these steps will go further after the creation of an Angular Service. Retrieving information from Electron needs a bit of adjustment of the generated JavaScript file in the Angular Service. How it works will be shown in the steps below. 


#### Step 1.

In the Angular Service we first have to change the factory service. We have to include the $q component so that we can wait for a callback of Electron. 

We create a function to request some information from Electron. Let’s call this function retrievePrinters. In this function we declare a variable deferred with the defer function of the $q component as value. This is needed to wait for a response of Electron. 

Then after we use the send function of the ipcRenderer to request a list of the attached printers of the local machine from Electron. 

Electron will then send back the list of printers as an object through the named pipe: “printer-list”. To pick this up we use the on function of the ipcRenderer. Inside we use the resolve function of the deferred to pick up the value of the callback “printer_list”. After it is resolved we return the promise to the script of the chosen form. 

[[/images/tutorial-images/retrieving-information/1.png]]
_Figure 2.1.1: implementation of $q component and retrievePrinters method._


Inside the specification file we have to add the function again. This time we have to specify its return function as an object. Since Electron will send it back as an object.

[[/images/tutorial-images/retrieving-information/2.png]]
_Figure 2.1.2: Specification of retrievePrinters method._


#### Step 2.

In step 3 of sending information, we now replace the Print Hello button with a Retrieve Printers button in the form we chose. We also add a combobox with a custom valuelist. Let’s call this valuelist “printerlist”.   

[[/images/tutorial-images/retrieving-information/3.png]]
_Figure 2.2.1: Create new button and combobox and create value list for combobox._


Now we have to add an onAction event again. Let’s call this event onActionRetrievePrinters

[[/images/tutorial-images/retrieving-information/4.png]]
_Figure 2.2.2: OnAction event for the new button and Select Form from Select Method and specify method name._


Inside the onActionRetrievePrinters function we first create an Array printerList. Then we call the retrievePrinters function from the Angular service to get the printers from Electron. After we do a for-loop to get all the printers from the json object and add it to the printerList Array and fill the valuelist “printerlist”.

[[/images/tutorial-images/retrieving-information/5.png]]
_Figure 2.2.3: OnActionRetrievePrinters method with code-completion of Web-Service package._


#### Step 3.

Now when we load the application inside Electron, we click on the retrieve printers button to retrieve a list of all the printers. Now the combobox is filled with the attached printers of the local machine like in figure 2.2.4.

[[/images/tutorial-images/retrieving-information/6.png]]
_Figure 2.2.4: Result of retrieving information of attached printers._

## Feature creation in Electron

Here an explanation will be given in steps to understand how to create a feature in Electron and how the communication will work from Electron to the solution. First, you should have an understanding of how the processes of Electron and inter-process communication (IPC) works. You can read this on these pages inside the wiki:

- [Main and Renderer process](https://github.com/DionDavid/electron/wiki/The-Main-and-Renderer-process-of-Electron)
- [Inter-Process Communication](https://github.com/DionDavid/electron/wiki/Inter-Process-Communication-(IPC))

In Electron we have the main.js file which handles every IPC event. Since a lot of features can be added later on, we have to keep the main.js clean and short. Therefore, I recommend keeping the IPC functions in the file of the feature and just pass the IPC component of the main process as an argument. This goes as follows:

1. We have the printer.js file where the printer feature is implemented. In this file, we create an initIPC function which includes all the IPC functions of the printer feature.

[[/images/tutorial-images/electron/1.png]]
_Figure 3.1.1: initIPC function which includes all the IPC functions._

2. We export this initIPC function with module.exports at the end of the file

[[/images/tutorial-images/electron/2.png]]
_Figure 3.1.2: Export of the initIPC function._

3. Then in the main.js file we require the printer feature at the top and call the initIPC function of this feature in the init function of the main.js file.

- require the printer feature

```javascript
const printer = require('./components/printer/printer');
```

[[/images/tutorial-images/electron/3.png]]
_Figure 3.1.3: Call of the initIPC function of the feature in main.js._


### Retrieving information

In Figure 1.2.3 we use the IPC function with the pipe name: 'selected-printer' from the solution side. Therefore, we have to create an IPC function with the same pipe name in Electron with the on function. In Figure 3.1.1 you can see how this function is written inside Electron. 

[[/images/tutorial-images/electron/4.png]]
_Figure 3.2.1: IPC of selected-printer pipe-name._

On the moment the on function of the IPC function is called, the IPC function will call another function, which is a function that uses the [node-printer](https://github.com/tojocky/node-printer) library that is required in the top of the file. This function sends a text to the selected-printer. 

[[/images/tutorial-images/electron/5.png]]
_Figure 3.2.2: Function to send text to printer._

### Sending information

Sending information back has two ways. First, we can just use the send function of IPC and send something through a pipe-name. Second, when we receive a message and the on function is called we can send a message back as follows:

[[/images/tutorial-images/electron/6.png]]
_Figure 3.3.1: Send message back in on function of IPC._

Since the IPC functions are almost the same in the solution and in Electron, it is fairly easy to create new functions. The most important is that you follow the code conventions and use libraries that are up to date and safe. This project uses external applications to keep track of vulnerabilities, updates and code maintenance. This way you can see if your newly created feature is safe. 

Goodluck with creating new features!




 








