# Migrating from MinIO

This guide moves the buckets of a single-node MinIO server to plainbucket.

MinIO's data directory cannot be reused. MinIO stores each object in its own format: the key is a directory holding an `xl.meta` file, larger objects also get a data directory per version, and a folder marker `a/` is stored as a directory named `a__XLDIR__`. Give plainbucket a new, empty directory or volume, and copy the objects through the S3 API with [rclone](https://rclone.org/).

<br/>

## Before You Start

Only the current version of each object is copied, so a versioned MinIO bucket arrives with its latest versions. plainbucket does not keep versions.

MinIO accepts both `a` and `a/b`, in either order, and serves both by name, but its listings show only `a`. A copy tool works from listings, so it never sees `a/b`, and plainbucket refuses to store `a/b` beside `a` anyway (`409 KeyConflict`, see [Limits of the Mapping](layout.md#limits-of-the-mapping)). To find such keys before the move, run this on the MinIO machine against the directory MinIO serves, `/data` here:

```bash
find /data -name xl.meta -not -path '*/.minio.sys/*' | sed 's|/xl.meta$||' |
  awk '{k[$0]} END {for (x in k) {n = split(x, s, "/"); p = s[1]; for (i = 2; i <= n; i++) {if (p in k) {print x; break} p = p "/" s[i]}}}' | sort
```

Each line it prints is the `<data dir>/<bucket>/<key>` path of a key that listings hide. The application that writes such keys has to rename them before the move.

Keys with an empty segment (`a//b`), which plainbucket rejects, cannot exist on MinIO either: it refuses them with `XMinioInvalidObjectName`.

On a case-insensitive filesystem, macOS's default included, plainbucket treats keys that differ only in case as one object ([Limits of the Mapping](layout.md#limits-of-the-mapping)). Coming from MinIO on Linux, put the plainbucket root on a case-sensitive filesystem such as ext4 or XFS.

<br/>

## Map the Settings

MinIO's settings map to these ([Configuration](configuration.md)):

| MinIO | plainbucket |
|---|---|
| `MINIO_ROOT_USER` and `MINIO_ROOT_PASSWORD` | `PLAINBUCKET_ACCESS_KEY` and `PLAINBUCKET_SECRET_KEY` |
| The data directory given to `minio server` | `PLAINBUCKET_ROOT`, a new directory, never MinIO's |
| `--address` | `PLAINBUCKET_ADDRESS` |
| `--console-address`, the console on its own port | `PLAINBUCKET_CONSOLE=true`, the console at `/_console/` on the S3 port ([Web Console](configuration.md#web-console)) |
| `MINIO_BROWSER=off` | `PLAINBUCKET_CONSOLE` left unset |
| `MINIO_DOMAIN` | `PLAINBUCKET_DOMAINS` ([Virtual-Hosted Addressing](configuration.md#virtual-hosted-addressing)) |
| `MINIO_SITE_REGION` (older `MINIO_REGION`) | `PLAINBUCKET_REGION` |
| `public.crt` and `private.key` in the certs directory (`--certs-dir`) | `PLAINBUCKET_TLS_CERT` and `PLAINBUCKET_TLS_KEY` |
| `MINIO_PROMETHEUS_AUTH_TYPE=public` and `/minio/v2/metrics/cluster` | `PLAINBUCKET_METRICS=true` and `/metrics`, served without authentication ([Metrics](configuration.md#metrics)) |
| `/minio/health/live` and `/minio/health/ready` | `/healthz` and `/readyz` ([Health Checks](configuration.md#health-checks)) |
| Users with policies | `credentials` entries, each limited to some buckets, to reads, or both ([Credentials](configuration.md#credentials)) |
| STS `AssumeRole` temporary credentials | The same ([Temporary Credentials](configuration.md#temporary-credentials)) |
| A bucket policy allowing anonymous downloads | `public: true` in the `buckets` map, or `PLAINBUCKET_PUBLIC_BUCKETS` ([Public Reads](configuration.md#public-reads)) |
| Lifecycle expiration rules | `lifecycle` per prefix in the `buckets` map: `delete-after` counts from the write, like an S3 expiration, and `expire-after` from the last use ([Expiry and Size Limits](configuration.md#expiry-and-size-limits)) |
| Bucket notifications to a webhook | `notify` in the `buckets` map ([Event Notifications](configuration.md#event-notifications)) |
| Bucket quota | `max-size` in the `buckets` map ([Expiry and Size Limits](configuration.md#expiry-and-size-limits)) |
| Bucket replication | `replicate` in the `buckets` map ([Replication](configuration.md#replication)) |
| Versioning, object lock and retention, server-side encryption with KMS, objects spread over several drives or servers | Not available ([Not Implemented](compatibility.md#not-implemented)) |

The bucket settings go in the `buckets` map of the YAML file ([Buckets](configuration.md#buckets)), because plainbucket answers `501` to the S3 APIs that would set them ([Not Implemented](compatibility.md#not-implemented)).

<br/>

## Copy the Data

Give rclone a remote for each server in its `rclone.conf`:

```ini
[minio]
type = s3
provider = Minio
endpoint = https://minio.example.com
access_key_id = <MinIO access key>
secret_access_key = <MinIO secret key>
region = us-east-1

[plainbucket]
type = s3
provider = Other
endpoint = https://s3.example.com
access_key_id = <plainbucket access key>
secret_access_key = <plainbucket secret key>
region = us-east-1
force_path_style = true
```

When MinIO has a region set (`MINIO_SITE_REGION`, or the older `MINIO_REGION`), `region` of the `minio` remote must match it; without one, MinIO accepts any region. plainbucket does not check the region ([Credentials](configuration.md#credentials)).

This copies every bucket and creates the buckets on plainbucket:

```bash
rclone copy --metadata minio: plainbucket:
```

`--metadata` keeps each object's `Content-Type`, its stored headers such as `Cache-Control`, and its user metadata (`x-amz-meta-*`); rclone also adds its own `mtime` and `btime` user metadata. Without it only `Content-Type` survives, so it is required.

Each copied object's `LastModified` on plainbucket is the time of the copy, so `expire-after` and `delete-after` rules count from the move ([Expiry and Size Limits](configuration.md#expiry-and-size-limits)).

### Final Pass

Running the same `rclone copy` again copies only what is missing or changed. The first copy can therefore run while MinIO is still in use, followed by a final pass after the writers stop. For the final pass, `rclone sync` also removes the keys deleted from MinIO in the meantime. Run it per bucket, after a dry run:

```bash
rclone sync --dry-run --metadata minio:site plainbucket:site
rclone sync --metadata minio:site plainbucket:site
```

[S3 Compatibility](compatibility.md) lists the rclone operations plainbucket's CI runs against it.

### Folder Markers and Object Tags

rclone copies neither object tags nor folder markers, the zero-byte keys ending in `/` that the S3 console creates ([Directory Markers](layout.md#directory-markers)). Its `--create-empty-src-dirs --s3-directory-markers` flags would write a marker for every folder, not only for those MinIO has. Once the final pass is done, copy both with the aws cli instead. `minio` and `plainbucket` are aws cli profiles holding each server's keys, and MinIO's region if it has one:

```bash
src() { aws --profile minio --endpoint-url https://minio.example.com "$@"; }
dst() { aws --profile plainbucket --endpoint-url https://s3.example.com "$@"; }
bucket=site

src s3api list-objects-v2 --bucket "$bucket" --query "Contents[?ends_with(Key, '/')].Key" --output text | tr '\t' '\n' |
  while IFS= read -r key; do
    case $key in '' | None) continue ;; esac
    dst s3api put-object --bucket "$bucket" --key "$key" >/dev/null
  done

rclone lsf -R --files-only "minio:$bucket" | while IFS= read -r key; do
  tags=$(src s3api get-object-tagging --bucket "$bucket" --key "$key" --query TagSet --output json)
  [ "$tags" = "[]" ] && continue
  dst s3api put-object-tagging --bucket "$bucket" --key "$key" --tagging "{\"TagSet\": $tags}"
done
```

Set `bucket` and run it for each bucket.

<br/>

## Verify

Plain `rclone check minio: plainbucket:` compares hashes, and reports the objects MinIO stored from multipart uploads as "hashes could not be checked". rclone uploads those again in its own way, so they get a different ETag on plainbucket, though their bytes are identical. With `--download`, rclone reads both sides and compares the bytes instead:

```bash
rclone check --download minio: plainbucket:
```

It should find no differences. For a list of what plainbucket now holds, `plainbucket inventory` writes every object with its ETag, checksums and content type ([Commands](configuration.md#commands)).

Keep MinIO until the check passes.

<br/>

## Switch Clients Over

Change each client's endpoint and keys to plainbucket's. Keep path-style addressing as with MinIO, or set `PLAINBUCKET_DOMAINS` and wildcard DNS for virtual-hosted style ([Virtual-Hosted Addressing](configuration.md#virtual-hosted-addressing)).

<br/>

## Copying Files Instead

For data whose metadata does not matter, such as archives and backups, a bucket can also be copied into the root as plain files. Any directory under the root with a valid bucket name is a bucket, and the files in it are its objects ([Buckets and Objects](layout.md#buckets-and-objects)), so rclone can copy from MinIO straight into the root, on the machine that holds the root and while the server runs. With the root at `/srv/objects`:

```bash
rclone copy --use-server-modtime minio:backups /srv/objects/backups
```

Copied this way:

- Each file's modification time is MinIO's `LastModified`, which plainbucket takes as the object's last write. Without `--use-server-modtime`, rclone uses the original file time it stores on objects it uploaded itself, which can be much older.
- Until an object is first read, that time is also its last use, so under `expire-after`, or `max-size` with `evict`, the next hourly pass may remove objects that look long unused. Copy into a bucket without limits, and set them after the `fsck --repair` below ([Expiry and Size Limits](configuration.md#expiry-and-size-limits)).
- `Content-Type` is guessed again from the file extension (`text/css` comes back as `text/css; charset=utf-8`), and stored headers, user metadata and tags are lost.
- Listings show placeholder ETags ending in `-1` until an object is read ([Metadata and Files Changed Outside the Server](layout.md#metadata-and-files-changed-outside-the-server)). Stopping the server and running `plainbucket fsck --repair` records the real ETags of every object at once, and counts each object as just used.
- The files must be readable and writable by the user the server runs as; [Quick Start](../README.md#quick-start) says which user the image runs as.

<br/>

## On Kubernetes

With the [Helm chart](../helm/plainbucket/README.md), give plainbucket its own volume (`persistence`) instead of MinIO's, and put its keys in a Secret (`auth.existingSecret`). The rclone commands above run from any machine or pod that reaches both Services.
