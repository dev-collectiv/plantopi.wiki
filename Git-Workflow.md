## Step by Step Workflow
1. main [pull]
2. gcb [new-branch] - checkout a branch to work on a particular feature
3. gc [new-branch] - commit changes to new branch [using commitizen]
4. gco && gl [main] - once done working on new-branch, switch to main and pull request
5. gco [new-branch] - merge main into new-branch
6. gp [new-branch] - if no conflict or once conflict is resolved, push to origin [new-branch]
7. [on github] create pr from remote new-branch to remote main. pr must be reviewed by other teammate.


- gcb - [git checkout -b] 
- gco - [git checkout] 
- gc - [git commit]
- gp - [git push]
- gl - [git pull]