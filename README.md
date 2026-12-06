# storage

Store and retrieve blobs such as uploads and generated reports by key through one Go interface. Use the local filesystem for persistence, memory for tests, or the optional S3 backend for bucket storage. Choose a different API if your app needs listing or queries across objects.

## Install

Requires Go 1.25 or later. The core module uses only the standard library.

```sh
go get github.com/rum-go-framework/storage
go get github.com/rum-go-framework/storage/s3 # optional S3 backend
```

The `github.com/rum-go-framework/storage/storagetest` package comes with the core module.

## Quick start

This example stores a report in memory and reads it back through `storage.Storage`.

```go
package main

import (
	"context"
	"fmt"
	"io"
	"log"
	"strings"

	"github.com/rum-go-framework/storage"
)

func main() {
	ctx := context.Background()
	var reports storage.Storage = storage.NewMemory()

	const key = "reports/daily.csv"
	const csv = "status,count\nshipped,42\n"
	if err := reports.Put(ctx, key, strings.NewReader(csv), storage.PutOptions{
		ContentType: "text/csv",
	}); err != nil {
		log.Fatal(err)
	}

	body, info, err := reports.Get(ctx, key)
	if err != nil {
		log.Fatal(err)
	}
	data, readErr := io.ReadAll(body)
	closeErr := body.Close()
	if readErr != nil {
		log.Fatal(readErr)
	}
	if closeErr != nil {
		log.Fatal(closeErr)
	}
	fmt.Printf("%s (%d bytes)\n%s", info.Key, info.Size, data)
}
```

## API

| Method on `storage.Storage` | Behavior |
| --- | --- |
| `Put(ctx context.Context, key string, r io.Reader, opts PutOptions) error` | Reads the source and replaces any object at the key. A source read error leaves the previous object intact. |
| `Get(ctx context.Context, key string) (io.ReadCloser, ObjectInfo, error)` | Returns the data and metadata. Close the returned reader after a successful call, even if reading fails. |
| `Stat(ctx context.Context, key string) (ObjectInfo, error)` | Returns metadata without downloading the body. |
| `Delete(ctx context.Context, key string) error` | Removes the object. Deleting a missing object succeeds, so callers can retry. |

`ObjectInfo` has `Key string`, `Size int64` in bytes, `ContentType string`, and `ModTime time.Time`. The default content type is `application/octet-stream`. Memory and S3 store `PutOptions.ContentType` when supplied. FS derives the type from the key's extension using `mime.TypeByExtension` and uses the default if the extension has no known type.

Use `errors.Is(err, storage.ErrNotFound)` for a missing object from `Get` or `Stat`. A key used only as a prefix for other keys is missing. Use `errors.Is(err, storage.ErrInvalidKey)` for validation failures. Handle other errors separately, including context and backend errors.

`storage.ValidateKey(key string) error` checks the rules shared by all backends. Keys must be valid UTF-8 of at most 1024 bytes with nonempty, forward-slash-separated segments of at most 255 bytes each. Leading and trailing slashes, `.` and `..` segments, backslashes, and NUL bytes are rejected. FS and S3 apply additional checks described below.

Backends are safe for concurrent calls. Use a request context when available. `Put` checks cancellation before each source read, so a source that can block needs its own way to unblock. Cancellation can arrive after the final check and still allow a local write to finish. The caller owns and closes the source if it is also a closer. Keep the S3 request context alive until you finish reading and close a body returned by `Get`.

## Filesystem and memory

- `storage.NewFS(dir string) (*storage.FS, error)` creates the directory if needed. Keep the concrete handle and call `Close() error` after the store is no longer in use. `Put` writes to a temporary file next to the target, syncs it, and renames it into place so readers see a complete file. New files and directories use modes `0600` and `0700` respectively, subject to the process umask.
- `storage.NewMemory() *storage.Memory` returns an empty store for tests. It buffers each complete object in RAM, has no `Close` method, and loses its contents with the process. Construct it with `NewMemory` because its zero value is unusable.

FS validates the key before accessing it and rejects a final segment beginning with `.storage-tmp-` with `ErrInvalidKey`. File operations use `os.Root`, which blocks path resolution through symlinks outside the opened directory. If the final entry is itself a symlink, `Put` can replace the link and `Delete` can remove it. Both operations leave the link target untouched.

## S3 and MinIO

Build an AWS SDK for Go v2 client with the region and credentials for an existing bucket. For MinIO, configure the client's `BaseEndpoint` and set `UsePathStyle` to `true`. The client endpoint also appears in signed URLs, so it must be reachable by their recipients.

