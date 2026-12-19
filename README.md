# ChunkVault

> A fast, client-side encrypted, content-defined deduplicating backup engine written in Go (`module restic-clone`).

Inspired by [restic](https://github.com/restic/restic), **ChunkVault** splits byte streams into variable-sized chunks using Rabin rolling fingerprints, authenticates and encrypts payloads client-side with **AES-256-GCM** using **Argon2id**-derived keys, bundles chunks into self-describing pack files, and persists blobs to pluggable storage backends.

[Architecture](#architecture-and-data-flow) • [Status](#implementation-status) • [Documentation](#documentation) • [Build & Test](#build-and-test-instructions) • [License](#license)

---

## Table of Contents

- [Key Features](#key-features)
- [Implementation Status](#implementation-status)
- [Architecture and Data Flow](#architecture-and-data-flow)
- [Documentation](#documentation)
  - [Design and Package Docs](#design-and-package-docs)
  - [Cryptographic Specification](#cryptographic-specification)
  - [Content-Defined Chunking](#content-defined-chunking)
  - [Pack File Binary Format](#pack-file-binary-format)
  - [Storage Backends and Repository Layout](#storage-backends-and-repository-layout)
  - [Package API Reference](#package-api-reference)
- [Project Structure](#project-structure)
- [Build and Test Instructions](#build-and-test-instructions)
- [License](#license)

---

## Key Features

- **Content-Defined Chunking (CDC):** Uses a Rabin rolling hash (`512 KiB` minimum to `8 MiB` maximum chunk size) with a per-repository irreducible polynomial so byte insertions or shifts only affect adjacent chunks.
- **Zero-Knowledge Client-Side Encryption:** Derives 256-bit keys with **Argon2id** (`64 MiB` memory, 3 iterations, parallelism 2) and encrypts chunks with **AES-256-GCM** using a fresh random nonce per encryption.
- **Content-Addressed Deduplication:** Identifies payloads by their plaintext **SHA-256** digest (`crypto.ID`), ensuring identical chunks deduplicate across files and snapshots without revealing plaintext to storage.
- **Pack Bundling:** Aggregates encrypted chunks toward a `24 MiB` target size into self-describing pack files with JSON index footers, reducing inode usage and remote API overhead.
- **Pluggable Storage Backends:** Abstracts blob I/O behind a minimal 5-method `Backend` interface (`Save`, `Load`, `Stat`, `List`, `Delete`), with atomic local disk storage implemented (`tmp` + `fsync` + `rename`) and S3 planned.
- **Crash-Safe Design:** All stored data objects are immutable and content-addressed; planned snapshot manifests serve as atomic commit points.

---

## Implementation Status

ChunkVault is being built bottom-up in stages (see [sysDesign.md](./sysDesign.md) for the full design specification):

| Component | Package | Status | Notes |
|---|---|---|---|
| **Cryptography** | `internal/crypto` | Implemented & tested | Argon2id KDF, AES-256-GCM AEAD, SHA-256 content IDs (`4/4` unit tests passing) |
| **Chunker** | `internal/chunker` | Implemented | Rabin rolling-hash stream splitter (`512 KiB`–`8 MiB`); unit tests pending |
| **Packer** | `internal/pack` | Implemented | `24 MiB` pack writer with JSON footer & 4-byte length trailer; unit tests pending |
| **Backend Interface** | `internal/backend` | Implemented | `Backend` interface and `ErrNotFound` contract defined |
| **Local Backend** | `internal/backend/local` | In progress | Atomic writes (`0o700`), 2-char prefix fan-out, `Load`/`Stat`/`List`/`Remove` implemented; `Delete` signature alignment pending |
| **Index** | `internal/index` | Planned | BoltDB chunk ID → pack location lookup map |
| **Repository Core** | `internal/repository` | Planned | `StoreFile`/`StoreBlob` pipeline orchestrator |
| **Tree & Snapshot** | `internal/tree`, `internal/snapshot` | Planned | Merkle directory trees and snapshot manifests |
| **CLI** | `cmd/backup` | Planned | Cobra CLI commands (`init`, `backup`, `restore`, `snapshots`, `ls`, `check`) |
| **Cloud Backend** | `internal/backend/s3` | Planned | S3-compatible object storage backend |

---

## Architecture and Data Flow

The end-to-end architecture flows top-down through five decoupled layers:

```text
CLI (cmd/backup) [planned]
        │
        ▼
Tree & Snapshot (internal/tree, internal/snapshot) [planned]
        │  Directory walk, Merkle tree blobs, manifest commit point
        ▼
Repository Core (internal/repository) [planned]
        │  Coordinates deduplication & pipeline execution
        ├───────────────┬──────────────┬───────────────┐
        ▼               ▼              ▼               ▼
    Chunker          Crypto         Packer           Index
internal/chunker  internal/crypto  internal/pack  internal/index
 [implemented]     [implemented]   [implemented]    [planned]
        │               │              │               │
        └───────────────┴──────────────┴───────────────┘
                                │
                                ▼
             Storage Backend (internal/backend) [implemented]
               ├── Local (internal/backend/local) [in progress]
               └── S3    (internal/backend/s3)    [planned]
```

### Planned Operational Pipelines

1. **Backup (Write Path):** Stream each file sequentially through `chunker.Split` → compute plaintext `crypto.ContentID` → skip if present in `index` → encrypt new chunks via `crypto.Encrypt` → append to `pack.Writer` → flush finalized packs via `Backend.Save` at `24 MiB` (`pack.TargetSize`) → batch-update index → write snapshot manifest as the single commit point.
2. **Restore (Read Path):** Load snapshot manifest → recursively decrypt and verify Merkle tree blobs → look up chunk `(packID, offset, length)` in `index` → read byte ranges from pack → decrypt with `crypto.Decrypt` → verify `crypto.ContentID(plaintext) == chunkID` before writing to disk.
3. **Prune (Garbage Collection):** Mark all chunks reachable from active snapshots/trees, rewrite partially-live packs safely before deleting obsolete ones, and remove dead packs.

---

## Documentation

### Design and Package Docs

- **Architecture & System Specification:** See [sysDesign.md](./sysDesign.md) for the full design specification covering concurrency, failure recovery, scalability estimates, and engineering trade-offs.
- **Inline Go Documentation:** Inspect package signatures and comments directly from the repository root using `go doc`:

  ```bash
  go doc ./internal/crypto
  go doc ./internal/chunker
  go doc ./internal/pack
  go doc ./internal/backend
  go doc ./internal/backend/local
  ```

---

### Cryptographic Specification

Implemented in `internal/crypto` ([kdf.go](./internal/crypto/kdf.go), [aead.go](./internal/crypto/aead.go), [id.go](./internal/crypto/id.go)):

#### 1. Key Derivation (Argon2id)

Keys are derived from passphrases using `golang.org/x/crypto/argon2` (`argon2.IDKey`) with a random salt from `crypto/rand`.

| Parameter | Default Value | Description |
|---|---|---|
| `Memory` | `65536` (`64 * 1024` KiB = 64 MiB) | Memory cost in KiB |
| `Iterations` | `3` | Time cost (number of passes) |
| `Parallelism` | `2` | Degree of parallelism (lanes/threads) |
| `Keylen` | `32` bytes (256-bit) | Output key size for AES-256 |

#### 2. Authenticated Encryption (AES-256-GCM)

Every call to `crypto.Encrypt(key, plaintext)` creates a fresh random nonce via `crypto/rand` (`gcm.NonceSize()`, 12 bytes) and returns a single authenticated byte slice:

```text
+--------------------+----------------------------------+----------------------+
| Nonce (12 bytes)   | Ciphertext (len(plaintext) bytes) | GCM Auth Tag (16 B)  |
+--------------------+----------------------------------+----------------------+
```

- `crypto.Decrypt(key, ciphertext)` verifies the slice is at least `gcm.NonceSize()` bytes (`ErrInvalidCyphertext` otherwise) and authenticates the ciphertext before returning plaintext (`ErrDecryptionFailed` on tampering or wrong key).

#### 3. Content Addressing

- `crypto.ContentID(data []byte) ID` computes the **SHA-256** digest (`[32]byte`) of **plaintext** bytes.
- Hashing plaintext rather than ciphertext is deliberate: random AES-GCM nonces produce distinct ciphertexts on every encryption, so plaintext content IDs are required for deduplication while remaining isolated from untrusted storage backends inside encrypted packs/trees.

#### 4. Threat Model Summary

- **Protected against:** Unauthorized storage providers reading backup data; silent bit-rot or ciphertext modification (caught by AES-GCM tags and SHA-256 verification).
- **Not protected against:** Compromise of the machine performing backups (which holds keys in memory); traffic/chunk-size observation at the storage layer; weak user passphrases.

---

### Content-Defined Chunking

Implemented in [internal/chunker/chunker.go](./internal/chunker/chunker.go) on top of `github.com/restic/chunker`:

| Constant / Function | Value / Role |
|---|---|
| `MinSize` | `512 * 1024` bytes (`512 KiB`) |
| `MaxSize` | `8 * 1024 * 1024` bytes (`8 MiB`) |
| `NewPolynomial()` | Generates a random irreducible polynomial (`rchunker.Pol`) per repository |
| `Split(r, poly, cb)` | Streams `r` using an `8 MiB` buffer without loading whole files into memory, invoking `cb(Chunk)` for each boundary |

Each `Chunk` carries a copied byte slice (`Data []byte`), stream `Offset uint`, and `Length uint`.

---

### Pack File Binary Format

Implemented in [internal/pack/pack.go](./internal/pack/pack.go) to batch small chunks into larger blobs (`TargetSize = 24 * 1024 * 1024` bytes / `24 MiB`):

```text
+-------------------+-------------------+-----+--------------------+----------------------+
| Encrypted Chunk 0 | Encrypted Chunk 1 | ... | JSON Index Footer  | Footer Length (4 B)  |
+-------------------+-------------------+-----+--------------------+----------------------+
                                                ▲                    ▲
                                                │                    └─ uint32 little-endian
                                                └─ []pack.Entry JSON
```

1. **Data Section:** Concatenated encrypted chunk payloads (`[nonce || ciphertext || tag]`).
2. **Index Footer:** JSON array of `pack.Entry` objects recording exact byte ranges:

   ```json
   [
     {
       "id": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
       "offset": 0,
       "length": 524316
     }
   ]
   ```

3. **Trailer (4 bytes):** `uint32` little-endian byte length of the JSON footer so readers can seek directly to `fileSize - 4 - footerLen` to reconstruct the local index without downloading every chunk.
4. **Pack ID:** 16 random bytes from `crypto/rand`, encoded as a 32-character lowercase hex string.

---

### Storage Backends and Repository Layout

#### Backend Interface (`internal/backend`)

All storage implementations conform to `backend.Backend` ([backend.go](./internal/backend/backend.go)):

```go
type Backend interface {
    Save(id string, r io.Reader) error
    Load(id string) (io.ReadCloser, error)
    Stat(id string) (int64, error)
    List() ([]string, error)
    Delete(id string) error
}
```

Missing objects return errors wrapping `backend.ErrNotFound`.

#### Local Backend (`internal/backend/local`)

Implemented in [local.go](./internal/backend/local/local.go):

- **Permissions:** Root and fan-out directories are created with `0o700`.
- **Directory Fan-Out:** Blobs are stored under `<root>/<id[:2]>/<id>` (or `<root>/<id>` if `len(id) < 2`) to prevent single-directory bottlenecks.
- **Atomic Writes:** `Save` rejects existing IDs, streams into `<path>.tmp`, flushes with `f.Sync()`, closes, and commits atomically via `os.Rename`. Failed writes remove the `.tmp` file. `List()` ignores directories and `.tmp` leftovers.

#### Planned Repository Layout

```text
repo/
├── config.json                    # Unencrypted KDF/chunker params & encrypted master key
├── data/
│   ├── ab/
│   │   └── ab3f...                # Encrypted pack files fanned out by 2-char ID prefix
│   └── cd/
│       └── cd91...
├── index/
│   └── index.boltdb               # Local chunk ID → pack location cache (rebuildable)
└── snapshots/
    └── 2026-08-15T09-12-00Z       # Snapshot manifests (root tree ID, timestamp, metadata)
```

---

### Package API Reference

<details>
<summary><strong>Click to expand exported Go APIs across implemented packages</strong></summary>

#### `internal/crypto`

- `type KDFParams struct { Memory uint32; Iterations uint32; Parallelism uint8; Keylen uint32 }`
- `func DefaultKDFParams() KDFParams`
- `func DeriveKey(password, salt []byte, params KDFParams) []byte`
- `func GenerateSalt(length int) ([]byte, error)`
- `var ErrDecryptionFailed, ErrInvalidCyphertext error`
- `func Encrypt(key, plaintext []byte) ([]byte, error)`
- `func Decrypt(key, ciphertext []byte) ([]byte, error)`
- `type ID [32]byte`
- `func (id ID) String() string`
- `func ContentID(data []byte) ID`

#### `internal/chunker`

- `const MinSize = 512 * 1024`
- `const MaxSize = 8 * 1024 * 1024`
- `type Chunk struct { Data []byte; Offset uint; Length uint }`
- `func NewPolynomial() (rchunker.Pol, error)`
- `func Split(r io.Reader, poly rchunker.Pol, cb func(Chunk) error) error`

#### `internal/pack`

- `const TargetSize = 24 * 1024 * 1024`
- `type Entry struct { ID string; Offset uint64; Length uint32 }`
- `type Writer struct`
- `func NewWriter() *Writer`
- `func (w *Writer) Add(id string, encrypted []byte)`
- `func (w *Writer) Size() int`
- `func (w *Writer) Len() int`
- `func (w *Writer) Finalize() (packID string, data []byte, entries []Entry, err error)`

#### `internal/backend` & `internal/backend/local`

- `backend.ErrNotFound` (`"blob not found"`)
- `type backend.Backend interface { Save; Load; Stat; List; Delete }`
- `type local.Local struct`
- `func local.New(dir string) (*Local, error)`
- `func (l *Local) Save(id string, r io.Reader) error`
- `func (l *Local) Load(id string) (io.ReadCloser, error)`
- `func (l *Local) Stat(id string) (int64, error)`
- `func (l *Local) List() ([]string, error)`
- `func (l *Local) Remove(id string) error` *(pending rename to `Delete` to match `backend.Backend`)*

</details>

---

## Project Structure

```text
restic-clone/
├── internal/
│   ├── backend/
│   │   ├── backend.go           # Storage Backend interface & ErrNotFound
│   │   └── local/
│   │       └── local.go         # Local filesystem backend (atomic writes + fan-out)
│   ├── chunker/
│   │   └── chunker.go           # Content-defined chunker (Rabin rolling hash)
│   ├── crypto/
│   │   ├── aead.go              # AES-256-GCM authenticated encryption
│   │   ├── crypto_test.go       # Unit tests for KDF, AEAD, and content IDs
│   │   ├── id.go                # SHA-256 content ID type
│   │   └── kdf.go               # Argon2id key derivation & salt generation
│   └── pack/
│       └── pack.go              # Pack builder & JSON/binary footer serializer
├── cmd/backup/                  # (Planned) CLI entry point
├── internal/index/              # (Planned) BoltDB chunk index
├── internal/repository/         # (Planned) Backup/restore pipeline coordinator
├── internal/snapshot/           # (Planned) Snapshot manifests & metadata
├── internal/tree/               # (Planned) Directory walker & Merkle tree builder
├── go.mod                       # Go module (restic-clone, Go 1.26.5)
├── go.sum                       # Dependency checksums
├── sysDesign.md                 # System design specification
└── README.md
```

---

## Build and Test Instructions

### Prerequisites

- **Go 1.26.5** or later (matching `go.mod`)
- **Git**

### 1. Clone and Download Dependencies

```bash
git clone https://github.com/shivamS0-78/ChunkVault.git
cd ChunkVault
go mod download
go mod verify
```

### 2. Build Packages

Compile the implemented core packages:

```bash
go build ./internal/crypto ./internal/chunker ./internal/pack ./internal/backend
```

Compile all packages in the module:

```bash
go build ./...
```

> [!NOTE]
> **Current Build Status:**
> - ChunkVault is currently at the core-library stage; the `cmd/backup` CLI entrypoint is planned, so `go build` compiles library packages rather than producing a CLI executable yet (once implemented, building the binary will be `go build -o chunkvault ./cmd/backup`).
> - `internal/backend/local/local.go` currently implements `Remove` instead of `Delete` on `backend.Backend`, so `go build ./...` and `go test ./...` report a compile error in `internal/backend/local` until that method name is aligned.

### 3. Run Tests

Run the passing cryptography test suite:

```bash
go test -v ./internal/crypto
```

Run tests with Go's race detector and code coverage:

```bash
go test -race -v ./internal/crypto
go test -cover ./internal/crypto
```

Run all package tests across the repository:

```bash
go test -v ./...
```

---

## License

This project is licensed under the **MIT License**.

- **Permissions:** Commercial use, modification, distribution, and private use are permitted.
- **Conditions:** The license and copyright notice must be included in all copies or substantial portions of the software.
- **Limitations:** Provided **"AS IS"**, without warranty of any kind, and without liability for the authors.

> [!NOTE]
> A standalone `LICENSE` file is not currently present at the repository root; the MIT License terms are included below for reference.

<details>
<summary><strong>MIT License Text</strong></summary>

```text
MIT License

Copyright (c) 2026 ChunkVault Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>
