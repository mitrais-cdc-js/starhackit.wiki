## Backend:
* Engine use Koa instead of Express. Koa is next generation web framework for NodeJs designed by the team behind Express, with async/await support and greatly increase error-handling. However the learning curve for Koa is high compare to Express.
* Database ORM/ORD: Sequelize with support for MySQL, Postgres, SQL Server, and SQLite.
* Do not use server side templating.
* Routing use the Koa routing engine.

[Complete Backend documentation](https://github.com/FredericHeem/starhackit/blob/master/server/README.md)

## Frontend:
* UI use Material UI instead of Bootstrap and use just plain CSS (without CSS preprocessor SASS/Less/Stylus).
* State container or management using famous Redux.
* Use React Router.

## Maintainability and extensibility:
This is the important part that describe how easily we can do the following:
•	Add/modify page
•	Add/modify prop/state/store/reducer/dispatcher
•	Add/modify menu
•	Add/modify event (e.g. onClick)
•	Add grid, pagination, and search
•	Modify/replace common layout (e.g. header, footer, navigation menu)

•	Add 3rd party package
•	Add full CRUD


Development:
•	Pre installation and running framework for first time
•	Initial Learning Curve. Initial learning curve is subjective, but refers to the complexity of setting up your initial project scaffolding.
•	Ease of Development
•	Multiple environment setup and config: development/test/UAT/production
•	Modular file and folder structure (e.g. divide by Client & Server/ by modules / by functions)
•	Popularity
•	Google/Stack Overflow resources



Security:
Fined-grained Authorization based on users, groups and resources.
Json Web Token authentication.
Social Authentication with Facebook, Google, etc .. Powered by passport
•	User Authentication: local/social account/others
•	User Authorization: group/multi level permission
•	Align with OWASP best practice (https://www.owasp.org/index.php/Top_10_2013-Top_10). For example: all API endpoints should be secure and module should be kept up to date.


QA:
•	Unit test
•	E2E test
•	Code coverage
•	Lint/check style


Other special feature, for example:
•	Supports Isomorphic/Universal JavaScript. Isomorphic JavaScript is the new term ascribed to websites that can be rendering server side OR client side.  This is useful when the complexity of the User Experience increases.
•	Easily change frontend with other (e.g. AngularJs)
•	Generator/scaffolding for creating module or API
•	Concatenation, minification, obfuscation, and compression
•	DevOps
•	Monitoring



•	Localization (L10n) and Internationalization (I18n) using i18next
Redis session store
A use case for using a RabbitMq
•	Logging with timestamp and filename.

Weakness:
1.	….
2.	….


•	Fast page loading response
-	….

Recommendation or purpose:
•	Real time chatting app
•	Social media twitter or facebook style app
•	Dashboard app
•	Marketplace app
•	Only simple todo/kanban because the functionality are very limited
•	…

