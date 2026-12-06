# Juniper & Grain — Static Website on Amazon S3

**Live website:** [Open Juniper & Grain](http://juniper-grain-falguni-2026.s3-website-ap-southeast-2.amazonaws.com)

## About

A responsive sample website for a fictional neighborhood café. It includes a homepage, menu, café story, location and hours, and a custom 404 page.

## Built with

- HTML
- CSS
- JavaScript
- Amazon S3 static website hosting

## AWS setup

- **S3 bucket:** `juniper-grain-falguni-2026`
- **Region:** Asia Pacific (Sydney), `ap-southeast-2`
- **Index document:** `index.html`
- **Error document:** `404.html`
- **Access:** Public read access for website objects

The S3 website endpoint uses HTTP. CloudFront and HTTPS are not configured for this project.

## Skills practiced

- Uploading website files to an S3 bucket
- Enabling static website hosting
- Setting index and error documents
- Applying a read-only bucket policy
- Testing the live website and custom 404 page

## Project screenshots

### S3 files

![Website files in the S3 bucket](screenshots/01-s3-objects.png)

### Static website hosting

![S3 static website hosting settings](screenshots/02-s3-hosting-settings.png)

### Bucket policy

![Public read-only bucket policy](screenshots/03-s3-bucket-policy.png)

### Live website

![Live website with its S3 address](screenshots/05-live-website-link.png)

### Custom 404 page

![Custom 404 page](screenshots/06-custom-404.png)


## Author

Falguni Rathod 