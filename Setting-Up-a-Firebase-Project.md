Before you can use Firetable, you must have a Firebase project set up with Firestore and Firebase Authentication enabled.

1. Create a new project using the [Firebase Console.](https://console.firebase.google.com/)

    [[images/create-firebase-project.png]]

2. Create a Firestore database using the [Firebase Console.](https://console.firebase.google.com/project/_/firestore)  
    [Firebase instructions ↗](https://firebase.google.com/docs/firestore/quickstart#create)

    [[images/create-database.png]]

3. Set up Firestore Security Rules. You have three options:

    1. Use Test Mode in the database creation workflow.
    2. If you didn’t select Test Mode, but would like to allow unlimited access to the entire database for testing purposes, use the following rules. Copy and paste the following code in the [Rules tab](https://console.firebase.google.com/project/_/firestore/rules) in the Cloud Firestore section of the Firebase Console.
        ```js
        rules_version = '2';
        service cloud.firestore {
          match /databases/{database}/documents {
            match /{document=**} {
              allow read, write: if true;
            }
          }
        }
        ```
    3. Set up your own custom rules with role-based access [using our guide here.](https://github.com/FiretableProject/firetable/wiki/Role-Based-Security-Rules)

3. Upgrade project to the Blaze Plan. This is required if you upload any [Firetable Cloud Functions](https://github.com/FiretableProject/firetable/wiki/Firetable-Cloud-Functions). You can stay on the Free (Spark) Plan until you upload a Cloud Function.

4. Enable the Google sign-in method in [Authentication > Sign-in method.](https://console.firebase.google.com/project/_/authentication/providers)  
    [Firebase instructions ↗](https://firebase.google.com/docs/auth/web/google-signin)

    [[images/enable-google-sign-in.png]]

