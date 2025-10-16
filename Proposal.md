# ORDER OF CONTENT:
* App purpose/description
* MockUP Interfaces
* System Diagram 
* Flow of Control Details

# Purpose

OutFit AI helps people find fresh clothing ideas using photos they already have. Connect a photo and get curated item suggestions you can save or use for shopping.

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

##Upload image from local or Pinterest
![upload](https://github.com/vicenchavez17/Project-2/blob/main/mockups/Upload%20page.png?raw=true)

## Choosing image from Pinterest/Google Photos
<img width="946" height="666" alt="image" src="https://github.com/user-attachments/assets/1ea2b51c-8de0-4e77-8139-0df8289aaddb" />

## Clothing Recommendation Screen
![recommendation](https://github.com/vicenchavez17/Project-2/blob/main/mockups/Recommender%20Page(2).png?raw=true)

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

## Step 3) Use google vision to label image.

We will use google image to label images which will then be used to create a prompt for Nano Banana (Gemini API).

Request: Here is an example call using Node.js
<img width="360" height="318" alt="image" src="https://github.com/user-attachments/assets/1bbdeb18-79cf-452a-baa7-1e6a624e22f3" />

The features we will be targeting are the following:
* LABEL_DETECTION => broad item labels (e.g., “t-shirt”, “jacket”, “shoe”).
* OBJECT_LOCALIZATION / OBJECT_DETECTION => bounding boxes for detected objects.
* IMAGE_PROPERTIES => dominant colors (RGB + score), great for color-aware prompts.
* SAFE_SEARCH_DETECTION => detect adult/violence/etc. to protect policy/safety.
* CROP_HINTS (optional) => recommended crops / best framing for prompt generation.
* TEXT_DETECTION (optional) => detect brand logos or text on clothing.

Response: Here is an example of what would be returned 
<img width="672" height="761" alt="image" src="https://github.com/user-attachments/assets/07e72dbd-5a8a-497c-9224-a21a68edd458" />

Note: It is important we deny any responses which are labeled "likely" for safeSearch.

Store and log the response:
## saved on firestore 
<img width="676" height="303" alt="image" src="https://github.com/user-attachments/assets/97ca02d8-74bd-4d9c-94e5-a4c67e477a7c" />

## logged request/response
<img width="385" height="257" alt="image" src="https://github.com/user-attachments/assets/e622bb04-3c94-4434-bba5-0e874796285b" />

## Step 4) Creating prompt for Nano Banana (Gemini API of choice)
With the labels from vision, we want to then create a prompt like: 
`Template ID: shirt
Prompt:
"Flat-lay photograph of a {color} {pattern} {garment} on a neutral background. Fabric texture: {texture}. View: top-down, centered crop of the garment. Lighting: soft natural light, high detail, fabric folds visible. Camera: 50mm equivalent, shallow depth of field. Style: photorealistic, high fidelity, sharp detail. Avoid: logos, brand text, faces, hands, background clutter. Output: PNG, transparent background if possible. Aspect: square {size}."
Negative prompt:
"no logos; no visible brand text; no people; no watermark; not cartoon"`

### The actual request will look like the following: 
<img width="1240" height="152" alt="image" src="https://github.com/user-attachments/assets/d622879d-386a-44a8-8099-5bf5e78d3738" />

Response: 
<img width="450" height="179" alt="image" src="https://github.com/user-attachments/assets/83595836-3012-4e2a-95ce-d2b40ceff7ab" />


