Our workflow looks as follows:

### 1. Creating a branch for new features:

- When we receive a new task or issue, we create a separate branch from the `develop` branch. The branch name should start with `feature-`, followed by a description of the implemented functionality, for example: `feature-adding-login-service`.

To create a branch, follow these steps:

```
git pull origin develop
git checkout -b feature-your-text
```

**Ensure you are on the `develop` branch before creating your feature branch**

### 2. Working on the feature:
- Work on your functionality in the newly created branch. Regularly commit your changes to maintain a clear history of your work.

### 3. Updating the `develop` branch:

- Once the functionality is complete, ensure the develop branch is up to date. Someone may have updated it while you were working on your feature, potentially causing conflicts that you'll need to resolve.
- To update `develop`, switch to the `develop` branch and pull the latest changes:
```
git checkout develop
git pull origin develop
```

### 4. Rebasing onto develop:
- Next, switch back to your feature branch and rebase it onto the updated develop branch to ensure your feature aligns with the latest changes:
```
git checkout feature-your-text
git rebase develop
```
 
- If Git encounters any conflicts during the rebase, the process will pause to allow you to manually resolve the conflicts (as we practiced in the previous lab).
- After resolving the conflicts, stage the changes (use git add <file> for each modified file), then continue the rebase process by running:
```
git rebase --continue
```

### 5. Creating a Merge Request:
- After finishing your work and thoroughly testing your feature, create a merge request from your `feature-...` branch into the `develop` branch using GitLab
- The merge request will then be reviewed and approved by other team members before being merged.

Following this workflow ensures that our application stays updated, and conflicts are resolved effectively before merging features into the main development branch.
