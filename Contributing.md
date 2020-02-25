# How to contribute

Which branch:
* Make your pull request target master.

## Pull request criteria

* At least one commit message in the PR starts with Fixes #id : where id is an issue tracker id. This allows automated release notes generation. Also GitHub will track the issue and close it when the PR is merged.
* Include tests
* For new features consider adding new documentation item in Readme file
* Also, look at the GitHub's Pull Request guide

## General info
* Comment on issues or pull requests.
* Please suggest changes to documentation when you find something unclear.
* You can create a fork of Scaffolding project in no time. Go to the github project and "Create your own fork". Create a new branch, commit, ..., when you're ready let us know about your pull request so we can discuss it and merge the PR!

## More on pull requests

The  Scaffolding project has now a continuous release bot, that means that each merged pull request will be automatically released in a newer version of the plugin. For that reason each pull request has to go through a thorough review and/or discussion.

Things we pay attention in a PR :

* On pull requests, please document the change, what it brings, what is the benefit.
* Clean commit history in the topic branch in your fork of the repository, even during review. That means that commits are rebased and squashed if necessary, so that each commit clearly changes one things and there are no extraneous fix-ups.
  
_Exemple gratia_:

  ```
  Fixes #73 : The new feature
  Fixes #73 : Refactors this part of Mockito to make feature possible
  ```
* In the code, always test your feature / change, in unit tests.

    For that matter it's possible to commit semantic changes. Tests are an asset, so is history.

