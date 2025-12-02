# Part 1
Datastore setup & structure: We use Google Cloud Datastore to store metadata and Google Cloud Storage buckets to store the actual image files. Datastore has two main kinds: User (keyed by email, with fields fullName, username, email, password hash) and UserImages (also keyed by email, with an `images` array where each image object has id, timestamp, storagePath like images/{email}/{id}.png, and a signed url). This keeps large binaries in Cloud Storage while Datastore holds small, queryable metadata.

