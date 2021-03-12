# FT Functions

Firetable cloud functions are an onWrite Trigger cloud functions that can be setup for each Firetable (collection/collectionGroup/subCollection) table, to enable backend functionality of Firetable.

### Firetable features that require FT Functions
* [Sparks](https://github.com/AntlerVC/firetable/wiki/Sparks)
* Derivatives
* Row initialisation (Dynamic default values)

## Setting up cloud Run FT Builder

### Prerequisites

You'll need a firebase CI Token to allow the [Cloud Run](https://cloud.google.com/run) project to automatically deploy new ft functions.

Ensure that you have [firebase-tools](https://www.npmjs.com/package/firebase-tools) and [gcloud](https://cloud.google.com/sdk/docs/install) installed locally.

Prepare a Firebase Token by running the following command in your terminal ```firebase login:ci``` complete the authentication prompt. Then return to the terminal for the firebase token.

### Deployment

Run the deploy setup shell script from the `ft_build` folder and pass in project ID, firebase token as parameters. Example: 
```
cd ft_build
./deploy.sh --firebase-token [YOUR FIREBASE TOKEN] --project-id [YOUR GCLOUD PROJECT ID]
```
Note: remove brackets when replacing parameters. Wait for it to finish deploy.

Go through the gcloud cli prompts, enabling Cloud Run API and selecting the region

Once the deployment is complete you should see URL for the cloud run instance 
Example 
```
https://ft-builder-[random string].a.run.app 
```
You can also go to [Cloud Run console](https://console.cloud.google.com/run) and there should be a cloud run named `ft-builder`. Click on it to grab the URL assigned by Cloud Run.

Make sure you are Logged in Firetable with an ADMIN role, click the settings button on the bottom right of the home page and this will let you configure the trigger URL. Just paste it in.

