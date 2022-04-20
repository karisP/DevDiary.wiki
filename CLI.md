I will add things I've learned about CLI here.

# Git CLI

## Getting the latest
1. `git checkout main`
2. `git fetch origin`
3. `git pull`

## Merging the latest into my branch
1. `git checkout my-branch`
2. `git merge main`

## Creating a new branch
`git checkout -b my-new-branch`

## Committing
1. `git add .` - stages all changes
2. `git commit -m "first commit message"` - commits the changes
3. `git push` - now the branch and its changes will be on github

## Moving files while saving git history
`git mv currentpath newpath`<br/>
ex: `git mv src/components/Banner/Banner.tsx src/components/Banner/v1/Banner.tsx`

# Other CLI commands
`code .` 
* Opens the current directory
* Use case: After cloning a repo, `cd` into the directory then open it via `code .`.

`rm -rf node_modules && npm i`
* Wipes the node modules and reinstalls them
* Use case: a team member has made major versioning changes