# Heroku Settings

## Config Vars

You need to set two config vars in heroku dashboard

 - JWT_SECRET - the secret key for the JWT Token, eg "supersecretkeykeepquiet"
 - MONGODB_URI - the connection string for your online mongoDB cloud database from [https://www.mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas)

## Seeding the cloud database on heroku (optional)

After you deploy the build to heroku, you can run "heroku run npm run seed" from a terminal window in your project directory to seed the database.

