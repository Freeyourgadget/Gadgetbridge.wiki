## How to create a new release
0. Make sure you are on master and on current HEAD
1. fetch and rebase weblate repo
2. Add/commit translations, if applicable
3. Update CHANGELOG.md and commit
4. Adjust **versionName** and **versionCode** in app/build.gradle
5. Unarchive Github, push to it
6. Make sure it builds and testcases succeed
7. Archive Github
8. Push the changes
9. Tag the version and push the tag
10. Party!