```go
package main

import (
	"context"
	"fmt"
	"log"
	"strings"
	"time"

	"github.com/aws/aws-sdk-go-v2/config"
	awss3 "github.com/aws/aws-sdk-go-v2/service/s3"
	"github.com/rum-go-framework/storage"
	"github.com/rum-go-framework/storage/s3"
)

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
	defer cancel()

	cfg, err := config.LoadDefaultConfig(ctx)
	if err != nil {
		log.Fatal(err)
	}
	reports := s3.New(awss3.NewFromConfig(cfg), "my-reports-bucket", s3.WithPrefix("exports"))

	const key = "daily.csv"
	if err := reports.Put(ctx, key, strings.NewReader("status,count\nshipped,42\n"),
		storage.PutOptions{ContentType: "text/csv"}); err != nil {
		log.Fatal(err)
	}
	link, err := reports.PresignGet(ctx, key, 15*time.Minute)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(link)
}
```

- `s3.New(client *awss3.Client, bucket string, opts ...s3.Option) *s3.Storage` uses the supplied client and has no `Close` method. `Put` accepts readers of unknown length and uses the SDK's transfer manager, which buffers parts for large uploads.
- `s3.WithPrefix(prefix string) s3.Option` trims leading and trailing slashes. The default is no prefix. A nonempty prefix and its separator count toward the 1024-byte limit. Overflow wraps `storage.ErrInvalidKey`. `ObjectInfo.Key` still reports the caller's key.
- `PresignGet(ctx context.Context, key string, ttl time.Duration) (string, error)` and `PresignPut(ctx context.Context, key string, ttl time.Duration, opts storage.PutOptions) (string, error)` return URLs for plain HTTP `GET` and `PUT`, respectively. Both require a positive TTL. Signing a download URL does not check whether the object exists. For a presigned upload, send the same `Content-Type` used for signing, or `application/octet-stream` if `PutOptions.ContentType` was empty.
- `Get` and `Stat` wrap `storage.ErrNotFound` for the SDK's `NoSuchKey` and `NotFound` errors. Other service errors, such as access denied, remain backend errors.

## Anti-patterns

- **Cleaning untrusted input into a key.** Pass the original key for validation or generate a key from a trusted identifier. Cleaning `reports/../private.csv` first hides the invalid segment and changes the object being addressed.
- **Using an FS key as both an object and a directory.** Choose sibling keys such as `reports/index.json` and `reports/daily.csv`. The keys `reports` and `reports/daily.csv` cannot coexist in FS, and deleting the last child leaves the directory in place.
- **Passing the S3 prefix as part of the key.** With `s3.WithPrefix("exports")`, pass `daily.csv`. Passing `exports/daily.csv` writes to `exports/exports/daily.csv`.

## Testing

Use `storage.NewMemory()` for tests that only need an isolated blob store. To check a backend's behavior against the shared contract, call `storagetest.Run(t *testing.T, newStorage func(testing.TB) storage.Storage)`. The factory runs once per subtest and must return an empty, isolated store. Register any cleanup on the `testing.TB` passed to the factory.

```go
package storage_test

import (
	"testing"

	"github.com/rum-go-framework/storage"
	"github.com/rum-go-framework/storage/storagetest"
)

func TestFilesystemStorage(t *testing.T) {
	storagetest.Run(t, func(t testing.TB) storage.Storage {
		store, err := storage.NewFS(t.TempDir())
		if err != nil {
			t.Fatal(err)
		}
		t.Cleanup(func() {
			if err := store.Close(); err != nil {
				t.Error(err)
			}
		})
		return store
	})
}
```

The separate S3 module's integration tests run only when `STORAGE_S3_TEST_ENDPOINT` is set. Run them from [the S3 module directory](./s3) against a test S3-compatible service. The tests create or reuse the `storage-conformance` bucket. `STORAGE_S3_TEST_ACCESS_KEY` and `STORAGE_S3_TEST_SECRET_KEY` each default to `minioadmin`.

```sh
STORAGE_S3_TEST_ENDPOINT=http://localhost:9000 go test ./... -run '^(TestConformance|TestPresignRoundTrip|TestContentTypeIsPersisted)$'
```

For local development, use a Go workspace containing the core and S3 modules. If Go cannot resolve the S3 module's requirement on `storage v0.1.0`, add a version-specific workspace replacement pointing to your local core module.

## License

See [LICENSE](./LICENSE).
