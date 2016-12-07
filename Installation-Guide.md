## Google Setup

1. Go to https://console.developers.google.com
2. Create a project
3. In that project, Enable APIs for: "Google Maps Javascript API", "Google Maps Geocoding API", and "Google+ API"
4. In that project, go to Credentials
5. Create API key
6. Edit the API key created and select None for Key restriction (this API key will be configured in GOOGLE_GEOCODE_CLIENT_ID in Heroku)
7. Click Save
8. Create OAuth 2.0 client ID (Web Application)
9. The client id and secret will be configured in GOOGLE_OAUTH_CLIENT_ID and GOOGLE_OAUTH_CLIENT_SECRET in Heroku
10. Set the following Authorized JavaScript origins: "https://hmhbga.herokuapp.com" and "http://localhost:8080" (the localhost origin is used for developers to be able to run locally)
11. Set the following Authorized redirect URIs: "https://hmhbga.herokuapp.com:443/views/oauth-callback" and "http://localhost:8080/views/oauth-callback" (the localhost URI is used for developers to be able to run locally)
12. Click Save
13. In credentials, go to OAuth consent screen
14. Configure Product name: HMHBGA
15. Configure Homepage URL: https://hmhbga.herokuapp.com
16. Configure Product logo URL: https://hmhbga.herokuapp.com/images/hmhb-logo.png
17. Click Save

## Heroku Setup:

1. Configure postgres plugin: Overview -> Configure add-ons -> type “postrgres” -> add "Heroku Postgres :: Database" as hobby dev (this will cause the adding of DATABASE_URL in your config vars)
2. Go to Settings and reveal config vars
3. Add GOOGLE_GEOCODE_CLIENT_ID (this comes from the google console API key you created)
4. Add GOOGLE_OAUTH_CLIENT_ID (this comes from the google console oauth 2.0 client ID you created)
5. Add GOOGLE_OAUTH_CLIENT_SECRET (this comes from the google console oauth 2.0 client ID you created)
6. Add HMHB_JWT_SECRET (base64 encode your secret, this secret can be anything and doesn't have to be remembered, so the more random the better)

Note: If you don't have a base64 utility on your computer, you can base64 encode your secret with a webapp like:
* https://www.base64encode.org/
* http://base64encode.net/

## Heroku DB Setup:

TODO: [Issue #325](https://github.com/healthbam/healthbam/issues/325) - Maybe move the initial-data.sql and initial-schema.sql back to the spring-boot src/main/resources/data.sql and src/main/resources/schema.sql so this can happen automatically (you will have to figure out how to detect that the tables are already created and populated and not wipe the data every time)

You need to populate the tables and initial data from step 1 in Heroku Setup.

Note: This requires you to be a collaborator to the Heroku app.

1. Clone the project: git clone git@github.com:healthbam/healthbam.git
2. Make sure you have Heroku CLI / Toolbelt installed and setup: https://devcenter.heroku.com/articles/heroku-cli
3. Add heroku as a remote: git remote add heroku https://git.heroku.com/hmhbga.git
4. In the project's top level directory, run: heroku pg:psql
5. In the psql prompt, run the initial schema script: DATABASE=> \i database/initial-schema.sql
6. In the psql prompt, run the initial data script: DATABASE=> \i database/initial-data.sql
7. Exit the psql prompt: DATABASE=> \q

1. 
### (optional) Heroku - Auto-deploy

1. In Deploy, setup GitHub as deployment method
2. Connect GitHub app
3. Enable automatic deploys

### (optional) Heroku - Add Collaborators

1. In Access, add any collaborators that you want to be allowed to see config, restart servers, etc.
