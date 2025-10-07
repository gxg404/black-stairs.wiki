The repository branches currently have the following structure:

main
  - staging
    - feature/#xx-foo
    - feature/#xx-bar

The feature branches have the Issue number instead of the #xx (e.g. #9, #15, etc.). 

When a feature is done on a feature-branch, a Pull Request (PR) pointing to `staging` is created and reviewed. When only minimal changes were made, a Copilot-review should be enough, otherwise you can request a review from another collaborator. After approval the changes can be merged into staging _without_ (!) squashing.

After a sprint (every 2 Weeks) a PR from staging to main is created, reviewed and finally merged.