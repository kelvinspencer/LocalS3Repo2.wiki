Welcome to the LocalS3Repo2 wiki!

This version now works with 1.27.1 along with the Private AWS. Previously it worked with the Public view setting but would not generate thumbnails or get the proper image it would just be a black image when set to Private.

[Solved] Remaining issue: Will not delete properly "DBUnexpectedError"

Quick fix added:
Deletes image reference from the image table. Does not delete actual file from s3. 

Pending Tasks
Could add the delete function for the s3 client api to the new customStatus Class added to the bottom of the LocalS3File.php and this would delete it from S3 as well. Still finding out the proper way to delete a file from the system.