## Changes to the page

- always develop on a branch created from develop
- upon completing a feature, PR to develop
- check the code, merge PR
- build site for staging environment: `JEKYLL_ENV=staging bundle exec jekyll build`
- deploy to staging environment: `firebase use [staging project name]`, `firebase deploy --only hosting`
- check if everything works properly
- create release branch
- bump version number in version.txt
- PR and merge to master
- build site for production environment: `JEKYLL_ENV=production bundle exec jekyll build`
- deploy to staging environment: `firebase use [production project name]`, `firebase deploy --only hosting`
- create new release
- update develop branch from release branch
- delete release branch

## New content
- …