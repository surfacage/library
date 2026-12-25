# library

A private app for tracking books, in a single file, `index.html`. Each book can have an author, series, status, rating, page count, dates, tags and notes. Books show in a list you can search, sort and filter by status.

Everything is saved in the owner's OneDrive, in the `Books` sheet of `Code/Library/library.xlsx`. The app creates the folder and workbook on first sign-in. Rows can be edited in Excel, and columns you add are kept. Other sheets, formulas and custom formatting are not kept when the app saves, so put those in a different workbook.

## Setup

1. Host `index.html` on GitHub Pages: Settings > Pages > Deploy from a branch > `main`, `/ (root)`.
2. In the Azure portal, open the app registration and, under Authentication, add `https://surfacage.github.io/library/` (with the final slash) as a **Single-page application** redirect.
3. Make sure the registration accepts personal Microsoft accounts, which is the only kind the app signs in.
4. Open the page, sign in and allow access to your files.

## Add from a photo (optional)

Photograph a cover, a spine or a whole shelf, and Claude lists the books for you to check and save.

1. In the [Claude Console](https://platform.claude.com), create a workspace for this app, set a low monthly spend limit, and create an API key inside it.
2. In the app, choose **Add from photo** and paste the key. Do this once in each browser. If Dream Pantry already has a key in the same browser, the app offers to use that one.

The key is kept in that browser's local storage and sent only to Anthropic. **Never commit it to this repo.** Photos are scaled down, sent to the Claude API to be read, and not saved in OneDrive. The model is set by `CLAUDE_MODEL`. If it declines a photo, the request falls back to another Claude model.

## Settings

- `clientId`: the application ID. It is a public identifier, not a secret.
- `owner`: a one-way code for the only account that may sign in, so that no email address appears in public code. It depends on `clientId`, so changing one means changing both. Empty lets anyone in, each with their own OneDrive.
- `FOLDER`, `BOOK`, `SHEET`: where the workbook is kept.

The lock runs in the browser, so it keeps other people out of this page rather than protecting the data. The data is protected by the Microsoft sign-in: the app only ever reaches the OneDrive of whoever signed in.

Includes [JSZip](https://stuk.github.io/jszip/) 3.10.1, used under the MIT license.
