# General API Endpoints

##  `/api/upload` - `POST` - Upload a file
### Headers
* `Auth` - The API key to Authenticate
### Body (multipart/form-data)
* `file` - The file to be uploaded
### Response (JSON)
* `Status` - The response HTTP status (INT)
* `Message` - Further information about `Status` (STR)
* `FileLink` - If the upload was successful, this contains the link to the uploaded file

## `/uploads/<filename>` - `GET` - Get an uploaded file
### Headers
* N/A
### Body
* N/A
### Response (MIME type of uploaded file)
* Binary Data