## Results from two users in our team
### Example 1
![alt](https://github.com/vicenchavez17/Project-2/blob/main/wiki/person-4.png?raw=true)

### Example 2
![alt](https://github.com/vicenchavez17/Project-2/blob/main/wiki/person-3.png?raw=true)

## Results after adding an image from a X/Twitter account
### Using Auth0 to login to twitter
![alt](https://github.com/vicenchavez17/Project-2/blob/main/wiki/social-media-1.png?raw=true)  

### Images read from twitter feed into gallery.
![alt](https://github.com/vicenchavez17/Project-2/blob/main/wiki/twitter-2.png?raw=true)

### Result after adding image from gallery to find recommended shopping links
![alt](https://github.com/vicenchavez17/Project-2/blob/main/wiki/polo-shirt.png?raw=true) 

### X/Twitter account used in above screenshots
[Group Twitter Account](https://x.com/ochoa863751)

## Google Database
### Used in retaining emails and passwords
![alt](https://github.com/vicenchavez17/Project-2/blob/main/wiki/datastore.png?raw=true)


* Screenshots showing how the application uses the Google Gemini API and what calls are made and example of returned results
## Google Vision API
### Visual of extracted data with Vision API
![alt](https://github.com/vicenchavez17/Project-2/blob/main/wiki/vision-proof-1.png?raw=true)

### 1. Object Localization
**Function**: `getObjects()` - lines 215-227

**API Call**: `client.objectLocalization()`

**Returns**:
```javascript
{ name: "Top", score: 0.92, boundingPoly: { normalizedVertices: [...] } }
```

**Extracts**: Object names + bounding boxes for cropping

---

### 2. Crop Objects
**Function**: `cropObject()` - lines 105-115

Uses Sharp library to extract apparel regions:
```javascript
sharp(imageBuffer).extract({ left, top, width, height }).toBuffer()
```

---

### 3. Label Detection (per item)
**Function**: `getDetailedLabel()` - lines 124-164

**API Call**: `client.labelDetection(croppedBuffer)`

**Returns**:
```javascript
labelAnnotations: [
  { description: "Baseball cap", score: 0.94 },
  { description: "Cap", score: 0.91 }
]
```

**Selects**: Most specific apparel term (e.g., "Top" → "Baseball cap")

---

### 4. Image Properties (per item)
**Function**: `getColorData()` - lines 173-208

**API Call**: `client.imageProperties(croppedBuffer)`

**Returns**:
```javascript
dominantColors: {
  colors: [{ color: { red: 25, green: 40, blue: 80 }, score: 0.42 }]
}
```

**Converts**: RGB `(25, 40, 80)` → "Navy Blue" (via NTC library)

## Google Vertex Gemini API

### Visual of Vertex Gemini image generation
![alt](https://github.com/vicenchavez17/Project-2/blob/main/wiki/gemini-red.png?raw=true)

### Image Generation
**Function**: `generateImage()` - lines 460-547

**API Call**: `aiClient.predict()` with model `imagegeneration@006`

**Prompt Example**:
```
"A fashion model wearing a Navy Blue Baseball cap, full body shot, 
professional photography, white background, 4k"
```

**Returns**: Base64-encoded PNG image

**Post-processing**: `recolorImage()` adjusts colors to match exact RGB values

---