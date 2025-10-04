PROPOSAL PHASE: your group will need to submit a proposal to Canvas->DiscussionBoard->Project2 Proposals. That shows a interface mockup (check out figma.com) that discusses how the results generated using BOTH Google Cloud Vision + Gemni and stored/retrieved from the "Database" for a user are used in the interface of your application (the purpose of the application)? What is the output?

# TODO

ORDER OF CONTENT:
* App purpose/description (WIP)
* MockUP Interfaces
* System Diagram (Vicente WIP)
* Flow of Control Details (steps in processing w/ technical details - what you are doing/using)

# Purpose

Allow online shoppers to preview how clothing will look on their photos before purchasing. A single-page web app that provides a realistic “virtual fitting room” experience.

#  Description

This web app lets authenticated users upload or import photos of themselves (for example from Google Photos), upload images or links to clothing items, and then visualize the clothing applied to their own image using an image-generation pipeline. Uploaded photos are analyzed (Google Vision) to extract pose, body landmarks, and item labels; those attributes plus the clothing description are fed to the image generation model (Gemini / “Nana Banana”) to produce a realistic, try-on rendering. Users only see and manage their own images and generated outputs through a personal “virtual closet.”

## Tools/Tech stack
* Frontend: React
* Backend: Node.js / Express (or Cloud Functions) for orchestration
* ML & Vision: Google Vision API + Gemini image model
* Auth & Storage: Firebase Auth, Firestore, Google Cloud Storage
* Hosting: Google Cloud Run / App Engine