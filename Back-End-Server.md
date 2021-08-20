# Seeding the database on your local machine

npm run seed

This will create 3 users:
   - Peter Parker (email: spiderman@testmail.com, password: 12345) - 3 shows in the watch list
   - Adrian Toomes (email: vulture@testmail.com, password: 12345) - 2 shows in the watch list
   - Maxwell Dillon (email: electro@testmail.com, password: 12345) - no shows in the watch list

# Backend Server

## MongoDB data

### User Model

A user has the following fields:
 - firstName
 - lastName
 - email
 - password
 - watchList : an array of Titles
 - watchListCount: the number of titles in the watchList array

### Title Schema

A title has the following fields:
 - imdbId - this is the id from IMDB database, eg "tt0944947"
 - title - this is the title of the title, eg "Game of Thrones"
 - titleType - this is the type of the title, eg "movie"
 - year - the year of the title, eg "2020"
 - plot - the plot of the title, eg "Nine noble families fight for control over the lands of Westeros, while an ancient enemy returns after being dormant for millennia."
 - imageUrl - the url for an image of the title
 - thumbRating - the rating that the user has given this title, will either be null (no rating), or "thumbsUp" or "thumbsDown"

## GraphQL interface

You can test the graphQL interface on your local machine by going to [https://studio.apollographql.com/sandbox/explorer](https://studio.apollographql.com/sandbox/explorer) and setting **http://localhost:3000//graphql** as the sandbox address


Queries:
  - **user** : this returns the currently logged in user (and will also include all their watch list titles)

Mutations:

 - **addUser** - adds a user to the database.  returns the user as a signed in user, including the auth token

 - **updateUser** - used to update any part of the current logged in user's information (except for the watchList, there are specific mutations for modifying the watchList)

 - **login** - logs in a user, and returns the user info, including the auth token

 - **addTitleToWatchList** - adds a title to the current logged in user's watch list

 - **removeTitleFromWatchList** - removes a title from the current logged in user's watch list

 - **updateWatchListTitleThumbsUp** - sets a "thumbsUp" rating to a title in the current logged in user's watch list 

 - **updateWatchListTitleThumbsDown** - sets a "thumbsDown" rating to a title in the current logged in user's watch list

 - **updateWatchListClearThumbRating** - removes the rating from a title in the current logged in user's watch list

