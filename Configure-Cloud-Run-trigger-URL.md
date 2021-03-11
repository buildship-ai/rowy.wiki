## This article explains how to configure Cloud Run trigger URL.

1. Run the deploy setup shell script from `cloud_run` folder and pass in project ID, firebase token as parameters. Example: `./deploy.sh --firebase-token [YOUR FIREBASE TOKEN] --project-id [YOUR GCLOUD PROJECT ID]`, remove brackets when replacing parameters. Wait for it to finish deploy.

2. Go to [Cloud Run console](https://console.cloud.google.com/run) and there should be a cloud run named `ft-build`. Click on it to grab the URL assigned by Cloud Run.

3. Log in Firetable with an admin role, click the settings button on the bottom right of the page and this will let you configure the trigger URL. Just paste it in.