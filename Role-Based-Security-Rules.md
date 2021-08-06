Firetable has role-based access controls using Firestore Security Rules and custom claims in Firebase Authentication.  
[Read more about custom claims ↗](https://firebase.google.com/docs/auth/admin/custom-claims)

### To use Firetable, you must:
1. Set user roles 
    - [Using Firetable CLI](#using-firetable-cli-recommended) (or)
    - [Using Node.js script](#using-nodejs-script)
2. Write Firestore Security Rules for your collections
    - [Required Firetable rules](#required-firetable-rules)
    - [Helper functions](#helper-functions)

# 1. Set user roles

## Using Firetable CLI (Recommended)

1. Download your project’s service account private key file from the Firebase Console in [Project Settings > Service Accounts.](https://console.firebase.google.com/u/0/project/_/settings/serviceaccounts/adminsdk) This is used to run Firebase Admin SDK commands on your computer.

2. Save the JSON file, without renaming it, in your current working directory.  
    The file name should look like `PROJECT-ID-firebase-adminsdk-ALPHANUMERIC-CHARACTERS.json`

3. Run the following command to set the roles of the Firebase Authentication user.  
    You can view all users in Firebase Authentication and find their emails in the [Firebase Console.](https://console.firebase.google.com/project/_/authentication/users)
    ```
    firetable auth:setRoles <email> <roles>
    ```

⚠️ Before setting any user roles, ensure that the email has a corresponding account on [Firebase Auth](https://console.firebase.google.com/project/_/authentication/users). 

### Example roles

- Give your account the `ADMIN` role for testing purposes.
    ```
    firetable auth:setRoles your_account@gmail.com ADMIN
    ```

- Give another user multiple roles, separated by commas.
    ```
    firetable auth:setRoles someone_else@gmail.com VIEWER,OPS
    ```

## Using Node.js script

Alternatively, you can run this Node.js script to set roles on a Firebase Authentication user. You can run it in your command line or as part of a Cloud Function.

**⚠️** Make sure you have your project’s service account private key JSON file from the Firebase Console in [Project Settings > Service Accounts.](https://console.firebase.google.com/u/0/project/_/settings/serviceaccounts/adminsdk)

You should also have your Firebase Project ID handy. You can find it in the [Firebase Console.](https://console.firebase.google.com/project/_/settings/general)

```js
import * as admin from "firebase-admin";

// 👉 Set your project ID. Find it in https://console.firebase.google.com/project/_/settings/general
const projectId = "YOUR_FIREBASE_PROJECT_ID_HERE";
console.log(`Running on ${projectId}`);

// 👉 Import your service account key file. Make sure to change this path if necessary.
const serviceAccount = require(`./firebase-service-account.json`);

admin.initializeApp({
  credential: admin.credential.cert(serviceAccount),
  databaseURL: `https://${projectId}.firebaseio.com`,
});
export const auth = admin.auth();


const setClaims = async (email, claims) => {
  const user = await auth.getUserByEmail(email);
  auth.setCustomUserClaims(user.uid, claims);
};

// 👉 Call the setClaims function. Set the email and roles here.
setClaims("EMAIL", {
  roles: ["ADMIN"],
});
```



# 2. Write Firestore Security Rules with user roles

⚠️ IMPORTANT: Before continuing, in case you are not familiar with Firestore Security Rules, make sure to read about it [here](https://firebase.google.com/docs/firestore/security/rules-structure).


## Required Firetable rules

**⚠️ IMPORTANT:** If you write your own custom rules, add required rules by using the example below to add role-based access to your collections. These will add required user roles with the ability to READ and WRITE to Firetable-specific collections. (Rules editor can be found under Firestore Database → Rules in [Firebase console](https://console.firebase.google.com/u/0/project/_/firestore/rules) of your project)

Make sure to give "ADMIN" user and any other user role you want (eg: INTERNAL) - access to Firetable specific collections such as (_FIRETABLE_, _FT_USERS) and any other collection you want them to be able to access using Firetable). 

```js
rules_version = '2'
service cloud.firestore {
  match /databases/{database}/documents {

    // Optionally, allow admins to read and write all documents.
    match /{document=**} {
      allow read, write: if hasRole("ADMIN")
    }
  
    // Allow users to read this collection to view Firetable tables and columns.
    match /_FIRETABLE_/settings {
      allow read: if hasRole("INTERNAL")

      match /{collection=**}/{tableName} {
        allow read: if hasRole("INTERNAL")
      }
    }

    // Allow unauthenticated read access to firetable public settings doc used for configuring signin auth and themes
    match /_FIRETABLE_/publicSettings {
       allow get:if true;
    }

    // Allow users to read and write to this collection for
    // user customizations such as filters and favorite tables.
    match /_FT_USERS/{docId} {
      allow get, update, create, write: if isOwner(docId)
    }

    // UTILITY FUNCTIONS
    function hasRole(role) {
      return role in request.auth.token.roles
    }
    function hasAnyRole(roles) {
      return request.auth.token.roles.hasAny(roles)
    }
    function isOwner(docId) {
      return request.auth.uid == resource.id || request.auth.uid == docId
    }

  }
}
```

## Helper functions

Here are some helper functions you can use to make it easier to write rules.  
[Read more about custom rules functions ↗](https://firebase.google.com/docs/firestore/security/rules-conditions#custom_functions)

```js
    // User must have one role. `role` is a string.
    function hasRole(role) {
      return role in request.auth.token.roles
    }

    // User must have at least one of the following roles. `roles` is an array of strings.
    function hasAnyRole(roles) {
      return request.auth.token.roles.hasAny(roles)
    }

    // User UID must be the same as document ID.
    function isOwner(docId) {
      return request.auth.uid == resource.id || request.auth.uid == docId
    }
```

