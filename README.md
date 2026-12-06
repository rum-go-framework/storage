# storage

Store and retrieve blobs such as uploads and generated reports by key through
one Go interface. Use the local filesystem for persistence, memory for tests,
or the optional S3 backend for bucket storage.

Choose a different API if your app needs listing or queries across objects.

## Install

Requires Go 1.25 or later. The core module uses only the standard library.

Install the core module and, if needed, the optional S3 backend.

```sh
go get github.com/rum-go-framework/storage
go get github.com/rum-go-framework/storage/s3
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
	if err := reports.Put(
		ctx, key, strings.NewReader(csv),
		storage.PutOptions{ContentType: "text/csv"},
	); err != nil {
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

## Keys

### `storage.ValidateKey`

This function checks the key rules shared by all backends.

```go
func ValidateKey(key string) error
```

- Keys must be valid UTF-8 and at most 1024 bytes long.
- Separate nonempty segments with `/`. Each segment is at most 255 bytes.
- Leading and trailing slashes, `.` and `..` segments, backslashes, and NUL bytes
  are rejected.

FS and S3 apply the additional checks described below.

## API

The following methods are part of `storage.Storage`.

### `Put`

`Put` reads the source and replaces any object at the key.

```go
Put(ctx context.Context, key string, r io.Reader, opts PutOptions) error
```

A source read error leaves the previous object intact.

### `Get`

`Get` returns the data and metadata.

```go
Get(ctx context.Context, key string) (io.ReadCloser, ObjectInfo, error)
```

Close the returned reader after a successful call, even if reading fails.

### `Stat`

`Stat` returns metadata without downloading the body.

```go
Stat(ctx context.Context, key string) (ObjectInfo, error)
```

### `Delete`

`Delete` removes the object.

```go
Delete(ctx context.Context, key string) error
```

Deleting a missing object succeeds, so callers can retry.

### `ObjectInfo`

`ObjectInfo` holds the object's metadata, with `Size` measured in bytes.

```go
type ObjectInfo struct {
	Key         string
	Size        int64
	ContentType string
	ModTime     time.Time
}
```

The default content type is `application/octet-stream`. Memory and S3 store
`PutOptions.ContentType` when supplied.

FS derives the type from the key's extension using `mime.TypeByExtension` and
uses the default if the extension has no known type.

## Filesystem and memory

### `storage.NewFS`

`NewFS` creates the directory if needed.

```go
func NewFS(dir string) (*FS, error)
```

`Put` writes to a temporary file next to the target, syncs it, and renames it
into place so readers see a complete file. New files and directories use modes
`0600` and `0700` respectively, subject to the process umask.

FS validates the key before accessing it and rejects a final segment beginning
with `.storage-tmp-` with `ErrInvalidKey`.

File operations use `os.Root`, which blocks path resolution through symlinks
outside the opened directory. If the final entry is itself a symlink, `Put` can
replace it and `Delete` can remove it. Both leave the link target untouched.

### `storage.NewMemory`

`NewMemory` returns an empty store for tests.

```go
func NewMemory() *Memory
```

The store buffers each complete object in RAM, has no `Close` method, and loses
its contents with the process. Use `NewMemory` because the zero value is
unusable.

## S3 and MinIO

Build an AWS SDK for Go v2 client with the region and credentials for an
existing bucket. For MinIO, configure the client's `BaseEndpoint` and set
`UsePathStyle` to `true`.

The client endpoint also appears in signed URLs, so it must be reachable by
their recipients.

This example uploads a report and signs a download URL.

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
	reports := s3.New(
		awss3.NewFromConfig(cfg), "my-reports-bucket",
		s3.WithPrefix("exports"),
	)

	const key = "daily.csv"
	if err := reports.Put(
		ctx, key, strings.NewReader("status,count\nshipped,42\n"),
		storage.PutOptions{ContentType: "text/csv"},
	); err != nil {
		log.Fatal(err)
	}
	link, err := reports.PresignGet(ctx, key, 15*time.Minute)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(link)
}
```

### `s3.New`

`New` uses the supplied client. The store has no `Close` method.

