# TODO
* Screen shot showing history of commits
* 5 screenshots taken over time showing the changes in your Issue board as work was done on the project.
* List each major code file and describe its function.

# Major Code Files

## server.js

The main server file that handles all incoming client requests and orchestrates the core functionality of Outfit AI. Beyond standard server operations, `server.js` integrates both Vision API and Gemini API capabilities. It processes uploaded images to extract objects and labels, then leverages this metadata to generate similar product recommendations. The processed results, including shopping links, are returned to the client for display.

**Key responsibilities:**
* Client request routing and handling
* Vision API integration for image analysis
* Object and label extraction from selfies
* Gemini API integration for product generation
* Metadata processing and recommendation logic
* Response formatting and delivery to users