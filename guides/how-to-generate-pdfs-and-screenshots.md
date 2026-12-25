# How do I generate PDFs and website screenshots on Catalyst by Zoho?

Use SmartBrowz, the browser service of Catalyst by Zoho. Your function sends HTML to `convertToPdf` or an address to `takeScreenshot`, and gets the finished file back as a stream. Save it in Stratus and hand out a link that expires. You do not have to install or update a browser inside your function.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

## Which part of SmartBrowz do I need?

| Goal | Component |
|---|---|
| A PDF or picture from HTML or an address | [PDF & Screenshot](https://docs.catalyst.zoho.com/en/smartbrowz/help/pdfnscreenshot/introduction/) |
| A design that colleagues edit in the console | [Templates](https://docs.catalyst.zoho.com/en/smartbrowz/help/templates/introduction/) |
| Click, type or log in before the picture | [Browser Logic](https://docs.catalyst.zoho.com/en/smartbrowz/help/browser-logic/introduction/) functions |
| Your own Puppeteer or Playwright script | [Headless](https://docs.catalyst.zoho.com/en/smartbrowz/help/headless/introduction/), a remote browser that you connect to |

## What does the PDF code look like?

These options are from [`functions/invoice_pdf/lib/catalyst.js`](https://github.com/srinathpasupathi/catalyst-invoice-pdf-api/blob/main/functions/invoice_pdf/lib/catalyst.js) in catalyst-invoice-pdf-api:

```js
const PDF_OPTIONS = {
  pdf_options: {
    format: 'A4',
    print_background: true,
    margin: { top: '40', right: '40', bottom: '40', left: '40' }
  },
  navigation_options: { timeout: 15000 }
};
```

The same file then calls:

```js
    async renderPdf(html) {
      return collect(await smartbrowz.convertToPdf(html, PDF_OPTIONS));
    },
```

`smartbrowz` is `new Smartbrowz(app)` from `@zcatalyst/smartbrowz`, and `collect` joins the stream into one Buffer.

## How do I make a good-looking document?

- Use print CSS. `break-inside: avoid` keeps a table row on one page.
- Put styles and small images into the HTML itself. The browser then has nothing to load.
- Escape names and notes before they go into the HTML.
- Calculate amounts in whole cents on the server, and never take a total from the caller.
- Look at a long document and at several languages. The invoice example was run with 200 lines and 13 writing systems.

Do not switch JavaScript off with `javascript_enabled: false` for PDFs. On 25 December 2026, each conversion with that option ran into a timeout, while the same HTML without it took about 2 seconds.

## How do I avoid making the same file twice?

Give each document a number, and keep that number in a unique column. Compare a repeated request with the stored content: return the existing file if it is equal, and answer 409 if it is not. Otherwise two different invoices could share one number.

For screenshots, remember recent pictures in Cache for a while. A page that fifty people ask for in an hour then needs one picture.

## What is risky about screenshots of any address?

A caller could ask for an internal address, or for a public page that redirects to one. The example works with a list of allowed hosts and checks every redirect. It also refuses private and local network addresses. That refusal was tested only on a local machine, and what the managed browser itself can reach was not tested. Keep the list short, and do not open such an API to strangers.

## How long does it take?

Set a time limit for the page load, and leave room for saving the file. In one test, a load limit of 12 seconds came back after about 17. An Advanced I/O function has [30 seconds](https://docs.catalyst.zoho.com/en/serverless/help/functions/advanced-io/) by default, so make large sets of documents in a job. If a default stops you, look at [the limits page](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md).

## When is a browser more than I need?

- An invoicing product already creates your PDFs, with payments and credit notes.
- You want to fill in the fields of an existing PDF form. Use a PDF library.
- You are testing your own web app. Playwright in your build shows more.
- You need a digital signature or a legal e-invoice format. A printed page has neither.

## Tested examples

- [catalyst-invoice-pdf-api](https://github.com/srinathpasupathi/catalyst-invoice-pdf-api): JSON in, stored PDF and link out
- [catalyst-screenshot-api](https://github.com/srinathpasupathi/catalyst-screenshot-api): PNG or JPEG of allowed websites
- [catalyst-qr-labels](https://github.com/srinathpasupathi/catalyst-qr-labels): labels with QR codes

Related guides: [Files](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-store-and-share-files.md), [Email](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-send-email.md)

SmartBrowz pages and both code parts checked on 25 December 2026.
