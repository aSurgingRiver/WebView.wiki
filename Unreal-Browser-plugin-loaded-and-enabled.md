# Precautions
1. Before using the plugin, please make sure you have installed VS2019 C++ or higher.
2. Put the downloaded plugin into the project plugin directory.
3. The WebView plugin cannot be used at the same time as the official browser plugin WebBrowser

# WebView download
golbal download address: [https://github.com/aSurgingRiver/WebView](https://github.com/aSurgingRiver/WebView) 
![image](https://user-images.githubusercontent.com/93660218/187877223-6df5dcc5-4386-4417-b000-8f5b6d551e30.png)
This article takes 4.26 as an example and selects it, click the pop-up box at Code, and select Download ZIP to start the download.
![image](https://user-images.githubusercontent.com/93660218/187877323-4ee3f7f7-9fda-48cf-b68f-139b44968dc2.png)

# WebView project import
Unzip the downloaded zip file to the project Plugins directory. As shown below:
![image](https://user-images.githubusercontent.com/93660218/187877706-6b65b8f0-3da2-4d78-92da-6371fb66bd70.png)
Regenerate the project information, start the project, enter the plugin management page, enable the WebView plugin, and restart the project to use it.

# Loading FAQ
![image](https://user-images.githubusercontent.com/93660218/187878736-38e30ae2-fc90-470f-8429-ce1e5081280c.png)
WebView conflicts with other browser plug-ins, such as WebBrowser, WebUI, and other browser plug-ins need to be closed.

![image](https://user-images.githubusercontent.com/93660218/187878800-0bb67d94-c25a-4003-9210-46b539721fab.png)
When the WebView plug-in is loaded, the content of the plug-in needs to be compiled. Click "Yes" to recompile.

![image](https://user-images.githubusercontent.com/93660218/187878852-a62bf38e-016c-4fec-aa43-298d3c304876.png)
![image](https://user-images.githubusercontent.com/93660218/187878881-4c05ffa9-bc6e-4512-8e59-81d00e3d1382.png)

In some cases, plugin compilation requires the use of a C++ IDE development environment. There are two solutions:
Option 1: For existing projects
1. Remove the WebView plugin from the project.
2. For an existing project, in the running Editor editor, create a new C++ class for the project.
3. Put the plugin into the project again.

Option 2: For new projects
1. When selecting Blueprint or C++ for a new project, select C++
2. Put the plugin into the project.
Choose one of the above two steps and put the prepared WebView plug-in into the project.









