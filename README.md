# YelpCamp

A full-stack web app for finding, adding and reviewing campgrounds.

Built while following Colt Steele's **Web Developer Bootcamp** on Udemy. It's a learning project, and the design and features follow the course.

## Features
- Sign up, log in and log out (Passport.js, session-based authentication). After logging in, users go back to the page they were on.
- Create, edit and delete campgrounds. Only the author can change or delete their own.
- Upload several images per campground to Cloudinary, and delete them when editing
- Locations are geocoded with Mapbox and shown on a map on each campground page
- Cluster map of all campgrounds on the main page
- Reviews with star ratings. Only the author can delete their own review.
- Input validation on the server (Joi) and in the browser (Bootstrap)
- Flash messages, central error handling and a 404 page

## Tech
Node.js, Express, MongoDB with Mongoose, EJS with ejs-mate layouts, Passport.js, Joi, Multer, Cloudinary, Mapbox, Bootstrap

## Project structure
`routes/` and `controllers/` for each resource (campgrounds, reviews, users), `models/` for Mongoose schemas, `middleware.js` for auth and validation checks, and `seeds/` for sample data.

## Run it locally
1. Install Node.js and MongoDB, and start MongoDB on port 27017.
2. Clone this repo and run `npm install`.
3. Create a `.env` file in the project folder with these four lines, filled in with your own Cloudinary and Mapbox details:

        CLOUDINARY_CLOUD_NAME=your_cloud_name
        CLOUDINARY_KEY=your_key
        CLOUDINARY_SECRET=your_secret
        MAPBOX_TOKEN=your_mapbox_token

4. Optional: run `node seeds/index.js` to load sample campgrounds.
5. Run `node app.js` and open http://localhost:3000.

## What I learned
- Structuring an Express app with RESTful routes, controllers and middleware
- Modelling related data in MongoDB (users, campgrounds and reviews)
- Authentication and authorisation, so users can only change their own content
- Validating input and handling errors in one place
- Working with third-party APIs for image storage, geocoding and maps

## Known limitations
This is a course project and isn't production-ready. For example, the session secret is hard-coded and there are no automated tests.
