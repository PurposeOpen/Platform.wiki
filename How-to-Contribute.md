We'd love to have your contributions to the Purpose Platform. Your code will help provide global movements with the tools they need to grow and affect change.

### [Style Guide](https://github.com/PurposeOpen/Platform/wiki/Style-Guide)

### Branching Model
The branching model is based on one [described](http://nvie.com/posts/a-successful-git-branching-model/) by [nvie](http://nvie.com/about/). Instead of a branch for each release, we have one long-running 'release' branch. More info on releases can be found [here](https://github.com/PurposeOpen/Platform/wiki/Versioning).

![branching model](https://purpose-platform.s3.amazonaws.com/github.wiki.images/platform_branching_model.png)

### \*Important Notes\*
- Work on a feature branch off of 'develop' branch, not master or a branch of master.
- [Rebase](http://schacon.github.io/git/git-rebase.html) instead of merge. When updating your local 'develop' branch with remote 'develop', and when updating a feature branch with changes in 'develop' branch, rebase instead of merge.

### Set Up the Repository
- [Fork, clone, and set the upstream remote](https://help.github.com/articles/fork-a-repo) for the [project](https://github.com/PurposeOpen/Platform).

### Create a Feature Branch
- Update 'develop' with upstream 'develop':  
`git fetch upstream; git checkout develop; git pull --rebase upstream develop`
- Create a feature branch:  
`git checkout branch feature_name`

### Work on a Feature
- Update 'develop' and feature branches with upstream 'develop':  
`git fetch upstream; git checkout develop; git pull --rebase upstream develop`  
`git checkout feature_name; git rebase develop;`
- Work on the feature and commit the code:  
`git add . ; git commit -m 'commit message'`
- Push feature branch to GitHub:  
`git push origin feature_name`
- Repeat these steps until the feature is complete.

### Prepare the Feature for a Pull Request
- Update 'develop' and feature branches with upstream 'develop':  
`git fetch upstream; git checkout develop; git pull --rebase upstream develop`  
`git checkout feature_name; git rebase develop;`
- Make sure all tests pass.
- Push feature branch to GitHub:  
`git push origin feature_name`

### Submit a Pull Request
- [Submit a pull request](https://help.github.com/articles/using-pull-requests) via GitHub.

***

For more details on using GitHub with this workflow, see the [diaspora project's](https://github.com/diaspora/diaspora/wiki/Git-Workflow) docs, which served as a model for ours.