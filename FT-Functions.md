# FT Functions

Firetable cloud functions are an onWrite Trigger cloud functions that can be setup for each Firetable (collection/collectionGroup/subCollection) table, to enable backend functionality of Firetable.

### Firetable features that require FT Functions
* [Sparks](https://github.com/AntlerVC/firetable/wiki/Sparks)
* Derivatives
* Row initialisation (Dynamic default values)

## Setting up cloud Run FT Builder

### Prerequisites

You'll need a firebase CI Token to allow the [Cloud Run](https://cloud.google.com/run) project to automatically deploy new ft functions.

ensure that you have [firebase-tools](https://www.npmjs.com/package/firebase-tools) installed locally
run the following command in your terminal ```firebase login:ci``` complete the authentication prompt. Then return to the terminal for the firebase token.

### Deployment

1. Run the deploy setup shell script from the `ft_build` folder and pass in project ID, firebase token as parameters. Example: 
```
cd ft_build
./deploy.sh --firebase-token [YOUR FIREBASE TOKEN] --project-id [YOUR GCLOUD PROJECT ID]
```
Note: remove brackets when replacing parameters. Wait for it to finish deploy.

2. Go to [Cloud Run console](https://console.cloud.google.com/run) and there should be a cloud run named `ft-build`. Click on it to grab the URL assigned by Cloud Run.

3. Log in Firetable with an admin role, click the settings button on the bottom right of the home page and this will let you configure the trigger URL. Just paste it in.