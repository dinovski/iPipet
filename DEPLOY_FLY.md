# Deploying iPipet to Fly.io

These instructions assume the Fly app is named `ipipet`, the repository is `https://github.com/dinovski/iPipet`, and the Fly Volume is mounted at `/app/uploads` (as configured in `fly.toml`).

## Persistent uploads and shared demo designs

The app stores uploaded designs as paired files under `uploads/`: one `<id>.csv` and one `<id>.json`. On Fly.io, the persistent volume mounted at `/app/uploads` is the authoritative runtime storage location. The directory in the application image or Git checkout is not automatically copied onto a newly created or empty volume. A deploy does not seed the volume.

The built-in shared-design list references these three demo IDs, so **all six files must exist on the mounted volume** for the demos to load and their downloads to work:

| Demo ID | CSV file | JSON file |
| --- | --- | --- |
| `demolnk1` | `uploads/demolnk1.csv` | `uploads/demolnk1.json` |
| `demolnk8` | `uploads/demolnk8.csv` | `uploads/demolnk8.json` |
| `384demo1` | `uploads/384demo1.csv` | `uploads/384demo1.json` |

### Check the mounted volume

```bash
fly ssh console -a ipipet -C "ls -lah /app/uploads"
```

### Seed or restore the demo files

Run these commands from the root of the local repository, where the six original files exist in `uploads/`:

```bash
fly ssh sftp put uploads/demolnk1.csv /app/uploads/demolnk1.csv -a ipipet
fly ssh sftp put uploads/demolnk1.json /app/uploads/demolnk1.json -a ipipet
fly ssh sftp put uploads/demolnk8.csv /app/uploads/demolnk8.csv -a ipipet
fly ssh sftp put uploads/demolnk8.json /app/uploads/demolnk8.json -a ipipet
fly ssh sftp put uploads/384demo1.csv /app/uploads/384demo1.csv -a ipipet
fly ssh sftp put uploads/384demo1.json /app/uploads/384demo1.json -a ipipet
```

Verify that all six files are present:

```bash
fly ssh console -a ipipet -C "ls -lah /app/uploads"
```

Then test the shared demos in the browser, including a CSV download such as `https://ipipet.fly.dev/csvdownload/demolnk1`. The download route checks for both the CSV and JSON files, so uploading only the CSV is insufficient.

**Do not delete, recreate, or detach the volume to fix missing demo files.** Upload the missing files to the existing mounted volume. Preserve user-uploaded designs and back up the volume before any storage or machine changes. The six demo files are tracked in the repository's `uploads/` directory and can be used as the canonical seed copies.

## 1. Review and test locally

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt

# Start the app using the same production server as the container:
gunicorn --bind 0.0.0.0:8080 --workers 2 --timeout 120 app:app
```

Check `/`, `/home`, `/usage`, `/community`, and a demo at `/show/demolnk1`. On `/home`, upload a small valid CSV and confirm the redirect to `/show/<id>`, the visual workflow at `/run/<id>`, and the data response at `/data/<id>`.

## 2. Commit and push the changes

From the repository root:

```bash
git status
git add app.py Dockerfile .gitignore templates/splash.html templates/home.html \
  static/img/splash_screen_scaled_900.webp \
  static/img/ipipet-96-well-plate-4x.webp DEPLOY_FLY.md
git commit -m "Refresh iPipet landing and tool pages"
git push origin <your-branch>
```

Replace `<your-branch>` with the branch you intend to deploy (often `main`). If you work on a feature branch, merge it into the deployment branch first.

## 3. Deploy to Fly.io

```bash
fly auth login
fly status -a ipipet
fly deploy -a ipipet
```

The Dockerfile starts Gunicorn on `0.0.0.0:8080`, matching `internal_port = 8080` in `fly.toml`. The deploy command builds and releases the image; no separate `fly launch` is needed for an existing app.

## 4. Verify the live release

```bash
fly status -a ipipet
fly logs -a ipipet
```

Then open `https://ipipet.fly.dev/` and `https://ipipet.fly.dev/home`. Test a demo, upload a small CSV, and check the resulting `/show/<id>` and `/run/<id>` workflow. Also check the browser console for missing static assets.

If the release fails, inspect `fly logs -a ipipet` and roll back using the previous known-good image/release in the Fly dashboard or Fly release tooling. Do not delete the previous working release until the new one has been verified.
