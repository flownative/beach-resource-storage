# Beach Resource Storage for Flow and Neos

This package configures the storage of persistent resources (assets) for Flow and Neos applications running on
[Flownative Beach](https://www.flownative.com/beach). It installs the required storage adaptors and provides the
resource configuration for the `Production/Beach` context.

The storage provider is selected by the Beach platform through environment variables. Your project does not need to
know whether resources are stored in Google Cloud Storage or an S3-compatible object storage, and future changes of
the provider only require an update of this package.

## Requirements

Flow 8.3 or 9, PHP 8.3 or later.

## Installation

If your project requires a storage adaptor directly, remove it:

```bash
composer remove flownative/google-cloudstorage
```

Then install this package:

```bash
composer require flownative/beach-resource-storage
```

Remove any resource configuration for the `persistent` collection (storages, targets and collections) from
`Configuration/Production/Beach/Instance/Settings.yaml` or other context configuration of your project. Such
configuration would override the settings of this package.

## Environment variables

These variables are set by the Beach platform:

| Variable                                             | Description                                                                          |
|------------------------------------------------------|--------------------------------------------------------------------------------------|
| `BEACH_RESOURCE_STORAGE_CLASS`                       | `Flownative\Google\CloudStorage\GcsStorage` or `Flownative\Aws\S3\S3Storage`         |
| `BEACH_RESOURCE_TARGET_CLASS`                        | `Flownative\Google\CloudStorage\GcsTarget` or `Flownative\Aws\S3\S3Target`           |
| `BEACH_RESOURCE_STORAGE_BUCKET`                      | Name of the bucket used as storage                                                   |
| `BEACH_RESOURCE_TARGET_BUCKET`                       | Name of the bucket used as target, usually the same as the storage bucket            |
| `BEACH_PERSISTENT_RESOURCES_BASE_HOST`               | Host part of the public base URI of persistent resources                             |
| `BEACH_PERSISTENT_RESOURCES_BASE_PATH`               | Path part of the public base URI of persistent resources                             |
| `BEACH_RESOURCE_STORAGE_S3_ENDPOINT`                 | S3 only: endpoint of the S3-compatible API                                           |
| `BEACH_RESOURCE_STORAGE_S3_REGION`                   | S3 only: region                                                                      |
| `BEACH_RESOURCE_STORAGE_S3_ACCESS_KEY_ID`            | S3 only: access key id                                                               |
| `BEACH_RESOURCE_STORAGE_S3_SECRET_ACCESS_KEY`        | S3 only: secret access key                                                           |
| `BEACH_RESOURCE_STORAGE_S3_USE_PATH_STYLE_ENDPOINT`  | S3 only: `true` to use path-style requests (`https://endpoint/bucket/key`)           |
| `BEACH_RESOURCE_STORAGE_S3_ACL`                      | S3 only: object ACL, usually `public-read`; empty if the bucket policy grants access |

Both providers use the same object names (the SHA1 of the resource, without key prefix) and the same public URI
format (`{baseUri}{sha1}/{filename}`). Therefore switching the provider only requires copying the bucket contents
and changing the environment variables; the database does not need to be touched.

## Checking the configuration

```bash
./flow configuration:show --path Neos.Flow.resource
./flow s3:connect --bucket $BEACH_RESOURCE_STORAGE_BUCKET  # S3 only
./flow gcs:connect $BEACH_RESOURCE_STORAGE_BUCKET          # GCS only
```
