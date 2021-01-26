Follow the 5 steps in https://medium.com/javascript-in-plain-english/quickly-deploy-your-react-app-on-googles-app-engine-6bb97480cc9c - the steps in this URL are summarised below/ Python3 is a requirement but is already installed on the MAC.

Using the above url:

1. Delete any older projects (and other resources?). 

1. Create project in gcloud (make a note of the project-ID) -> https://console.cloud.google.com/appengine/start?project=jo-music-theory-v091&folder&organizationId

1. Create a google app in it (see instructions in the above url).

1. [Download the gcloud kit to the home directory and expand, make the home directory the current directory, then run ./google-cloud-sdk/install.sh - this is a once-off step and has already been done.]

1. Close the CLI window and open a new one to update the PATH, now with gcloud in it. 

1. Make the web app the current directory and run 'npm run build'. Move the build directory and app.yaml file to a temporary deployment workspace and make it the current directory. See the docn repo for its contents - alternatively, see the url with the 5 steps above.

1. run 'gcloud init', then 'gcloud app deploy' while in the temporary deployment workspace.