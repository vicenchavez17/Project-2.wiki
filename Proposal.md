# ORDER OF CONTENT:
* App purpose/description
* MockUP Interfaces
* System Diagram 
* Flow of Control Details

# Purpose

AI Outfit helps people find fresh clothing ideas using photos they already have. Connect a photo and get curated item suggestions you can save or use for shopping.

#  Description

After signing in the user can connect Google Photos or Pinterest or upload images directly. We run the chosen photo through Google Vision to identify garments, colors, patterns and other style details. Those labels become short prompts for Gemini Nano Banana which generates high quality images of the suggested clothing items themselves. The results are shown side by side with the original photo so the user can compare looks at a glance.

## Tools/Tech stack
* Frontend: React
* Backend: Node.js / Express (or Cloud Functions) for orchestration
* ML & Vision: Google Vision API + Gemini image model
* Auth & Storage: Firebase Auth, Firestore, Google Cloud Storage
* Hosting: Google Cloud Run / App Engine


# MockUP Interfaces
## Login Screens
<img width="953" height="674" alt="image" src="https://github.com/user-attachments/assets/8db8fdf0-dab0-420e-8928-ddd62a00a694" />
<img width="947" height="673" alt="image" src="https://github.com/user-attachments/assets/dd56aa81-5c17-42da-8eb8-2adb381a98fe" />

## Choosing image from Pinterest/Google Photos
<img width="946" height="666" alt="image" src="https://github.com/user-attachments/assets/1ea2b51c-8de0-4e77-8139-0df8289aaddb" />

## Clothing Recommendation Screen
<img width="896" height="876" alt="image" src="https://github.com/user-attachments/assets/d84d1532-2e0e-4b44-869d-0837ca2b0739" />

## Dark Mode
<img width="944" height="662" alt="image" src="https://github.com/user-attachments/assets/f20ef91c-2b17-4929-b316-9109ef380e5e" />



# System Diagram
<img width="1417" height="296" alt="image" src="https://github.com/user-attachments/assets/0076e271-c67a-4e84-859c-3cd96f7afdf6" />

# Flow Control of Details
## Step by Step diagram
<img width="1495" height="907" alt="image" src="https://github.com/user-attachments/assets/6f6b6b20-80ee-409e-bb52-c14e014e8e21" />

## Step 1) User attempts to login using Firebase Auth JS SDK using OAuth2 flows. 
<img width="472" height="412" alt="image" src="https://github.com/user-attachments/assets/95eb8df6-be8c-45eb-8159-0499fcfe819a" />
   
### Example login log
<img width="338" height="211" alt="image" src="https://github.com/user-attachments/assets/708a452e-0d66-496e-8744-47a766d8dff5" />

After a successful sign in the client will hold an ID Token which will send to the cloud run for every request. Login logs will be tracked in Firestore.

## Step2) User accessing Pinterest social network with Pinterest OAuth.

Request: The backend will use Pinterest endpoint `GET /v5/boards/{board_id}/pins` to get users images. 

Response: 
<img width="870" height="134" alt="image" src="https://github.com/user-attachments/assets/c7884669-5571-4f97-a713-58465a798255" />

You can then use the url to access the image. 



