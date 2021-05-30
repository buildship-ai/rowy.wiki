We release updates to Firetable through this Git repository’s main branch. You can [view releases here](https://github.com/FiretableProject/firetable/releases).

To update Firetable, you must be comfortable with working with the command line and have a basic understanding of Git.

The procedure to update Firetable depends on how you downloaded Firetable.



<table><tbody><tr><td>

### Contents

- [You used the Firetable CLI or cloned this repo](#you-used-the-firetable-cli-or-cloned-this-repo)
  * [You committed changes](#you-committed-changes)
- [You forked Firetable](#you-forked-firetable)
- [Rebuild and redeploy Firetable](#rebuild-and-redeploy-firetable)

</td></tr></tbody></table>



# You used the Firetable CLI or cloned this repo

If you used the Firetable CLI or cloned this repo and did not change the Git remotes, you can easily update Firetable with this command in the Firetable directory:

```
git pull origin master
```
Update frontend dependencies 
```
cd www
yarn
```
check to that your .env file (environment variables) are configured correctly [details](https://github.com/FiretableProject/firetable/wiki/Getting-Started#manually-set-up-firetable-app).

To run the app locally 

```
yarn start
```







## You committed changes

If you committed any changes to the code, excluding adding config files, you can run the same command above.

You may see the following in your terminal:
```sh
Merge branch 'master' of https://github.com/FiretableProject/firetable
# Please enter a commit message to explain why this merge is necessary,
# especially if it merges an updated upstream into a topic branch.
```

If the terminal says `nano` above that, press `Ctrl` + `X` to merge the changes.  
If it does not, you may be using vim. Press `Esc`, then type `:wq`, then hit `Enter` to merge the changes.

If a merge conflict, you must resolve them before continuing. [Read GitHub’s guide on addressing merge conflicts ↗️](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/addressing-merge-conflicts)

If you have any other issues, [read GitHub’s guide to Git ↗️](https://docs.github.com/en/free-pro-team@latest/github/using-git/using-common-git-commands)



# You forked Firetable

If you forked Firetable using GitHub and cloned your fork repository, your `origin` remote will be set to your fork.

1. Set this repository as the `upstream` repository.
    ```
    git remote add upstream https://github.com/FiretableProject/firetable.git
    ```

2. Fetch the latest commits from this repository.
    ```
    git fetch upstream
    ```

3. Check out your fork’s local master branch.
    ```
    git checkout master
    ```

4. Merge the changes from `upstream/master` into your local master branch.
    ```
    git merge upstream/master
    ```
    If you have made any changes to the code, you will likely face a merge conflict. You must resolve them before continuing.  
    [Read GitHub’s guide on addressing merge conflicts ↗️](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/addressing-merge-conflicts)

5. Push your changes to your fork.
    ```
    git push
    ```



# Rebuild and redeploy Firetable

Once you have received the latest updates to Firetable on your local repository, you should rebuild and redeploy Firetable to your web host.

If you’re using Firebase Hosting (or used the Firetable CLI to deploy before), you can use the Firetable CLI to rebuild and redeploy:

```
cd www
yarn build
yarn deploy
```

[Firetable CLI Manual →](https://github.com/FiretableProject/firetable-cli#readme)