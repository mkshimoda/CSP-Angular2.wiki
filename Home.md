# Angular 2 Deployment on a SharePoint Add-in

## Prerequisites
### Node.js and NPM
Have latest LTS version of [Node.js](https://nodejs.org/en/) installed.  We are running node v6.11.2 and npm v3.10.10.  You can check what version of each you are running by typing `npm -v` or `node -v` in the command prompt.

### Visual Studio
Have Visual Studio Professional 2015 installed + install any necessary add-ons to run SharePoint apps. This assumes you already have the SharePoint add-in (SPFX) set up locally and have a general knowledge of how to work with it.

### Angular CLI
Install Angular CLI globally using `npm install -g angular-cli@latest`.  Test by running `ng --help` to see a list of options.  If you get an error saying "Command not found", you may need to add npm to your PATH.

### Git BASH (or similar client)
I prefer to use a BASH shell over the Windows Command Prompt. 

## Setting up the front end
1. Clone repo locally
2. Run `npm install` from the directory containing `package.json`.  This will install all the packaged dependencies for the project.  If there is a preexisting `node_modules` folder, it is recommended that you delete it (`rm -rf node_modules`) and do a fresh npm install. 
3. Run `ng serve` to serve the Angular project locally.  Watch the command prompt for errors. You can view your work at localhost:4200.  Angular CLI watches your files, so saving a file after editing it should trigger a new build of the project, and the status/errors will be shown on the command prompt accordingly. To kill the server, press `ctrl + C`. 

## Deploying The App
Prior to attempting to deploy, you should ensure that the app works locally.
1. Build the Angular project using `ng build --prod`.  This will build the app in production mode, and create a `dist/` directory where the bundled files will be stored.  
2. Open the project with the SharePoint app.
3. Delete the existing `dist/` directory in the SharePoint app. 
4. Copy + paste the `dist/` folder from the Angular project into the SharePoint project. Make sure it's in the same location as the previous `dist/` folder.
5. Ensure that the `dist/` folder is marked as being included in the project.  This step is extremely important!  If it is not, right-click the folder and select "Include in project".  
6. Rename the bundled files within the `dist/` folder.  They will be named *[name].[random string].bundle.js*. Remove the random string so that the files are named *[name].bundle.js*.  For example, *main.2a55f1e56a9688b0e406.bundle.js* becomes *main.bundle.js*. 
7. Ensure that the .js files you just renamed are being referenced properly in *Default.aspx*. This is just a sanity check.
8. Deploy the app to SharePoint.  Do whatever you need to do before this to make you feel better (clean the solution, rebuild the project, whatever), then click **Deploy Solution**.  After the previous one has been uninstalled, and the new one is installed (usually takes a few minutes), you will be taken to the SharePoint page.  

If you encounter any problems, you will need to check for console errors on the SharePoint page and work backwards from there. 
 