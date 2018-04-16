# Heroku setup tutorial

## 1. Create heroku with buildpack:
heroku create api-fastodos --buildpack https://github.com/heroku/heroku-buildpack-multi-procfile.git
### Output:
https://api-fastodos.herokuapp.com/ | https://git.heroku.com/api-fastodos.git

## 2. Setup procfiles
For each app, set PROCFILE=relative/path/to/Procfile/in/your/codebase
### Client
heroku config:set PROCFILE=client/components/App/Procfile

heroku config:set NPM_CONFIG_PRODUCTION=false

### Server
TO_BE_CONFIGURED

heroku buildpacks:add -a <app> https://github.com/heroku/heroku-buildpack-multi-procfile

example on adam-dev-ops:

heroku buildpacks:add -a api-fastodos https://github.com/heroku/heroku-buildpack-multi-procfile

## 3. Pushing your local branch changes

git push heroku <YOUR_BRANCH_NAME>:master

example:

git push heroku features/add-dev/hackdamdys:master


## X. To check out:

https://github.com/mars/create-react-app-buildpack