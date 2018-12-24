Version systems lets you to track your project by saving every commited version of the project and make you have to comment while commiting a version. Commiting means you are saving the new modifications of the project to git. Also it is useful for team projects where everybody works on different parts of the project. You can create a new branch in git and after your work is done you can merge your branch in the master branch. This way everybody works on the same project without blocking anybody.
### Git Commands Used In This Project

These commands are for saving the users information. You have to run these to push any modifications.

```
git config --global user.name "YOUR NAME"
git config --global user.email "youremail@example.com"
```

This command is for cloning a repository

```
git clone https://github.com/REPO_URL
```

This command is for creating a new local git repository in a folder

```
git init
```

This command is for adding a remote git repository to a local git repository

```
git remote add origin https://github.com/REPO_URL
```

These commands are for adding a new file, commiting the modifications and pushing the commit to the repository

```
git add FILENAME
git commit -m "COMMIT_MESSAGE"
git push -u origin master
```