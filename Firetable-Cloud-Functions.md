# FT Functions

Firetable cloud functions are an onWrite Trigger cloud functions that can be setup for each Firetable (collection/collectionGroup/subCollection) table, to enable the backend functionality of Firetable.

### Firetable features that require FT Functions

* [Derivatives](https://github.com/AntlerVC/firetable/wiki/Derivatives) 
* [Default Values](https://github.com/AntlerVC/firetable/wiki/Default-Values)
* [Sparks](https://github.com/AntlerVC/firetable/wiki/Sparks)


For Firetable cloud functions to be available they need to be built and deployed by the ft-builder cloud

## Setting up cloud Run FT Builder


click this [link](https://deploy.cloud.run/?git_repo=https://github.com/FiretableProject/FunctionsBuilder.git) and go through the  prompts to set your cloud run builder intance, enabling Cloud Run API and selecting the region

Once the deployment is complete you should see URL for the cloud run instance 
Example 
```
https://ft-builder-[random string].a.run.app 
```
You can also go to [Cloud Run console](https://console.cloud.google.com/run) and there should be a cloud run named `ft-builder`. Click on it to grab the URL assigned by Cloud Run.

Make sure you are Logged in Firetable with an ADMIN role, click the settings button on the bottom right of the home page and this will let you configure the trigger URL. Just paste it in.

[[images/firetable-functions-setting.png]]
