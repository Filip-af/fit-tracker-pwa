# LiftLog — offline workout PWA

## Run locally
Serve this folder over HTTP (service workers do not work from `file://`). For example:

```bash
python -m http.server 8000
```

Open `http://localhost:8000`.

## Publish to GitHub Pages
1. Create a GitHub repository.
2. Upload all files from this folder to the repository root.
3. Open **Settings → Pages**.
4. Select **Deploy from a branch**, choose `main` and `/ (root)`.
5. Open the published HTTPS URL on Android Chrome and choose **Install app** / **Add to Home screen**.

If publishing under a repository path (for example `username.github.io/liftlog/`), the relative asset paths already support it.

## Data and backup
- Workout data is stored in IndexedDB on the device, with a localStorage fallback/mirror.
- Use **Dane → Eksportuj dane** regularly to download a JSON backup.
- Importing a backup replaces current local data.
- Clearing browser/site data or uninstalling may remove local progress.

## Included
- 100 built-in exercises across muscle groups + custom exercises.
- A/B/C rotating full-body plans.
- Set-by-set weight and reps logging.
- Session history and total volume estimate.
- JSON backup/restore.
- Offline cache after first online load.

## Notes
The built-in library contains 100 exercises. Existing installations automatically add the new built-in exercises on next load while preserving custom exercises and workout history. Exercise loads in sample plans are blank; enter actual working weights. The app does not provide medical advice or automatically determine safe exercise selection.
