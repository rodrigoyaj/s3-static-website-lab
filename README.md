# Create a Static Website with Amazon S3 Lab

This document describes the most relevant steps and observations made while completing this Lab.

---

## Overview

The objective was to configure a storage bucket to host a static website accessible through a public website endpoint.

A general purpose bucket named `mynew-website-57842` was created, where `57842` represents a zip code. The bucket was deployed in the **N. Virginia** region, while the remaining settings were left with default values.

![Bucket Creation](evidence/new_bucket.png)

---

## Static Website Configuration

The bucket was then configured for static website hosting.

Two documents were defined:

- `index.html` as the default entry point.
- `error.html` as the error document returned when a requested resource does not exist.

![Static Website Configuration](evidence/static_config.png)

---

## Public Access Configuration

To allow public access to the hosted content, public access restrictions were adjusted at the bucket level.

![Public Access Settings](evidence/unblock_access.png)

---

## Bucket Policy

After enabling public access to the bucket, a bucket policy was required to grant read access to the objects stored in the bucket.

![Bucket Policy](evidence/bucket_policy.png)

---
## Website Files

The website content is composed of two HTML documents:

- [index.html](website/index.html) — main page served as the default document
- [error.html](website/error.html) — custom error page returned for missing resources

---
## Uploading Website Files

The static website files were uploaded to the bucket:

- `index.html`
- `error.html`

![Uploaded Files](evidence/files.png)

---

## Website Validation

The website was accessed using the bucket website endpoint.

![Website Running](evidence/welcome.png)

---

## Error Handling Validation

When requesting a resource that does not exist, the configured error page is returned.

![Error Page](evidence/error.png)

---

## Result

At the end of the exercise, a functional static website was successfully deployed and made publicly accessible.