This is a developer guide for batnoter projects.

## Filter a database in pgAdmin.
This is helpful in case of using heroku database service. If not filtered the pgAdmin will show hundreds of databases in the list.
To show only your specific database, Go to `Connection Properties > Advanced > DB restriction` and type your database name in the `DB restriction` field.

## Creating redux typescript project
```
npx create-react-app frontend --template redux-typescript
npm install sass
```

## Add new migration file to backend migrations
```
make addmigration file=create_notes_table
```

## Setting up application for demo
* Create a new github account for demo. (To use existing account, delete repo with name `notes` from the account if there is any)
* If using existing github account that was used with batnoter earlier. Run the below query to delete the default repo preference.
```
delete from batnoter.default_repos where user_id = (select id from batnoter.users where email = '<EMAIL>');
```
* Revoke the batnoter application if present in the github account. [https://github.com/settings/applications](https://github.com/settings/applications)
* Use guest account in chrome when recording demo.
* Login to github account already to avoid typing github credentials in the demo.