
## Minimum Viable Product

***

Luxe Events is a web application that was inspired by Airbnb luxe, built using React/Redux, Node.js, Sequelize, SQLite3, Postgres, Express.js, bcrypt, csurf, React-spring, Express validators, @react-google-maps-api, react-datepicker .

Minimal design should allow users to:
- [x] Create an account
- [x] Log in and Log out
- [x] Have a guest user
- [x] Host, edit, delete a spot
- [x] Create, edit, book a spot
- [x] Add, edit, create reviews for a spot
- [x] Add/remove bookmarks

## As a Host, I should be able to:
* Add a listing with images
* Edit a listing
* Delete a listing
* List the city and state
* Specify which nights are available

## As a Guest, I should be able to:
* Search for listings and view details of the listing


## Backend Db Schema:
* [DB schema](https://airbnb-files.s3.us-west-1.amazonaws.com/dbdiagrambookmarks.png)

## Implementation Timeline

***

### Phase 1: Create all the necessary models using Sequelize and db diagram I created on Dbdiagram.io(1 day)

In this phase I will create my db schema and create models/migrations/seeders needed for this project.
<br/><br/>

### Phase 2: Backend route setup with User Authentication and Express.js(2 days)

I will begin implementing all the necessary routes for every feature possible and user authentication routes using BCrypt.
<br/><br/>

### Phase 3: Frontend Authentication and setup(1 day)

In phase 3, I will begin setting up log in routes and sign up using react/redux and csurf, creating all the necessary reducers and thunk actions for all my CRUD actions for the Spots, bookings, reviews, bookmarks feature.
<br/><br/>

### Phase 4: Create functional components using React for all my CRUD features then styling them(3 days)

Phase 4 will focus mainly on creating the layout of each page and also adding functional buttons, then styling them with css.
<br/><br/>

### Phase 5: Search(.5 day)

In this phase, I will introduce the search spot feature which routes to a new component that will show the results of the search.  Each result will have include a google map with infoboxes to show where each spot is located along with it's price.  This phase will connect the whole site together.
<br/><br/>

### Phase 6: Deployment(.5 day)

It's time to deploy my application to Heroku and make sure everything works.
<br/><br/>

## Bonus Features(TBD)
- [ ] Messages

