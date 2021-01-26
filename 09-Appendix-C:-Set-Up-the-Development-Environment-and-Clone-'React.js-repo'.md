For a new react.js web app:

1. bootstrap -> create-react-app

1. npm init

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