# 22. File Uploads and Static Resources

## Learning goals

File upload features introduce untrusted data, storage limits, and access-control questions. This chapter shows how a multipart request reaches Spring, how to validate an upload, and why a user's filename must never become a trusted filesystem path.

## Multipart requests

An HTML form or API client can send a file using `multipart/form-data`. Spring MVC binds a part to `MultipartFile`:

~~~java
@RestController
@RequestMapping("/api/files")
class FileController {
    private final FileStorageService storage;

    FileController(FileStorageService storage) { this.storage = storage; }

    @PostMapping(consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    ResponseEntity<FileView> upload(@RequestParam("file") MultipartFile file) {
        FileView saved = storage.store(file);
        return ResponseEntity.status(HttpStatus.CREATED).body(saved);
    }
}
~~~

The controller delegates to a storage service. Do not put filesystem logic in the controller. Set maximum file and request sizes in configuration so the server rejects oversized uploads before accepting unlimited data. The property names can vary by Boot version, so use the version's reference documentation.

## Validate files as untrusted input

Check that the file is not empty, is below a size limit, and has an allowed format. The browser-supplied filename and Content-Type are claims, not proof. Inspect the file signature with a trusted library when the format matters. For images, decode and re-encode if appropriate; for archives, defend against decompression bombs and path traversal within archive entries. Scan files when the threat model requires it.

Never build a path by concatenating an untrusted filename. A name such as `../../application.yml` could escape the intended folder. Generate a random server-side key, store the original display name separately after safe normalization, and ensure the resolved path remains under the configured storage root.

## Store private files safely

Do not put private uploads in a public static directory. Store them in a protected filesystem location or object-storage bucket and keep metadata (owner, generated key, content type, size, created time) in a database. When downloading, authenticate the caller and verify permission for that specific object. Avoid returning local filesystem paths to clients.

Public static resources are different: CSS, icons, or public documentation files are intentionally served to everyone from a static-resource location. Separate public assets from user-provided documents and make the intended visibility clear.

## Example upload request

~~~sh
curl -i -X POST http://localhost:8080/api/files \
  -F "file=@cover.jpg"
~~~

The response should expose a safe file identifier, not a server path. A production design may return 202 Accepted if scanning or processing continues asynchronously.

## Exercises

1. Is the browser's filename safe to use directly as a storage path?
2. Does the uploaded Content-Type prove that the file is really an image?
3. Where should a private tax document be stored?
4. Why impose an upload-size limit?
5. What should a download endpoint verify before returning a private file?

### Answers

1. No. Generate a server-side key and prevent path traversal.
2. No. It is supplied by the client and can be falsified; inspect content when needed.
3. Protected storage that is not publicly served, with access checks for every download.
4. To prevent excessive memory, disk, bandwidth, or processing use and reduce denial-of-service risk.
5. Authenticate the caller and confirm they are authorized to access that exact file.

## Challenge: accept a small profile image

Allow a user to upload a profile image up to a chosen limit. Describe validation, storage, response, and tests.

### Challenge answer

Reject empty or oversized input, inspect the actual file format with a trusted parser, allow only the required image types, generate a random storage key, and save the file outside the public static root. Store owner and metadata, and return a file ID or safe URL that requires authorization. Test a valid image, empty input, a file above the limit, a renamed text file pretending to be an image, and another user attempting to download it.

## Key takeaways

- Treat uploaded files and their metadata as untrusted.
- Set size limits and validate actual content, not only client claims.
- Generate server-side names and prevent path traversal.
- Keep private uploads outside public static resources and check ownership on download.
- Return safe identifiers rather than filesystem paths.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring Boot getting started](https://spring.io/projects/spring-boot)
