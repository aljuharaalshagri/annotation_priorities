# Annotation priorities

A self-contained HTML page for arranging annotation objects by priority. The starting list has English names and Arabic descriptions. One shared list is saved in `priorities.json` in [annotation_priorities](https://github.com/aljuharaalshagri/annotation_priorities).

## Upload and publish

1. Upload both `index.html` and `priorities.json` to the repository root on the `main` branch. Commit the files together. The page needs `priorities.json` to load before it can save changes.
2. If GitHub Pages is not enabled, open the repository's `Settings`, then `Pages`. Under `Build and deployment`, choose `Deploy from a branch`, select `main` and `/(root)`, then save. See [GitHub's publishing instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
3. After deployment completes, open [the page](https://aljuharaalshagri.github.io/annotation_priorities/). JavaScript must be enabled. Shared loading and saving need an internet connection.

The HTML contains its own styles and scripts. There is no package installation or build command.

## Arrange and export

- Drag a row from its name, number, or empty space. On a touch screen, hold briefly to drag, or swipe to scroll. Up/Down buttons and keyboard controls are also available.
- Click an order number, enter the destination position, and press Enter. Positions count every row, including unchecked objects.
- Use `Include` to choose objects for export. `Export .txt` downloads selected names in priority order, one name per line. Arabic descriptions and order numbers are not added to the text file.
- Add objects, click a name to edit it, remove rows, or use `Paste a list`. `Undo`, select/deselect all, and restoring the starting examples remain available.

## Save the shared list

The page loads the saved list when it opens. After editing, press `Save to GitHub` to save the order, names, Arabic descriptions, and inclusion choices. Saving is explicit. Unsaved changes exist only in the open page.

Use `Load latest` to get another person's saved changes. Changes do not appear live in other open pages. A successful save creates a commit in the repository.

If someone saves a newer version first, the page keeps your draft and stops the conflicting save. Use `Download draft` to keep a JSON copy, then load the latest version and reapply your changes. Draft JSON is a backup; the page has no JSON import button. If a save result is uncertain, use `Check save status` before trying again.

## Editor access

Everyone can read the public list. Saving requires your own GitHub account with repository write access and a suitable token.

For the repository owner, create a fine-grained personal access token restricted to `annotation_priorities`, allow `Contents: Read and write`, and choose an expiration date. Enter it through `Connect to edit` or the save dialog. The page keeps the token in memory only and clears it when you disconnect or leave the page. Never put a token in either uploaded file or share the owner's token.

GitHub currently requires classic tokens for collaborators writing to repositories owned by another personal account. The `public_repo` scope covers public repositories more broadly than this one repository. Read [GitHub's token limitations](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#fine-grained-personal-access-tokens-limitations) and [scope guidance](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/scopes-for-oauth-apps#available-scopes). Repository rules can also block a save.

Shared saving uses the [GitHub Contents API](https://docs.github.com/en/rest/repos/contents), version `2026-03-10`.

## بداية سريعة

اسحب العنصر لتغيير أولويته، أو اضغط على رقمه واكتب الموضع الجديد. فعّل `Include` للعناصر المطلوبة في ملف النص، ثم اضغط `Export .txt` لتنزيل أسمائها مرتبة.

لحفظ التعديل للجميع، اضغط `Save to GitHub` باستخدام رمز حساب لديه صلاحية تعديل المستودع. بقية المستخدمين يضغطون `Load latest` لعرض النسخة المحفوظة. احفظ قبل إغلاق الصفحة، أو نزّل مسودتك من `Download draft`.
