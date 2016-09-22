The windows client for git is GIT Bash

`git init` => Initialize empty repository.

`git status` => get status on current commit / current stage.
`git add` + `<path to file>` => add files to repository

### Git commit 

Save a current state to the git history. 
``` 
$ git commit -m "<your-message>"
```

`git log` => show a log of all the commit you did **on the current branch**

## `git checkout` 
Return to a specified state.

### Config you username and email
```
git config user.name "fooBar"
git config user.email foobar@gmail.com

```

`git remote add <remote-repo-name(origin)> <remote-repo-url>` => add a remote repository. (github / bitbucket etc...)

`git pull origin master` && `git push origin master` => pull or push the current branch to the master