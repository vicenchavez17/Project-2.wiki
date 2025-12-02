# Part 1
Datastore setup & structure: We use Google Cloud Datastore to store metadata and Google Cloud Storage buckets to store the actual image files. Datastore has two main kinds: User (keyed by email, with fields fullName, username, email, password hash) and UserImages (also keyed by email, with an `images` array where each image object has `id`, `timestamp`, `storagePath` like `images/{email}/{id}.png`, and a signed `url`). This keeps large binaries in Cloud Storage while Datastore holds small, queryable metadata.

# Part 2
How data is added, updated, removed & queried: When a user registers, we create a `User` entity; when they generate an image, the PNG is uploaded to the bucket and a `UserImages` entry (or its `images` array) is updated inside a Datastore transaction to avoid race conditions. Updates happen mainly by overwriting the `images` array (e.g., after deleting or pruning images). Deletions are handled in two ways: if saving metadata fails we immediately delete the just-uploaded file in the bucket (orphan cleanup), and when loading images we drop entries whose files no longer exist in Storage. Queries include: lookup user by email, fetch a user’s `UserImages` entity, check if each image file exists in the bucket, and generate short-lived signed URLs so the frontend can securely display images.

## Adding data
### users
<img width="496" height="131" alt="image" src="https://github.com/user-attachments/assets/ab9e3d5f-313c-42f9-9726-666731b20470" />

### Images
Uploading PNG to cloud storage
<img width="427" height="76" alt="image" src="https://github.com/user-attachments/assets/c6d2a37a-f255-4461-b229-c6f9f1e0234a" />

Then saving metadata to datastore
<img width="444" height="95" alt="image" src="https://github.com/user-attachments/assets/75a2009e-641d-4cdb-be2c-9e8a83df9fbc" />
