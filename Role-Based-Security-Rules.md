Firetable has role-based access controls using Firestore Security Rules and custom claims in Firebase Authentication.  
[Read more about custom claims ↗](https://firebase.google.com/docs/auth/admin/custom-claims)

To use Firetable, you must:
- set user roles and
- write appropriate Firestore Security Rules for your collections.



<table><tbody><tr><td>

### Contents

- [Set user roles with the Firetable CLI](#set-user-roles-with-the-firetable-cli)
  * [Example roles](#example-roles)
- [Set user roles with a Node.js script](#set-user-roles-with-a-nodejs-script)
- [Write Firestore Security Rules with user roles](#write-firestore-security-rules-with-user-roles)
  * [Helper functions](#helper-functions)
  * [Required Firetable rules](#required-firetable-rules)

</td></tr></tbody></table>



# Set user roles with the Firetable CLI

1. Download your project’s service account private key file from the Firebase Console in [Project Settings > Service Accounts.](https://console.firebase.google.com/u/0/project/_/settings/serviceaccounts/adminsdk) This is used to run Firebase Admin SDK commands on your computer.

2. Save the JSON file, without renaming it, in your current working directory.  
    The file name should look like `PROJECT-ID-firebase-adminsdk-ALPHANUMERIC-CHARACTERS.json`

3. Run the following command to set the roles of the Firebase Authentication user.  
    You can view all users in Firebase Authentication and find their emails in the [Firebase Console.](https://console.firebase.google.com/project/_/authentication/users)
    ```
    firetable auth:setRoles <email> <roles>
    ```

⚠️ Before setting any user roles, ensure that the email has a corresponding account on [Firebase Auth](https://console.firebase.google.com/project/_/authentication/users). 

## Example roles

- Give your account the `ADMIN` role for testing purposes.
    ```
    firetable auth:setRoles your_account@gmail.com ADMIN
    ```

- Give another user multiple roles, separated by commas.
    ```
    firetable auth:setRoles someone_else@gmail.com VIEWER,OPS
    ```



# Set user roles with a Node.js script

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



# Write Firestore Security Rules with user roles

Before continuing, make sure to read [Firebase’s guide on writing Firestore Security Rules ↗](https://firebase.google.com/docs/firestore/security/rules-structure)

To apply your rules, paste them in the [Firebase Console here](https://console.firebase.google.com/u/0/project/_/firestore/rules) and make sure to **Publish** them.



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



## Required Firetable rules

**⚠️ IMPORTANT:** If you write your own custom rules, make sure you include these rules, which are required for users to read and write to Firetable-specific collections. These include the helper functions above.

Use the required rules below as an example of how to write rules for your collections with role-based access controls.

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