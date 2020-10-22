To set up Firetable, you must be comfortable with working with the command line.

You must have at least a basic understanding of how to use npm and install npm packages globally.



<table><tbody><tr><td>

### Contents

- [Installation requirements](#installation-requirements)
- [Create and set up a Firebase project](#create-and-set-up-a-firebase-project)
- [Set up Firetable with the Firetable CLI](#set-up-firetable-with-the-firetable-cli)
- [Enable your account](#enable-your-account)
- [Manually set up Firetable app](#manually-set-up-firetable-app)

</td></tr></tbody></table>



# Installation requirements

- [Git](https://git-scm.com/downloads)
- [Node](https://nodejs.org/en/download/) 10, 11, or 12
- [Yarn](https://classic.yarnpkg.com/en/docs/install/)
- [Firebase CLI](https://firebase.google.com/docs/cli) 8

Also, make sure you are logged in to your Firebase account in the Firebase CLI:
```
firebase login
```



# Create and set up a Firebase project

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
    3. Set up your own custom rules with role-based access [using our guide here.](https://github.com/AntlerVC/firetable/wiki/Role-Based-Security-Rules)

3. Upgrade project to the Blaze Plan. This is required if you upload any Firetable Cloud Functions. You can stay on the Free (Spark) Plan until you upload a Cloud Function.

4. Enable the Google sign-in method in [Authentication > Sign-in method.](https://console.firebase.google.com/project/_/authentication/providers)  
    [Firebase instructions ↗](https://firebase.google.com/docs/auth/web/google-signin)

    [[images/enable-google-sign-in.png]]



# Set up Firetable with the Firetable CLI

✅ **RECOMMENDED.** The [Firetable CLI](https://github.com/AntlerVC/firetable/tree/master/cli#readme) automates the steps required to set up the Firetable app on your computer.

If you don’t want to install and run the Firetable CLI, you can [manually set it up.](#manually-set-up-firetable-app)

1. Install the Firetable CLI globally.
    ```
    yarn global add firetable
    ```

2. Then run the following command, specifying the directory for your Firetable app.
    ```
    firetable init [directory]
    ```

3. Now you can run Firetable locally using:
    ```
    cd [directory]
    firetable start
    ```



# Enable your account

When you first sign in to Firetable, you may see an error in the bottom-left, “You must set roles for this user.”

<img src="https://raw.githubusercontent.com/wiki/AntlerVC/firetable/images/must-set-roles.png" alt="Screenshot of error" width="467" height="90" />

Firetable relies on role-based access controls. You can quickly set your account to have the `ADMIN` role with the Firetable CLI to fix this.

### [Read about how to set user roles with the Firetable CLI →](https://github.com/AntlerVC/firetable/wiki/Role-Based-Security-Rules#set-user-roles-with-the-firetable-cli)



# Manually set up Firetable app

If you don’t want to run the Firetable CLI, follow these steps:

1. Clone this repo.
    ```
    git clone https://github.com/AntlerVC/firetable.git
    ```

2. Set React app environment variables.
    - Create a .env file in the `www` directory.

    - Get the Firebase **Project ID** and **Web API Key** from your Firebase project’s **Settings** page. Click the cog icon on the left sidebar (under the Firebase logo) and click **Project settings.**

    - (Optional) Get the generated **Application ID** and **Search-Only API Key** from the Algolia **API Keys** page.
        ```
        REACT_APP_FIREBASE_PROJECT_ID = 
        REACT_APP_FIREBASE_PROJECT_WEB_API_KEY = 
        REACT_APP_ALGOLIA_APP_ID = 
        REACT_APP_ALGOLIA_SEARCH_API_KEY = 
        ```

3. Install front-end dependencies using Yarn.
    ```
    cd www
    yarn
    ```

4. Run the app locally.
    ```
    yarn start
    ```