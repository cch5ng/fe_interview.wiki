Welcome to the fe_interview wiki!

------

Rough Notes on Heroku deployment

* use NODE_ENV condition and point express server to parcel build files (/server/dist)

* manual deployment of heroku postgres (also requires manual table creation)

* modified Procfile according to heroku instructions (but this would then require that on dev environment, need to run the BE and FE servers separately)

* at the root package.json file needed to add a flow under postinstall scripts

------

Resources

* https://devcenter.heroku.com/articles/getting-started-with-nodejs?singlepage=true

* https://devcenter.heroku.com/articles/preparing-a-codebase-for-heroku-deployment

* https://devcenter.heroku.com/articles/release-phase#when-does-the-release-command-run

* https://devcenter.heroku.com/articles/deploying-nodejs

* https://devcenter.heroku.com/articles/git#detaching-from-the-build-process

* https://devcenter.heroku.com/articles/heroku-postgresql#local-setup

* https://devcenter.heroku.com/articles/heroku-postgresql#local-setup

* https://devcenter.heroku.com/articles/config-vars

* https://stackoverflow.com/questions/44733986/how-to-run-procfile-with-multiple-commands-on-heroku

* https://github.com/heroku/heroku-buildpack-nodejs/issues/385

* https://devcenter.heroku.com/articles/multiple-environments