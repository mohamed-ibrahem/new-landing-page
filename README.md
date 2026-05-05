# GA4 and k6 PDF Download Test

This is a static landing page with a PDF download button, GA4 event tracking, and a k6 script for load testing.

## Run Locally

Start a local static server:

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000` in a browser.

## Configure GA4

The page currently uses GA4 Measurement ID `G-WQPJF460RJ`. Replace it in `index.html` if you need a different property.

GA4 only counts browser visits that execute JavaScript. A k6 test will not appear as GA4 visits because k6 fetches HTTP responses but does not run the `gtag` script.

For local browser testing, start the server and visit `http://localhost:8000`. Do not open `index.html` directly with a `file://` URL.

Check GA4 in **Reports > Realtime** or **Admin > DebugView** while the page is open. Standard reports can take several hours to update.

If visits still do not appear, check these common blockers:

- Browser ad blocker or privacy extension blocking `googletagmanager.com` or `google-analytics.com`
- Browser tracking protection blocking analytics requests
- Wrong GA4 Measurement ID or wrong GA4 property selected
- Cookie consent mode or tag settings blocking analytics collection
- Testing only with k6 instead of opening the page in a browser

The download button sends this event:

```js
gtag('event', 'file_download', {
  file_name: 'sample-report.pdf',
  file_extension: 'pdf',
  link_url: 'http://localhost:8000/sample-report.pdf',
});
```

## Run k6

With the local server running:

```sh
k6 run load-test.js
```

Against a deployed URL:

```sh
BASE_URL=https://your-domain.example k6 run load-test.js
```
