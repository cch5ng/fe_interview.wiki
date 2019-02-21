Welcome to the fe_interview wiki!

------

Rough Notes on Heroku deployment

* use NODE_ENV condition and point express server to parcel build files (/server/dist)

* manual deployment of heroku postgres (also requires manual table creation)

* modified Procfile according to heroku instructions (but this would then require that on dev environment, need to run the BE and FE servers separately)

* at the root package.json file needed to add a flow under postinstall scripts
