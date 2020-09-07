## Devlog #2

We ditched https://github.com/ClanCats/Hydrahon, I had some problem with Sqlite. Now the project uses a wrapper that wraps https://github.com/envms/fluentpdo and adds some MongoDb magic.  
We added also a sqlite db enabled by default in (/database), that you can use it to run tests. You can disable it in development or production. Tests may fail because they try to create table using Sqlite dialect.

## Devlog #1

* We are adding all the tests needed to get most of the code covered. Also any new method or Class will be built using tests.
* We are mostly working on the App/System/Module installer, and when it will be 100% finished we will move on finishing the admin.
* We updated our vue default project to use nuxt. So we will update the USER app to use some of the best practices from nuxtjs/auth.
* We added a new StringHelper class with some basic string manipulation.