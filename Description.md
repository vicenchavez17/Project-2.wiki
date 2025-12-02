# Major Code Files

## server.js

The main server file that handles all incoming client requests and orchestrates the core functionality of Outfit AI. Beyond standard server operations, `server.js` integrates both Vision API and Gemini API capabilities. It processes uploaded images to extract objects and labels, then leverages this metadata to generate similar product recommendations. The processed results, including shopping links, are returned to the client for display.

* Client request routing and handling
* Vision API integration for image analysis
* Object and label extraction from selfies
* Gemini API integration for image generation
* Metadata processing and recommendation logic
* Response formatting and delivery to users

## socialMediaApi/config/twitterConfig.js
* provides environment variables for the social network API files

## socialMediaApi/controllers/twitterAuthController.js
* lets the user authenticate with twitter
* also authenticates the client to allow twitter's API to be used

## socialMediaApi/controllers/twitterMediaController.js
* handles the logic for retrieving images from latest tweets

## socialMediaApi/routes/
* this folder provides the 3 needed routes for a user to get photos: /callback, /auth/, and /media

## frontend/App.js
* Main part of the frontend. provides routes to all the other pages

## frontend/index.js
* Provides context wrapping for the App

## frontend/context/AuthContext.js
* Saves the username and token. also handles login and global logout function

## frontend/context/ThemeContext.js
* Saves the users preference for light or dark mode

## frontend/components/NavItem.js
* Provides html for the main button on the navbar. also lets the user logout and visit their profile when logged in

## frontend/components/Navbar.js
* Creates the navbar seen at the top of every page

## frontend/pages/SignInPage.js
* This page calls the backend APIs to register a new user or sign in as an existing user

## frontend/pages/SelectImagePage.js
* This page is only available to signed in users. user will be allowed to upload a file locally, then send it to vision + gemini backend. or they may authenticate their twitter account and select an image from a recent tweet. it then moves the user to the result page. if a user isnt singed in, the API wont work

## frontend/pages/ResultPage.js
* This page receives the original image and prompt from the select image page. it will display the AI generated image sent by the backend API. this page will also let the user save the new generation to their account in a Firestore database

## frontend/pages/ProfilePage.js
* When a user clicks on  their icon in the navbar, they can see all their past saved generations here

# Commits
## Total Commits
![alt](https://github.com/vicenchavez17/Project-2/blob/main/wiki/commit-0.png?raw=true)

## History of commits
![alt](https://github.com/vicenchavez17/Project-2/blob/main/wiki/commit-2.png?raw=true)
![alt](https://github.com/vicenchavez17/Project-2/blob/main/wiki/commit-3.png?raw=true)
![alt](https://github.com/vicenchavez17/Project-2/blob/main/wiki/commit-4.png?raw=true)
![alt](https://github.com/vicenchavez17/Project-2/blob/main/wiki/commit-1.png?raw=true)
![alt](https://github.com/vicenchavez17/Project-2/blob/main/wiki/commit-5.png?raw=true)

## Board
We did not use issue board. We would and coordinate via Discord
![alt](https://github.com/vicenchavez17/Project-2/blob/main/wiki/board.webp?raw=true)