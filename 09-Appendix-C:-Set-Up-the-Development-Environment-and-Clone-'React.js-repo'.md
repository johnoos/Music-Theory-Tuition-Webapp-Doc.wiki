1. Install Node.js on MAC using homebrew or yarn, e.g. 'brew install node'. Refer to https://nodejs.org/en/download/package-manager/

1. Install the create-react-app node module with 'npm install -g create-react-app'.

1. Create my-react-app with 'npx create-react-app <my-react-app>. Refer to https://create-react-app.dev/docs/getting-started 

1. Go to the web app directory and issue 'npm init'. This is only required after initial installation. (This sets up package.json??)

1. Be sure to insert all node-module dependencies into package.json during development.

For a previously deployed web app (all but the build and app.yaml were destroyed):

** ASSUMPTION: The node_module directories were NOT deleted during the previous deployment; the build folder and app.yaml file were placed in a different location for deployment. **

In a CLI window:

1. The directory into which the web app directory should be created during the cloning process, should be made the current directory

1. [git clone https://github.com/johnoos/react.js-repo.git] - only if the web app workspace no longer exists.

1. Delete the .DS_Store file as it is not required.

1. Ensure the app.yaml file is present from the previous deploy - the exact same file is needed for the next deploy to the google cloud).

1. Verify that node-module directories are still intact.

1. Before each development session, npm start [if necessary]

1. When the app is ready to be deployed, see Appendix D for build and deploy instructions.