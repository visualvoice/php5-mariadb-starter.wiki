Now that you have your own fork of php5-mariadb-starter and a local clone of your fork, you can start developing inside of the Dev Container. Let's first open the local repository in VSCode. 

### Opening the Project in VSCode

1. Open VSCode
2. Click on the Documents tab in the sidebar. This should be the default tab when VSCode is opened. 
3. Click on Open Folder. 
4. Select your clone of the php5-mariadb-starter fork. 
5. Click Open.
<img width="1347" alt="Screen Shot 2023-05-17 at 8 42 15 AM" src="https://github.com/visualvoice/php5-mariadb-starter/assets/72936296/bb37c8f1-570f-4d93-8343-a650370f230e">

<br />

### Open the Dev Container

Assuming you have the Dev Containers extension installed on your VSCode, when you open the project in VSCode, there will be a pop-up in the lower right hand side of the window that says Reopen in Container. Click this button. 

<img width="1348" alt="Screen Shot 2023-05-17 at 8 43 50 AM" src="https://github.com/visualvoice/php5-mariadb-starter/assets/72936296/8bea356c-c7a1-4606-a364-fd09d88fb663">

### Debugging Issues in the Dev Container

If you placed your project directory that is not in the `visual-voice` folder, you will see an error like below. 

<img width="1347" alt="Screen Shot 2023-05-17 at 8 54 34 AM" src="https://github.com/visualvoice/php5-mariadb-starter/assets/72936296/2aaa7b64-b707-43f0-abbe-b52dc22d8e0e">

If this is the case, please modify `line 5` in the `.devcontainer/devcontainer.json` file such that it reads as below where `YOUR_DIRECTORY` is the directory path excluding the `Users/YOUR-USER/` part of the path (if on Mac). 
```
"workspaceFolder": "/workspaces/YOUR_DIRECTORY/${localWorkspaceFolderBasename}"
```
After resolving this issue, if another error persists, please click Retry. Sometimes, the previous failed build has been cached, and clicking Retry will force the Dev Container to rebuild. 

<br />

Please report any other errors in the [Issues](https://github.com/visualvoice/php5-mariadb-starter/issues) tab of the php5-mariadb-starter GitHub repository. 

## Review
Now, you should see the banner in the bottom right hand corner has changed to blue and now reads Dev Container: PHP 5, MariaDB, Nginx, PHPMyAdmin, XDebug. Note that the integrated terminal is also now running in its own tab, and the root of the terminal lives inside of your Dev Container. Note that this Dev Container is set up to persist bash history, and we can use SSH from the Dev Container to push to GitHub. 

<img width="1326" alt="Screen Shot 2023-05-17 at 9 03 24 AM" src="https://github.com/visualvoice/php5-mariadb-starter/assets/72936296/ed53b7ad-cd1d-4fd8-bb28-2af23e2c8060">

<br />

### Next Steps 
Now, learn about [Developing Inside the Dev Container](https://github.com/visualvoice/php5-mariadb-starter/wiki/Developing-Inside-the-Dev-Container)
