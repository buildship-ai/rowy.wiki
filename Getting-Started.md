To set up Firetable, you must be comfortable with working with the command line and have at least a basic understanding of how to use npm to install packages globally.

Before you can use Firetable, you must have a Firebase project set up with Firestore and Firebase Authentication enabled.  
[Setting up a Firebase project →](https://github.com/FiretableProject/firetable/wiki/Setting-Up-a-Firebase-Project)


Interested in a cloud version instead of self hosting? [Email us](mailto:hello@firetable.cloud) :)
<table><tbody><tr><td>

### Contents

- [Installation requirements](#installation-requirements)
- [Set up Firetable: Using Firetable CLI (Recommended)](#set-up-firetable-using-firetable-cli)
- [Set up Firetable: Manually](#set-up-firetable-manually) 

</td></tr></tbody></table>



# Installation requirements

- [Git](https://git-scm.com/downloads)
- [Node](https://nodejs.org/en/download/) 10+
- [Yarn](https://classic.yarnpkg.com/en/docs/install/) 1
- [Firebase CLI](https://firebase.google.com/docs/cli) 8+

Also, make sure you are logged in to your Firebase account in the Firebase CLI:
```
firebase login
```


# Set up Firetable: Using Firetable CLI

✅ **RECOMMENDED** 

[Firetable CLI](https://github.com/FiretableProject/firetable-cli#readme) automates the steps required to set up the Firetable app on your computer.

_Alternatively, if you don’t want to install using Firetable CLI, you can [set it up manually](#set-up-firetable-manually) using the instructions in the next section._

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

### Note: Enable your account

When you first sign in to Firetable, you may see an error in the bottom-left, “You must set roles for this user.”

<img src="https://raw.githubusercontent.com/wiki/FiretableProject/firetable/images/must-set-roles.png" alt="Screenshot of error" width="467" height="90" />

Firetable relies on role-based access controls. You can quickly set your account to have the `ADMIN` role with the Firetable CLI using the [instructions here.](https://github.com/FiretableProject/firetable/wiki/Role-Based-Security-Rules#set-user-roles-with-the-firetable-cli)


# Set up Firetable: Manually

If you don’t want to [setup using Firetable CLI](#set-up-firetable-using-firetable-cli) as described above, then follow these steps:

1. Clone this repo.
    ```
    git clone https://github.com/FiretableProject/firetable.git
    ```

2. Set React app environment variables.
    - Create a .env file in the `www` directory.

    - Get the Firebase **Project ID** and **Web API Key** from your Firebase project’s **Settings** page. Click the cog icon on the left sidebar (under the Firebase logo) and click **Project settings.**
        ```
        REACT_APP_FIREBASE_PROJECT_ID = 
        REACT_APP_FIREBASE_PROJECT_WEB_API_KEY = 
        ```
    - (Optional) Get the generated **Application ID** and **Search-Only API Key** from the Algolia **API Keys** page.
        ```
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