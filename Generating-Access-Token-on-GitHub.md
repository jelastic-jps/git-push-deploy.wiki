To generate a Personal API Token for continuous application deployment from GitHub repository via the [Git-Push-Deploy](https://github.com/jelastic-jps/git-push-deploy) add-on, follow the steps below:

1. Log in to your GitHub account and navigate to the **Settings > Personal access tokens** section.

![GitHub Generate New Token](https://github.com/jelastic-jps/git-push-deploy/blob/master/images/wiki/github-generate-token.png)

Click the **Generate new token** button.

2. In the opened page, specify any preferred **Token description** and tick _**repo**_ and _**admin:repo_hook**_ scopes.

![GitHub Token Settings](https://github.com/jelastic-jps/git-push-deploy/blob/master/images/wiki/github-token-settings.png)

Click **Generate token** at the bottom of the page.

3. Once redirected, copy and save the shown access token (it can’t be viewed again after you leave this page).

![GitHub Copy Created Token](https://github.com/jelastic-jps/git-push-deploy/blob/master/images/wiki/github-copy-token.png)

Subsequently, this hash value should be pasted into the corresponding field during the [Git-Push-Deploy](https://github.com/jelastic-jps/git-push-deploy) add-on installation.