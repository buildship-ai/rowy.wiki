Firetable Cloud Functions add additional functionality to each table. They are required by [Derivative fields](https://github.com/AntlerVC/firetable/wiki/Derivatives), [default values](https://github.com/AntlerVC/firetable/wiki/Default-Values), and [Extensions](https://github.com/AntlerVC/firetable/wiki/Extensions).

Firetable Cloud Functions are Node.js functions that respond to all document writes in the table, using the Firestore [`onWrite` trigger](https://firebase.google.com/docs/reference/functions/providers_firestore_.documentbuilder.html#onwrite).

To make Firetable Cloud Functions available for your tables, they must first be built and deployed by [Functions Builder](https://github.com/FiretableProject/FunctionsBuilder) on [Google Cloud Run](https://cloud.google.com/run/).



<table><tbody><tr><td>

### Contents

- [Set up Functions Builder](#set-up-functions-builder)
  * [1. Deploy on Cloud Run](#1-deploy-on-cloud-run)
  * [2. Set the instance URL on Firetable](#2-set-the-instance-url-on-firetable)

</td></tr></tbody></table>




# Set up Functions Builder

## 1. Deploy on Cloud Run

[![Run on Google Cloud](https://deploy.cloud.run/button.svg)](https://deploy.cloud.run/?git_repo=https://github.com/FiretableProject/FunctionsBuilder.git)

Click the button above or [this link](https://deploy.cloud.run/?git_repo=https://github.com/FiretableProject/FunctionsBuilder.git) to deploy Functions Builder to your Firebase/Google Cloud project.

Follow the prompts to set your Cloud Run instance, enable Cloud Run API, and select the appropriate region.

## 2. Set the instance URL on Firetable

Once the deployment is complete, you’ll see the URL for your Cloud Run instance in this format:
```
https://ft-builder-[random string].a.run.app 
```

You can also go to the [Cloud Run console](https://console.cloud.google.com/run) and find the instance named `ft-builder`. Click on it to grab the URL assigned by Cloud Run.

Make sure you are signed in to Firetable with an `ADMIN` role. Click the Project Settings button on the bottom-right of the Home page and paste the URL in the Cloud Run Trigger URL field.

[[images/firetable-functions-setting.png]]
