WanderLust 🌍🏡

Full-stack vacation rental & listing web application built with Node.js, Express, MongoDB, and EJS—featuring user authentication, image uploads with Cloudinary, interactive Mapbox maps, and reviews.

Overview

WanderLust is a full-stack travel and property listing web application built using the MEN (MongoDB, Express, Node.js) stack and EJS templating. Users can browse vacation rentals, view interactive maps for property locations, sign up or log in to create and manage their own listings, and leave star-rated reviews.

✨ Key Features

Listings CRUD: Create, view, edit, and delete property listings with strict authorization checks (only listing owners can modify or delete their properties).

Cloud Image Uploads: Upload and store listing images seamlessly using Multer and Cloudinary.

Interactive Maps & Geocoding: Automatic forward geocoding of listing addresses and interactive map markers with custom popups powered by Mapbox GL JS & @mapbox/mapbox-sdk.

Reviews & Star Ratings: Authenticated users can post and delete star-rated reviews (starability) on any property listing.

Authentication & Persistent Sessions: Secure user registration, login, and logout powered by Passport.js (passport-local & passport-local-mongoose), backed by MongoDB session storage (express-session + connect-mongo) and flash notifications (connect-flash).

Validation & Error Handling: Client-side Bootstrap form validation paired with server-side Joi schema validation and centralized Express error handling.

🛠️ Tech Stack

Backend: Node.js, Express 5, MongoDB, Mongoose

Frontend: EJS, ejs-mate, Bootstrap 5, Custom CSS

Authentication & Sessions: Passport.js, express-session, connect-mongo, connect-flash

Cloud Storage & Maps: Cloudinary, Multer, Mapbox GL JS, @mapbox/mapbox-sdk

Validation: Joi

🚀 Getting Started

Prerequisites

Make sure you have the following installed and set up before running the project locally:

Node.js (v18+ recommended)

MongoDB (Local instance or MongoDB Atlas URI)

A Cloudinary account (for image hosting)

A Mapbox account (for maps and geocoding)

Installation

Clone the repository:

git clone https://github.com/your-username/wanderlust.git
cd wanderlust


Install dependencies:

npm install


Configure environment variables:
Create a .env file in the root directory and add the following keys:

ATLASDB_URL=your_mongodb_connection_string
SECRET=your_session_secret_key

CLOUD_NAME=your_cloudinary_cloud_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_API_SECRET=your_cloudinary_api_secret

MAP_TOKEN=your_mapbox_public_access_token


Start the application:

node app.js


(Or use nodemon app.js if you have nodemon installed.)

Open in browser:
Navigate to http://localhost:8080/listings to explore the app.

