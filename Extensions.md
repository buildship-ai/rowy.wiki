# Intro

Extensions are cloud functions that simplify integrations with Firestore.

**Extensions require [FT-Build](https://github.com/AntlerVC/firetable/wiki/FT-Functions#setting-up-cloud-run-ft-builder) to be setup**

Extensions that integrate 3rd party services use [Google Secret Manager](https://cloud.google.com/secret-manager) to store and access the secrets of the services. Ensure that the Secret Manager is enabled and the required secret added before using the extension in Firetable.

## Extensions anatomy

* type - name of the extension
* triggers - create/update/delete
* shouldRun - enable the extension
* requiredFields - required columns fields for this extension 
* sparkBody - data for your extension to run


## algoliaIndex [(Source Code)](https://github.com/AntlerVC/firetable/blob/rc/ft_build/sparksLib/algoliaIndex.ts)

Keeps an Algolia index synced up with a Firestore collection.


### Example:

```
{
    type: 'algoliaIndex',
    triggers: ['create', 'update', 'delete'],
    shouldRun: true,
    requiredFields: ["firstName",'lastName',"email"],
    sparkBody: {
      fieldsToSync: [
        "firstName",
        "lastName",
        "email",
        "preferredName",
        "profilePhoto",
        "personalBio",
      ],
      index: 'users',
      row:({row})=>row,
      objectID: ({ ref }) => ref.id,
        }
    },
```

### Secret Manager setup:

Secret Name: ```algolia```

Secret Value: 
```
{"appId":"YOUR_ALGOLIA_APP_ID","adminKey":"YOUR_ALGOLIA_ADMIN_KEY","searchKey":"YOUR_ALGOLIA_SEARCH_KEY"}
```

## slackMessage [(Source Code)](https://github.com/AntlerVC/firetable/blob/rc/ft_build/sparksLib/slackMessage.ts)

Sends slack messages, 

### Secret Manager setup:

Secret Name: ```slack```

Secret Value: 
```
{"token": "SLACK_APP_TOKEN", "signingKey": "YOUR_SLACK_APP_SIGNING_KEY"}
```

## sendGridEmail [(Source Code)](https://github.com/AntlerVC/firetable/blob/rc/ft_build/sparksLib/sendgridEmail.ts)

Integrates with Sendgrid to simplify sending emails

### Secret Manager setup:

Secret Name: ```sendgrid```

Secret Value: 
```
SENDGRID_API_KEY
```

## twilioMessage [(Source Code)](https://github.com/AntlerVC/firetable/blob/rc/ft_build/sparksLib/twilioMessage.ts)

Integrates with twilio to simplify sending SMS/Whatsapp messages

### Secret Manager setup:

Secret Name: ```twilio```

Secret Value: 
```
{ "accountSid":"TWILIO_SID", "authToken":"TOKEN" }
```