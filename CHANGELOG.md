# Changelog

All notable changes to this project will be documented in this file.

## Unreleased (2026-12-10)

### Documentation

- add a MinIO migration guide and say when to use plainbucket ([d0f0f8a](https://github.com/somaz94/plainbucket/commit/d0f0f8a8db6cc870eebea3ac6eaeb4bcd9253cc6))

### Chores

- **deps:** bump distroless/static-debian13 from `25ac8f0` to `aafe993` (#9) ([#9](https://github.com/somaz94/plainbucket/pull/9)) ([d9ad3c1](https://github.com/somaz94/plainbucket/commit/d9ad3c1868c3718a90dbc3832000117c8a4ffde5))
- **deps:** bump the compat-minor group in /compat with 6 updates (#12) ([#12](https://github.com/somaz94/plainbucket/pull/12)) ([fb0d7d7](https://github.com/somaz94/plainbucket/commit/fb0d7d701b9e1a0e0c1aee49b857f122e34ffa3f))
- **deps:** bump the compat-minor group in /compat with 4 updates (#11) ([#11](https://github.com/somaz94/plainbucket/pull/11)) ([e98d921](https://github.com/somaz94/plainbucket/commit/e98d9210c53f1758cecf3a86fe70dd25fd81ca33))
- **deps:** bump the compat-minor group in /compat with 6 updates (#10) ([#10](https://github.com/somaz94/plainbucket/pull/10)) ([518e47e](https://github.com/somaz94/plainbucket/commit/518e47e9241e63ea7faad526c2fd4163e89c4c98))

### Contributors

- somaz

<br/>

## [v0.11.1](https://github.com/somaz94/plainbucket/compare/v0.11.0...v0.11.1) (2026-11-18)

### Bug Fixes

- harden body timeouts, free-space budget, reload and bucket races ([b8da9eb](https://github.com/somaz94/plainbucket/commit/b8da9eb0a79f643136553e1d4cf8b5fea19fac70))

### Chores

- bump version to v0.11.1 ([abb7f49](https://github.com/somaz94/plainbucket/commit/abb7f49aa7cb2448f884d4b6c284fc119e2d402f))

### Contributors

- somaz

<br/>

## [v0.11.0](https://github.com/somaz94/plainbucket/compare/v0.10.0...v0.11.0) (2026-11-18)

### Features

- accept copy-source if-modified-since and if-unmodified-since ([68e7376](https://github.com/somaz94/plainbucket/commit/68e73769082289c65ca4468581bc6dc202c056f5))

### Bug Fixes

- harden body deadlines, query sort order, startup and bucket locks ([e797a46](https://github.com/somaz94/plainbucket/commit/e797a46be157f2e7fd2cffef5d7bdde5e46b124c))

### Documentation

- add a demo GIF of objects stored as plain files ([1dd9d57](https://github.com/somaz94/plainbucket/commit/1dd9d575d80b02e9f2a4a6724c2c78a23c4e12cc))

### Chores

- bump version to v0.11.0 ([e7bbac4](https://github.com/somaz94/plainbucket/commit/e7bbac47fd6135532a5f528f82ea4747b6ed5de8))
- **deps:** bump distroless/static-debian13 from `18f4cc2` to `25ac8f0` (#6) ([#6](https://github.com/somaz94/plainbucket/pull/6)) ([99923c2](https://github.com/somaz94/plainbucket/commit/99923c24e3e66820c8e608e74da636688683eb28))
- **deps:** bump the compat-minor group in /compat with 6 updates (#8) ([#8](https://github.com/somaz94/plainbucket/pull/8)) ([fd89c30](https://github.com/somaz94/plainbucket/commit/fd89c30d832d018e21ef488b594f8d7f657753fa))
- **deps:** bump the compat-minor group in /compat with 6 updates (#7) ([#7](https://github.com/somaz94/plainbucket/pull/7)) ([6dd7971](https://github.com/somaz94/plainbucket/commit/6dd7971a8ba0030a9515591c7f27b56c3576265d))
- **deps:** bump distroless/static-debian13 from `d620678` to `18f4cc2` (#4) ([#4](https://github.com/somaz94/plainbucket/pull/4)) ([3516467](https://github.com/somaz94/plainbucket/commit/35164675cb6fefadd4d6c9a104e4eab5b7be1a6a))
- **deps:** bump the compat-minor group in /compat with 3 updates (#5) ([#5](https://github.com/somaz94/plainbucket/pull/5)) ([30f718b](https://github.com/somaz94/plainbucket/commit/30f718ba4cc399bea26da7efd6dececad262d3e4))

### Contributors

- somaz

<br/>

## [v0.10.0](https://github.com/somaz94/plainbucket/compare/v0.9.0...v0.10.0) (2026-10-28)

### Features

- flush deletes before answering them ([fe60feb](https://github.com/somaz94/plainbucket/commit/fe60feb9ac9f1e9020470363c037c02889fc0760))
- dashboard panel for failed directory flushes ([6f8ac43](https://github.com/somaz94/plainbucket/commit/6f8ac43efba0674d4b0805ba0f6f633d5c113447))

### Bug Fixes

- answer re-creating an owned bucket with 200 in us-east-1 ([8162cea](https://github.com/somaz94/plainbucket/commit/8162ceaaec6111af4ec488dc8d6ec39789885a2b))
- answer a repeated CompleteMultipartUpload with its first answer ([35ac5e7](https://github.com/somaz94/plainbucket/commit/35ac5e7aed2f90c805e1562912f6ac4c51906fac))
- check directory flushes at startup and test the console and fsck warnings ([0538a7b](https://github.com/somaz94/plainbucket/commit/0538a7bae5989508a63fa7790009fd70ee0edc96))
- tell the server's own same-size rewrites apart by inode ([624fcb6](https://github.com/somaz94/plainbucket/commit/624fcb6fbded9c94dfeca3c1db51aa02d22d3ac6))

### Documentation

- drop the claim that bucket tags are not implemented ([c140e88](https://github.com/somaz94/plainbucket/commit/c140e88c99ae88d83ddbfa3f71dbf788cb6b73dd))

### Continuous Integration

- bound the time the test downloads may take ([3f19546](https://github.com/somaz94/plainbucket/commit/3f19546b1977f3b13a9e0455547a9ccb2030bb92))

### Chores

- bump version to v0.10.0 ([17189fc](https://github.com/somaz94/plainbucket/commit/17189fc19d865f9e5ade6971bd15506cae559cdc))

### Contributors

- somaz

<br/>

## [v0.9.0](https://github.com/somaz94/plainbucket/compare/v0.8.0...v0.9.0) (2026-10-28)

### Features

- alert on failed directory flushes in the Helm chart ([e15a8ae](https://github.com/somaz94/plainbucket/commit/e15a8aecddb6a1b1c0c3b9d2b2051793f351a3da))
- replicate with temporary credentials and their session token ([6776b42](https://github.com/somaz94/plainbucket/commit/6776b42f5440058c6403f739aa10510fd312e735))

### Bug Fixes

- warn in fsck when a directory flush fails ([5a1e1ff](https://github.com/somaz94/plainbucket/commit/5a1e1ff7009f9c0da4c6fe9eb7f8e51fc7321ec9))
- send Retry-After with the console usage 503 ([62e1654](https://github.com/somaz94/plainbucket/commit/62e1654051c0a7f17c3fdb629a1c9e96bbf66d73))
- warn once when the filesystem refuses to flush directories ([57cc8f6](https://github.com/somaz94/plainbucket/commit/57cc8f680b3ceec8ce12288cec00febe80a54a5f))
- bound the console usage bucket listing by the storage timeout ([88da28f](https://github.com/somaz94/plainbucket/commit/88da28f3505949766bc61686a456791b59bb9f89))
- count and log failed directory flushes ([08129e7](https://github.com/somaz94/plainbucket/commit/08129e7bf6d88de2d52209a81cf6e1f169702aaa))
- reload again when a file only the new configuration names changes during the reload ([e87e895](https://github.com/somaz94/plainbucket/commit/e87e895be43cc94f0466eb18f27fea9a8bc884f9))
- reload again when a file changes while a reload reads it ([065e189](https://github.com/somaz94/plainbucket/commit/065e18946f58b2434fd51d01386d07bfb364c9e2))
- recheck a mismatched sidecar under the key lock before rebuilding it ([9a6bf78](https://github.com/somaz94/plainbucket/commit/9a6bf786dd0f0d7341748559b4905afb6b273157))
- sync staged files and the directories a write changes ([caa00af](https://github.com/somaz94/plainbucket/commit/caa00af3b8f560eef70901ac20dc55d76b45fd94))
- answer a directory key only for a marker or an empty directory, as listed ([d83beeb](https://github.com/somaz94/plainbucket/commit/d83beeb13919863946d8e14478e0e36a9e3a21bd))
- decode RFC 2047 metadata from a replication target before comparing ([7271be6](https://github.com/somaz94/plainbucket/commit/7271be69fc0b84b98dd8ee4d809edebcf1a56419))
- keep a webhook's queue on secret rotation and try a removed one's events once ([e81fa1b](https://github.com/somaz94/plainbucket/commit/e81fa1b06e3053549881b2dff38826895d140bb7))
- leave a part that gives up to the next comparison instead of re-uploading ([14cc2d0](https://github.com/somaz94/plainbucket/commit/14cc2d063a917c8e3c889ecd74f74bbd3966f47b))
- wait as long as a webhook's Retry-After asks before retrying ([00ebb7f](https://github.com/somaz94/plainbucket/commit/00ebb7f3d08af8bb8b2c9a67a55e3b02db148adc))
- keep a changed rule's comparison time and hide replication metrics without rules ([16ae755](https://github.com/somaz94/plainbucket/commit/16ae755a74d4b53cffa75cbb7efb1f4f2c15fa26))
- read usage and limits once per metrics scrape ([fdb2429](https://github.com/somaz94/plainbucket/commit/fdb242985daaa62ed1e6606f3c6af7562ec277d3))
- bound the free-space query of /metrics and the console ([a6c91d4](https://github.com/somaz94/plainbucket/commit/a6c91d4ef0dcc8395a0d4068b21d4bca82356e6d))
- check buckets in name order and refuse a second YAML document ([8f3b140](https://github.com/somaz94/plainbucket/commit/8f3b1407c12f7814e50a34fd47c94aa8c2ec8af5))
- record abandoned requests as 499 and tidy /metrics and denial logs ([22cf8f8](https://github.com/somaz94/plainbucket/commit/22cf8f82f73b0cd5b8f989d6b6fbb8e577369bbe))
- let a nil replicator report nothing instead of panicking ([1d48f03](https://github.com/somaz94/plainbucket/commit/1d48f033c98d7f0a3e003a510fcdac883ea7462c))
- count a write before reading the read-only mode ([1f4f096](https://github.com/somaz94/plainbucket/commit/1f4f096cf0637007a5cb8395aaaab9a7384c653b))

### Code Refactoring

- remove the test-only BucketUsage and BucketLimit ([5b92880](https://github.com/somaz94/plainbucket/commit/5b9288081288fc7b99fc8053fb01263ed40b9d0a))
- split ServeHTTP into probe, dispatch and access-log steps ([6cc7734](https://github.com/somaz94/plainbucket/commit/6cc7734ce992bb3d15d3b2fda862cb67beffa387))
- move routing, error mapping and event hooks out of handler.go ([3715b4e](https://github.com/somaz94/plainbucket/commit/3715b4ef2bc5d74aa53519d1f199918e56ad9daa))
- validate buckets and domains outside validateAccess ([af656bc](https://github.com/somaz94/plainbucket/commit/af656bc2cf4ddd1a58385061bd864814dc50e745))
- one function per concern in bucket validation ([e63f163](https://github.com/somaz94/plainbucket/commit/e63f16316bbe04cbc18e09d6e816cd3f69ef7377))
- split env parsing and validation out of config.go ([3a5dc63](https://github.com/somaz94/plainbucket/commit/3a5dc6324bca9b52d535efc2b7820b4b690d7543))
- name the replication backoff like the notifier's ([21d940c](https://github.com/somaz94/plainbucket/commit/21d940ce5d1ef9e59d79b376cc6af6bf9921363f))
- split store.go into paths, sidecar and write files ([23c42d0](https://github.com/somaz94/plainbucket/commit/23c42d0e6f028f8014c0a450b4d52d4262a39958))
- share the pinned e2e download in e2e-lib.sh ([dea52a7](https://github.com/somaz94/plainbucket/commit/dea52a773e0669041c0c579d8a49b2c723e87e5a))
- bundle the metrics scrape inputs into one struct ([05e7789](https://github.com/somaz94/plainbucket/commit/05e7789c03c2c49d2f00d24e0cd01272865b62b0))

### Tests

- reproduce the certificate reload race deterministically ([1afadc9](https://github.com/somaz94/plainbucket/commit/1afadc901330fa5ebfefda690a2c619ca14f17ba))
- wait for the sent count before checking webhook stats ([179749b](https://github.com/somaz94/plainbucket/commit/179749bafc90d1d0f9896af9884da55fec8c794b))
- wait for both rules' copies before counting a retag ([375a311](https://github.com/somaz94/plainbucket/commit/375a31112a35b71dd5a0a2013735881d32ca72bd))
- retry e2e downloads and create their cache directory ([47ef4c9](https://github.com/somaz94/plainbucket/commit/47ef4c9774abb50310c79e3c7a846abb5ce58ea7))
- wait for the first comparison before replacing the clock ([8800bf1](https://github.com/somaz94/plainbucket/commit/8800bf1c58ef1c92f1e3e82ff8faadaa0ae8a72a))
- pin access log field order ([d25e581](https://github.com/somaz94/plainbucket/commit/d25e581abd713473b8bf90bb874cd17a3948c557))
- pin config validation error messages ([582af06](https://github.com/somaz94/plainbucket/commit/582af061df5a9810ee695f894e1d9e9e5399984b))
- wait for the recorded ETag in the replication test ([8e59797](https://github.com/somaz94/plainbucket/commit/8e5979797ffd2c241bc2973b142927b0d0425b6e))

### Chores

- bump version to v0.9.0 ([7586a70](https://github.com/somaz94/plainbucket/commit/7586a706ad53512fae3013a032e6076b6681d7bc))

### Contributors

- somaz

<br/>

## [v0.8.0](https://github.com/somaz94/plainbucket/compare/v0.7.0...v0.8.0) (2026-10-27)

### Features

- replicate buckets to another S3 endpoint ([42a05fb](https://github.com/somaz94/plainbucket/commit/42a05fbc9d7da383d120c5a542fbfb935543837e))
- outgoing SigV4 signer and an S3 client ([4054259](https://github.com/somaz94/plainbucket/commit/4054259adfb6a27460f6e1d51f4494a1cad57838))
- bucket tagging API ([bea0b9e](https://github.com/somaz94/plainbucket/commit/bea0b9e87428c7ac91a4c7b66d6e048387332dfb))
- inventory command listing every object as CSV or JSON Lines ([3507461](https://github.com/somaz94/plainbucket/commit/35074619e6d67547062a41c57ce031bae7024da1))
- bucket-metrics reporting every bucket's usage ([dbb86d6](https://github.com/somaz94/plainbucket/commit/dbb86d683e8b989a7b50d459b8c64269dfcef7d4))
- /readyz probing the storage root, used by the chart's readiness probe ([c501939](https://github.com/somaz94/plainbucket/commit/c5019396c7b0e9f1a4433e2f57962d02fcd55449))
- STS GetCallerIdentity for long-term and temporary keys ([dd98766](https://github.com/somaz94/plainbucket/commit/dd9876614a4983f4b0aa26f01f0be44d0457a9f4))

### Bug Fixes

- keep the tags CreateBucket sends ([a915437](https://github.com/somaz94/plainbucket/commit/a915437ee7d7c1e26b958b02b4c3ca56907048b9))
- keep bucket usage exact when buckets are created or deleted during a measurement ([bb37473](https://github.com/somaz94/plainbucket/commit/bb37473440c599390e9a145c1d7c28521aa3844f))

### Tests

- terraform s3 backend end-to-end with its lock file ([70ad3b0](https://github.com/somaz94/plainbucket/commit/70ad3b0fcf348f6f1c36b4b13af064b98e36fa28))

### Chores

- bump version to v0.8.0 ([cca8fc4](https://github.com/somaz94/plainbucket/commit/cca8fc463a27fd154d49e32a212d8061059eefab))

### Contributors

- somaz

<br/>

## [v0.7.0](https://github.com/somaz94/plainbucket/compare/v0.6.1...v0.7.0) (2026-10-27)

### Features

- temporary credentials through STS AssumeRole and the console ([027d07b](https://github.com/somaz94/plainbucket/commit/027d07b2fc0130f2b1133ee4b47148d16e7a6e2c))
- console upload links that need no key ([ca17bed](https://github.com/somaz94/plainbucket/commit/ca17beda8de7e9c0e34147ac0afc4237cb949022))
- per-key and per-address rate limits for requests and bandwidth ([b32d4bc](https://github.com/somaz94/plainbucket/commit/b32d4bc3f75db0172ea5cf83c25ceb3d957e5847))
- per-prefix lifecycle rules expiring by last use or write time ([deecaa5](https://github.com/somaz94/plainbucket/commit/deecaa5063dd03d2c19f8deb2ca5c9469fd6bd76))
- integrity checks that re-read object data against its recorded digests ([81441ac](https://github.com/somaz94/plainbucket/commit/81441acca54400ab462567e35d8528b418e0578f))
- per-bucket default response headers by key prefix and suffix ([bee6fd8](https://github.com/somaz94/plainbucket/commit/bee6fd8109f299922e31c17b5d50ac9c77fd115a))
- server-wide read-only mode for maintenance ([a40cb3d](https://github.com/somaz94/plainbucket/commit/a40cb3d761855aa3a52964cc6480fa5437d137fc))

### Performance Improvements

- stat only the entries a listing reaches ([9c43d15](https://github.com/somaz94/plainbucket/commit/9c43d156e983a178c1203d361c0a82ec0f94915d))

### Tests

- match the header schema error by header name ([1f3611b](https://github.com/somaz94/plainbucket/commit/1f3611bb9e6fb51ed238772bbfcdfb6b82e59dc4))

### Chores

- bump version to v0.7.0 ([9ab7b07](https://github.com/somaz94/plainbucket/commit/9ab7b072fc081013d0fc6b563443f8cb3b625285))

### Contributors

- somaz

<br/>

## [v0.6.1](https://github.com/somaz94/plainbucket/compare/v0.6.0...v0.6.1) (2026-10-26)

### Features

- chart alert and dashboard panels for failing event notifications ([079f366](https://github.com/somaz94/plainbucket/commit/079f366cdccace1681747eb3e56e229b011c51cc))

### Chores

- bump version to v0.6.1 ([9045c20](https://github.com/somaz94/plainbucket/commit/9045c2040d547a2f517cee6ed8711c85ba3140e1))

### Contributors

- somaz

<br/>

## [v0.6.0](https://github.com/somaz94/plainbucket/compare/v0.5.0...v0.6.0) (2026-10-26)

### Features

- download folders as ZIP files, size folders and add keyboard shortcuts to the console ([5134434](https://github.com/somaz94/plainbucket/commit/513443482f65da9720d60a97279ca69f330c9598))
- post bucket events to signed webhooks ([53d7f50](https://github.com/somaz94/plainbucket/commit/53d7f502a092c030ad20d41dd094ef4f8993c4ae))
- keep deleted objects in a per-bucket trash restorable from the console ([216b12c](https://github.com/somaz94/plainbucket/commit/216b12ca40984d668c61d39f573774ac00dbe514))
- chart PrometheusRule alerts and a Grafana dashboard ([029eded](https://github.com/somaz94/plainbucket/commit/029ededb9f678a86d1c871319b7dfa1046b5f568))
- store object tags with put, get and delete tagging ([ce6ea5e](https://github.com/somaz94/plainbucket/commit/ce6ea5ee208fc0922f2060822e749a1c67c05c40))
- conditional deletes and delimiters in ListMultipartUploads ([cd0edda](https://github.com/somaz94/plainbucket/commit/cd0eddabad54877c24f001ccba102b7c5c0f9d2f))
- refuse writes that would pass a free disk space floor ([a49cbaf](https://github.com/somaz94/plainbucket/commit/a49cbaf6cf90e93e5e7265c826139a7c1b42a7a0))

### Bug Fixes

- stop the console's bucket summary from showing null ([4ce14a1](https://github.com/somaz94/plainbucket/commit/4ce14a10dfc817c64bc9c6841364d1db2dc587d6))
- keep the object d when deleting the folder marker d/ ([42354e1](https://github.com/somaz94/plainbucket/commit/42354e1b1cbfa2ac0c1ce2024bf4ef058b52ff95))

### Tests

- match chart schema errors by key name across Helm versions ([37ead67](https://github.com/somaz94/plainbucket/commit/37ead67606730a342a02be69d0ce4dafc53f4962))

### Chores

- bump version to v0.6.0 ([df24181](https://github.com/somaz94/plainbucket/commit/df2418155a1c18826f7c59de1fe5d8b967c4d03d))

### Contributors

- somaz

<br/>

## [v0.5.0](https://github.com/somaz94/plainbucket/compare/v0.4.0...v0.5.0) (2026-10-23)

### Features

- accept browser POST uploads signed with a SigV4 policy ([39ec016](https://github.com/somaz94/plainbucket/commit/39ec0169d7bd5271e8849269092243bbb684da43))
- reload keys, bucket settings and the TLS certificate live ([f5316d8](https://github.com/somaz94/plainbucket/commit/f5316d8d6e1ff512c08adc261e31636da9c0619a))
- label request metrics and the access log with the S3 operation ([f79fb6e](https://github.com/somaz94/plainbucket/commit/f79fb6ef50ab1a64c4a64b75e68391f67e9316ac))
- page ListBuckets and accept chunked PutObject bodies ([449d716](https://github.com/somaz94/plainbucket/commit/449d7168cce96eaf60eb2323386fe30b79727709))
- add console overwrite guard, idle sign-out, search and attributes ([5993250](https://github.com/somaz94/plainbucket/commit/59932507c7fcbc77b63440e6aa95fca1da8ac83e))

### Chores

- bump version to v0.5.0 ([d01e14b](https://github.com/somaz94/plainbucket/commit/d01e14ba9c1cd372898d1f0883dc3cf7eabcde9e))

### Contributors

- somaz

<br/>

## [v0.4.0](https://github.com/somaz94/plainbucket/compare/v0.3.0...v0.4.0) (2026-10-23)

### Features

- add rename, metadata editing and upload progress to the console ([4c6d5b7](https://github.com/somaz94/plainbucket/commit/4c6d5b75909c84d477066f8b92c8a11f631c5b26))

### Chores

- bump version to v0.4.0 ([deea05b](https://github.com/somaz94/plainbucket/commit/deea05bba33cbc24cf882d8d1e4ccdf56b327958))

### Contributors

- somaz

<br/>

## [v0.3.0](https://github.com/somaz94/plainbucket/compare/v0.2.0...v0.3.0) (2026-10-23)

### Features

- add console previews, filtering, selection, upload cleanup, themes ([b0162a9](https://github.com/somaz94/plainbucket/commit/b0162a9b2c0e24cff5e79c91bdbc661a8d735931))

### Bug Fixes

- sum the console usage total from the tracked bucket usage ([48361a9](https://github.com/somaz94/plainbucket/commit/48361a978d7978d401f428531e6b6ddba4942aa9))

### Chores

- bump version to v0.3.0 ([4d21825](https://github.com/somaz94/plainbucket/commit/4d218257743175566e6a691eb735150f524e364f))

### Contributors

- somaz

<br/>

## [v0.2.0](https://github.com/somaz94/plainbucket/compare/v0.1.0...v0.2.0) (2026-10-23)

### Features

- add a web console that signs S3 requests in the browser ([ab7e7c9](https://github.com/somaz94/plainbucket/commit/ab7e7c9c4fddff30d7fa691492773209140e1d61))
- add ListObjectVersions, GetObjectAttributes, partNumber reads and multipart checksums ([3c1ca88](https://github.com/somaz94/plainbucket/commit/3c1ca88a8c317a15d75a87503078320412148511))

### Bug Fixes

- **helm:** keep the test pod so helm test --logs can read it ([fa81754](https://github.com/somaz94/plainbucket/commit/fa81754ff6dcd590aa1cc0d2bf59b736e787b5c1))

### Builds

- **deps:** bump docker/login-action from 3 to 4 (#3) ([#3](https://github.com/somaz94/plainbucket/pull/3)) ([d0ea7b5](https://github.com/somaz94/plainbucket/commit/d0ea7b55fba6a16c7ae2d7c7403338862d40da24))
- **deps:** bump docker/setup-qemu-action from 3 to 4 (#2) ([#2](https://github.com/somaz94/plainbucket/pull/2)) ([1eb7c81](https://github.com/somaz94/plainbucket/commit/1eb7c813e8048b16c0ea5f52ae7e7c85af6176c4))

### Continuous Integration

- run a pinned ceph/s3-tests subset against a committed pass list ([14871ca](https://github.com/somaz94/plainbucket/commit/14871ca4a10f091136c2f676387b5db798bdcfd1))

### Chores

- bump version to v0.2.0 ([615e924](https://github.com/somaz94/plainbucket/commit/615e924235a28d1147623f7c46cbb05bf2d2f634))

### Contributors

- somaz

<br/>

## [v0.1.0](https://github.com/somaz94/plainbucket/releases/tag/v0.1.0) (2026-10-22)

### Features

- add healthcheck and fsck commands, an access log and a root lock ([28efc16](https://github.com/somaz94/plainbucket/commit/28efc167841ac59479a23860bef24ad3c8e35631))
- per-bucket expiry by last use and size limits ([f885241](https://github.com/somaz94/plainbucket/commit/f885241a73ead67c8c25cfe859c3906375f642cf))
- per-bucket settings with static website hosting and CORS ([4245622](https://github.com/somaz94/plainbucket/commit/4245622b64162af3afe8ccedfcdfea5304d4ee5b))
- **helm:** add Helm chart and wire chart and runner tests into CI ([8d1fea0](https://github.com/somaz94/plainbucket/commit/8d1fea001f4697e392d25b6f38bc68d0f817cc67))
- add scoped access keys, public buckets and virtual-hosted style ([62e75d2](https://github.com/somaz94/plainbucket/commit/62e75d2bcc7fd3ce3df0ae6a5c9077378fa2a171))
- **sigv4:** accept HEAD on GET-presigned URLs (GitLab Runner cache) ([060f645](https://github.com/somaz94/plainbucket/commit/060f645b092138a9a0fd0cd53f423ee432a0a522))
- add Prometheus metrics and cut uploads that stop making progress ([7f3ae75](https://github.com/somaz94/plainbucket/commit/7f3ae7576e7bea96cef9dcc58fb507a4df49ec71))
- add plainbucket, an S3-compatible server storing plain files ([8d99523](https://github.com/somaz94/plainbucket/commit/8d9952379a96d47e588c062170f609088a0a8b42))

### Bug Fixes

- redact presigned signatures in the access log and harden bucket limits ([3244f35](https://github.com/somaz94/plainbucket/commit/3244f35182529f25761343a80483dc1918f2385e))
- support server-side copy of large objects with UploadPartCopy ([4f0c870](https://github.com/somaz94/plainbucket/commit/4f0c8707073ead50ade7ee0190f5957d009fb5ed))
- **docker:** create /data owned by the runtime user ([1e315f4](https://github.com/somaz94/plainbucket/commit/1e315f46f3c8d2e2747de14292b6479650cc01ea))

### Documentation

- document metrics, tested clients and the container user ([90c5fe0](https://github.com/somaz94/plainbucket/commit/90c5fe090efdc123e4f960c609e9901f95233145))

### Tests

- **helm:** match schema errors by property name across helm versions ([acfbd85](https://github.com/somaz94/plainbucket/commit/acfbd85fc716347ae4b8adbeeb3ac81c146e4310))
- add gitlab-runner cache helper end-to-end script ([24f9f37](https://github.com/somaz94/plainbucket/commit/24f9f371c7a51e46f4905b765111578a2823ff71))
- add rclone end-to-end script and run it in CI ([38088b5](https://github.com/somaz94/plainbucket/commit/38088b593281b5e2e601b4d54987e134ae5bf698))

### Builds

- **deps:** bump distroless/static-debian13 from `e2e927e` to `d620678` (#1) ([#1](https://github.com/somaz94/plainbucket/pull/1)) ([05cceae](https://github.com/somaz94/plainbucket/commit/05cceaefe7322ce6472bab79c2c7cf9dea7f2215))

### Continuous Integration

- install a pinned rclone release for the end-to-end test ([db9c234](https://github.com/somaz94/plainbucket/commit/db9c23428747421cae17367e96fc071858c0055d))

### Contributors

- somaz

<br/>

