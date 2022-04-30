#### Install heroku-cli
```
brew install heroku/brew/heroku
```

#### Login to heroku
```
heroku login
```

#### Create heroku app
```
heroku create gitnoter-staging
```

#### Set heroku remote origin
```
heroku git:remote -a gitnoter-staging
```

#### Set env variables
```
heroku config:set GOVERSION=1.17
```

#### Push backend to heroku
```
git subtree push --prefix sub-folder heroku main
```