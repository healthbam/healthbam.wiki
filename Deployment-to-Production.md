When a unit of work is complete (fully implemented and tested) it can be deployed to the live production system running at [https://hmhbga.herokuapp.com](https://hmhbga.herokuapp.com).

When Healthy Mothers, Healthy Babies Coalition of Georgia is ready for the code to be deployed, they need to log into their [heroku dashboard](https://dashboard.heroku.com), and open the configuration for the hmhbga application.

From the hmhbga application dashboard, select the "Deploy" tab at the top of the screen.
On the Deploy page, scroll to the bottom and find the "Manual deploy" section.
Assuming the changes that are ready to be deployed are what is currently merged into the "master" branch,
ensure that "master" is the selected branch, and then click the "Deploy Branch" button.
This will build and deploy the code on the master branch to the hmhbga heroku server.
There may be up to a few minutes of downtime while this occurs.

[![Heroku deployment](resources/HerokuDeploy.png "Heroku deployment")](resources/HerokuDeploy.png)
