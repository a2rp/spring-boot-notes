# 22. File Uploads and Static Resources

## Accept uploads carefully

A multipart request can send a file plus other fields. Spring exposes an uploaded part as MultipartFile. Validate size, allowed content type, and file name. Never trust the name or MIME type supplied by the browser; inspect content as appropriate and store under a generated server-side name.

~~~java
@PostMapping("/api/files")
ResponseEntity<?> upload(@RequestParam("file") MultipartFile file) {
    if (file.isEmpty()) {
        throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "File is empty");
    }
    // Validate limits and safely store through a dedicated service.
    return ResponseEntity.accepted().build();
}
~~~

Do not store arbitrary uploads inside a public executable directory. For production, use object storage or a controlled file store, and save only safe metadata in the database. Avoid path traversal by never joining an untrusted filename directly to a filesystem path.

Static resources are files intentionally served as web assets, such as CSS or a favicon. Keep public assets separate from private uploaded documents.

## Exercises and answers

1. Why generate a storage name? Answer: to avoid path traversal, collisions, and unsafe names.
2. Is the browser-supplied Content-Type proof of file type? Answer: no.
3. Where should private uploads live? Answer: protected storage with authorization checks, not a public static folder.

## Challenge: validate an image upload

Accept a small image only. Answer: enforce a configured byte limit, inspect the file signature with a trusted library, allow only required formats, assign a random server-side key, and test empty, oversized, and fake-image inputs. Return no local filesystem path to the client.
