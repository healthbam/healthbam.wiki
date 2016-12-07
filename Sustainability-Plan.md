# Sustainable Technology

We chose the most popular of nearly everything in the hopes that future teams
and contributors would have an easier time carrying the torch. 

* We chose Spring Boot because it makes setup and configuration of popular frameworks easy
(which is one of the most frustrating things about Java projects).
* We chose Java because it is one of the most popular languages based on the number of developers, libraries, etc. ( http://www.tiobe.com/tiobe-index/ )
* We chose Spring because it is one of the most popular Java frameworks.
* We chose Hibernate because it is the most popular Java ORM.
* We chose PostrgreSql because it is a popular and free DBMS.
* We chose AngularJS because it is one of the most popular JavaScript frameworks.

Also see [Frameworks](Frameworks).


# Integrations

Integrations are a potential risk to sustainability, because you are tying the success of your application to the fate of others.
For this reason we minimized our third-party dependencies, and are only using popular and stable partners.

We chose OAuth to offload most details of user management and authentication to elsewhere.  This prevents us from having to write and maintain much user management code, uses a more trusted source to get the details right (Google), and doesn't force our users to have to learn another username and password only for our system.  We originally went with Auth0, which aims to simplify these auth details and present a single API for multiple logins (Google, Facebook, Twitter, etc.), however, to reduce our reliance on as many 3rd party services (that might go away in the future or stop being free), we decided to use Google's OAuth directly (we were already dependent on Google services anyway).

Also see [System Architecture](System-Architecture).


# Testing

To make future maintenance easier, we are thoroughly unit testing and documenting our code.
Our code is open-source, and available for contributions from anyone on GitHub.

Also see [Client Overview](Client-Overview) and [Server Overview](Server-Overview).


# Cost

We developed using the free tier of all services.  We found the free tier sufficient for low amounts of activity, which is what is expected for HMHBGA's usage.  The cheapest "hobby" tier of Heroku will improve user experience by taking away the potentially slow request when a VM is spun back up.  We explained the costs and trade-offs to HMHBGA and the hobby tier was probably the right mix of cost and benefits.  Upgrading is at the discretion of the Healthy Mothers, Healthy Babies Coalition of Georgia customer, however, we went ahead and setup their account with the hobby tier and associated a gift card to it.  This has been communicated and will be handed over to them either in person or mail.


# Scalability

If the website receives much higher traffic than was anticipated, we have the option of paying for more nodes in the cloud.  Everything in the app is designed to be scalable in the cloud (everything is stateless other than the DB).  It should be a simple configuration (and boost in cost) in Heroku to scale up.


# Manageability

We chose a cloud infrastructure (Heroku) to limit the effort required to manage the servers, code updates, etc.  Heroku makes it very easy to deploy new code, restart and reconfig the "server", and see activity/metrics/etc.
