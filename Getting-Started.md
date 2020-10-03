# Before you begin

To set up Firetable, you must be comfortable with working with the command line.

You must have at least a basic understanding of how to use NPM and install NPM packages globally.



# Installation requirements

- [Git](https://git-scm.com/downloads)
- [Node](https://nodejs.org/en/download/) 10, 11, or 12
- [Yarn](https://classic.yarnpkg.com/en/docs/install/)
- [Firebase CLI](https://firebase.google.com/docs/cli)



# Create and set up a Firebase project

Before you can use Firetable, you must have a Firebase project set up with Firestore and Firebase Authentication enabled.

1. Create a new project using the [Firebase Console.](https://console.firebase.google.com/)
2. Create a Firestore database. [(Firebase instructions)](https://firebase.google.com/docs/firestore/quickstart#create)
3. Set up Firestore Security Rules. You have three options:

    1. Use Test Mode in the database creation workflow.
    2. If you didn’t select Test Mode, but would like to allow unlimited access to the entire database for testing purposes, use the following rules. Copy and paste the following code in the **Rules** tab in the Cloud Firestore section of the Firebase Console.
        ```
        rules_version = '2';
        service cloud.firestore {
          match /databases/{database}/documents {
            match /{document=**} {
              allow read, write: if true;
            }
          }
        }
        ```
    3. Set up your own custom rules with role-based access [using our guide here.](RULES.md)

3. Upgrade project to the Blaze Plan. This is required if you upload any Firetable Cloud Functions. You can stay on the Free (Spark) Plan until you upload a Cloud Function.

4. Enable the Google sign-in method in **Authentication / Sign-in method**. [(Firebase instructions)](https://firebase.google.com/docs/auth/web/google-signin)



# Set up Firetable with the Firetable CLI

✅ **RECOMMENDED.** The Firetable CLI automates the steps required to set up the Firetable app on your computer.

Install the Firetable CLI globally.

```
yarn global add firetable
```

Then run the following command, specifying the directory for your Firetable app.

```
firetable init [directory]
```

Now you can run Firetable locally using:

```
cd [directory]
firetable start
```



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

4. Run app locally.
    ```
    yarn start
    ```