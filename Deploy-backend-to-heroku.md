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

#### Add Procfile to pass arguments to application
```
cd ..
heroku git:clone -a gitnoter-staging 
cd gitnoter-staging
```
Create a file named `Procfile` with below content
```
web: bin/gitnoter serve
```
Push the changes
```
git add Procfile
git commit -m "Add Procfile"
git push heroku master
```