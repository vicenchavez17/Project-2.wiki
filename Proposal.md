PROPOSAL PHASE: your group will need to submit a proposal to Canvas->DiscussionBoard->Project2 Proposals. That shows a interface mockup (check out figma.com) that discusses how the results generated using BOTH Google Cloud Vision + Gemni and stored/retrieved from the "Database" for a user are used in the interface of your application (the purpose of the application)? What is the output?

# TODO

ORDER OF CONTENT:
* App purpose/description (WIP)
* MockUP Interfaces
* System Diagram (Vicente WIP)
* Flow of Control Details (steps in processing w/ technical details - what you are doing/using)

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