```go
func New(client *awss3.Client, bucket string, opts ...Option) *Storage
```

`Put` accepts readers of unknown length and uses the SDK's transfer manager,
which buffers parts for large uploads.

### `s3.WithPrefix`

`WithPrefix` trims leading and trailing slashes. The default is no prefix.

```go
func WithPrefix(prefix string) Option
```

A nonempty prefix and its separator count toward the 1024-byte limit. Overflow
wraps `storage.ErrInvalidKey`. `ObjectInfo.Key` still reports the caller's key.

### `PresignGet`

`PresignGet` returns a URL for a plain HTTP `GET` and requires a positive TTL.

```go
func (s *Storage) PresignGet(
	ctx context.Context, key string, ttl time.Duration,
) (string, error)
```

Signing a download URL does not check whether the object exists.

### `PresignPut`

`PresignPut` returns a URL for a plain HTTP `PUT` and requires a positive TTL.

```go
func (s *Storage) PresignPut(
	ctx context.Context, key string, ttl time.Duration,
	opts storage.PutOptions,
) (string, error)
```

Send the same `Content-Type` used for signing, or `application/octet-stream`
if `PutOptions.ContentType` was empty.

## Errors

Use `errors.Is(err, storage.ErrNotFound)` for a missing object from `Get` or
`Stat`. A key used only as a prefix for other keys is missing.

Use `errors.Is(err, storage.ErrInvalidKey)` for validation failures. Handle
other errors separately, including context and backend errors.

In S3, `Get` and `Stat` wrap `storage.ErrNotFound` for the SDK's `NoSuchKey` and
`NotFound` errors. Other service errors, such as access denied, remain backend
errors.

## Concurrency and lifecycle

Backends are safe for concurrent calls.

### Request contexts

Use a request context when available. `Put` checks cancellation before each
source read, so a source that can block needs its own way to unblock.
Cancellation can arrive after the final check and still allow a local write
to finish.

### Closing readers

The caller owns and closes the `Put` source if it is also a closer. Keep the S3
request context alive until you finish reading and close a body returned by
`Get`.

### `FS.Close`

Keep the concrete FS handle and call `Close` after the store is no longer in use.

```go
func (f *FS) Close() error
```

## Anti-patterns

### Cleaning untrusted input into a key

Cleaning `reports/../private.csv` first hides the invalid segment and changes
the object being addressed. Pass the original key for validation or generate a
key from a trusted identifier.

### Using an FS key as both an object and a directory

The keys `reports` and `reports/daily.csv` cannot coexist in FS, and deleting
the last child leaves the directory in place. Choose sibling keys such as
`reports/index.json` and `reports/daily.csv`.

### Passing the S3 prefix as part of the key

With `s3.WithPrefix("exports")`, pass `daily.csv`. Passing `exports/daily.csv`
writes to `exports/exports/daily.csv`.

## Testing

Use `storage.NewMemory()` for tests that only need an isolated blob store.

### `storagetest.Run`

Call `storagetest.Run` to check a backend's behavior against the shared contract.

```go
func Run(t *testing.T, newStorage func(testing.TB) storage.Storage)
```

The factory runs once per subtest and must return an empty, isolated store.
Register any cleanup on the `testing.TB` passed to the factory.

This example registers cleanup for a filesystem store.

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

### S3 integration tests

The separate S3 module's integration tests run only when
`STORAGE_S3_TEST_ENDPOINT` is set. The tests create or reuse the
`storage-conformance` bucket. `STORAGE_S3_TEST_ACCESS_KEY` and
`STORAGE_S3_TEST_SECRET_KEY` each default to `minioadmin`.

Run the tests from [the S3 module directory](./s3) against a test S3-compatible
service.

```sh
STORAGE_S3_TEST_ENDPOINT=http://localhost:9000 go test ./... -run \
  '^(TestConformance|TestPresignRoundTrip|TestContentTypeIsPersisted)$'
```

### Local development

For local development, use a Go workspace containing the core and S3 modules.
If Go cannot resolve the S3 module's requirement on `storage v0.1.0`, add a
version-specific workspace replacement pointing to your local core module.

## License

See [LICENSE](./LICENSE).
