# How do I store and share files on Catalyst by Zoho?

Store files on Catalyst by Zoho in Stratus, its object storage, and keep a row about each file in Data Store. For uploads and downloads, let a function check the user and create a presigned URL that expires. The browser then sends or loads the file directly from the bucket, so large files do not pass through your function.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

## What goes where?

| Data | Place |
|---|---|
| The file itself | A [Stratus](https://docs.catalyst.zoho.com/en/cloud-scale/help/stratus/introduction/) bucket |
| Name, owner, expiry, number of downloads | A [Data Store](https://docs.catalyst.zoho.com/en/cloud-scale/help/data-store/introduction/) table |
| Temporary files during a request | Memory or the local disk, never as the only copy |

Choose the **Authenticated** [permission template](https://docs.catalyst.zoho.com/en/cloud-scale/help/stratus/stratus-permissions/) for private files. With **Public**, anybody on the internet can read an object whose address they know. The Authenticated template lets every signed-in user of your app read all objects, so edit that rule if users must not see each other's files.

## How do I create a presigned URL?

From [`functions/file_share/lib/store.js`](https://github.com/srinathpasupathi/catalyst-file-share/blob/main/functions/file_share/lib/store.js) in catalyst-file-share:

```js
    // The SDK wants the expiry as text.
    signUpload: async (key, seconds) => (await bucket.generatePreSignedUrl(key, 'PUT', { expiryIn: String(seconds) })).signature,
    signDownload: async (key, seconds) => (await bucket.generatePreSignedUrl(key, 'GET', { expiryIn: String(seconds) })).signature,
```

`bucket` is `new Stratus(app).bucket(config.bucket)`, and the app needs admin scope. The parameter table in the [SDK documentation](https://docs.catalyst.zoho.com/en/sdk/javascript/v1/cloudscale/stratus/upload-object/) calls the option `expiry`. The package that was tested, `@zcatalyst/stratus` 1.1.1, reads `expiryIn`.

## How do I accept uploads safely?

1. Check the user, the file type and the announced size. Then create the upload URL with a random object name.
2. After the upload, look at what was really stored. A person with the URL can send another file than announced.
3. Take the size from the object listing. In a live test, `getDetails()` gave a wrong size for files that compress well.
4. Move the file to a new name before you accept it. The upload URL keeps working until it expires, and could replace the file after your check.
5. For uploads from a page, add its address with the method `PUT` under [Bucket CORS](https://docs.catalyst.zoho.com/en/cloud-scale/help/stratus/stratus-config/bucket-cors/).

The upload by script was tested live. The upload from a browser with this CORS setting was not, so try that step early.

## How do I make a share link that expires?

Do not send the presigned URL itself to people. Give them a link to your own page with a random token, and store only the hash of that token. When somebody opens it, the function checks the expiry date and the download count, and then creates a presigned URL that lives for a short time, such as one minute.

Anyone who has the presigned URL can use it until it expires. You can withdraw your own link at any moment, but not a URL that is already out.

## What surprises people?

- Deleting takes a moment. In the live test, some objects could still be read 12 seconds after the delete call.
- The first bucket of a project has to be created in the console.
- Objects in a bucket with versioning [cannot be renamed](https://docs.catalyst.zoho.com/en/sdk/javascript/v1/cloudscale/stratus/rename-move/).
- The documentation gives presigned URLs a default lifetime of 3,600 seconds. Set a shorter one yourself.

If the size or number of files worries you, tell support what you plan. This page shows [what to write](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md).

## When is Stratus more than I need?

- People need folders, previews, comments and shared editing. That is a finished product such as Zoho WorkDrive, not a bucket.
- The files are part of your site, such as a logo. Put them into the front-end project.
- You store short text. A Text column is easier to search.

## Tested examples

- [catalyst-file-share](https://github.com/srinathpasupathi/catalyst-file-share): links with an expiry date, a download limit and a password
- [catalyst-image-resizer](https://github.com/srinathpasupathi/catalyst-image-resizer): private originals, served in a fixed list of sizes
- [catalyst-invoice-pdf-api](https://github.com/srinathpasupathi/catalyst-invoice-pdf-api): PDFs that are made, stored and linked
- [catalyst-document-archive](https://github.com/srinathpasupathi/catalyst-document-archive): scans that you can find by their text
- [catalyst-job-applications](https://github.com/srinathpasupathi/catalyst-job-applications): PDF CVs that only staff can download

Related guides: [PDFs and screenshots](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-generate-pdfs-and-screenshots.md), [CSV and Excel](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-import-and-export-csv-and-excel.md), [Login and roles](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-add-login-and-roles.md)

Stratus pages and the SDK option checked on 25 December 2026.
