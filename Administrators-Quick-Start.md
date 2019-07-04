# Prerequisites

* Node (v8.12)
* npm (v6.4.1)
* git/github
* Heroku cli (https://devcenter.heroku.com/articles/heroku-cli)


# Deploying the Application (Heroku)

## To create the Heroku application

1 Log into Heroku from the cli.

`heroku login`

2 Create the Heroku application.

`heroku create`


### To set up environment variables

1 Open the applications dashboard from the browser.

  * https://dashboard.heroku.com/apps

2 Click the application name. From **Settings**, click **Reveal Config Vars**.

3 For each of the following variables, copy the string into the key input. Then populate the value. Click **Add**.

  * API_ROOT

    * For ex, if the application url is http://fe-interview.herokuapp.com, then the API_ROOT value should be http://fe-interview.herokuapp.com/api/

  * CLIENT_ROOT_PROD
    * For ex, if the application url is http://fe-interview.herokuapp.com, then the API_ROOT value should be http://fe-interview.herokuapp.com/

  * JWT_SECRET
    * This will be used as a salt to encrypt authentication strings. A complex string is recommended.


## To provision the database

* Create the database for the application.

`heroku addons:create heroku-postgresql:hobby-dev`


### To create database tables

1 Install the pg module

`npm install pg`

2 Use psql to access the PostgreSQL 

`heroku pg:psql`

3 For each of the following scripts, copy the SQL contents into the console:

* /server/bin/sql/fe_user.sql	
* /server/bin/sql/question.sql	
* /server/bin/sql/question_list_custom.sql	
* /server/bin/sql/question_list_custom_question.sql	
* /server/bin/sql/test.sql
* /server/bin/sql/test_question.sql

4 Verify that the tables were created.

`\dt`

### To seed the database

1 Open the Heroku console.

`heroku run bash`

2 Run the seed script.

```
cd server
node seed_db.js
```

## To upload source to Heroku

This process will upload the source to Heroku as well as update the latest npm dependencies.


* Push github master to the Heroku remote.

`git push heroku master`


# Upgrading the Application 

1 Log into Heroku from the cli.

`heroku login`

2 Push github master to the Heroku remote.

`git push heroku master`
