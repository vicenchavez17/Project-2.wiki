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

### X/Twitter account used in above screenshots
[Group Twitter Account](https://x.com/ochoa863751)

* Screenshots of the data stored in "Google Database"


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