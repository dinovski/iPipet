iPipet visual refresh patch

Copy the contents of this folder into the root of your existing iPipet repository, replacing files with the same paths.

Included:
- templates/splash.html: refreshed landing page at /
- templates/home.html: refreshed tool page at /home, retaining the existing /create form field names and restoring the original resource links
- static/img/*.webp: landing photo and 8 x 12 / 96-well plate artwork
- app.py: disables Flask debug mode; existing routes and upload handling are otherwise retained
- Dockerfile and fly.toml: Gunicorn is invoked from /app/.venv; persistent volume remains mounted at /app/uploads
- DEPLOY_FLY.md: deployment instructions, including how to seed/restore the three shared demo designs on the persistent Fly volume

Important storage note:
The demo CSV/JSON pairs are tracked in the repository's uploads/ directory, but the Fly volume mounted at /app/uploads is separate from the image and is not automatically populated by deployment. The shared demo IDs require both files for each design. Follow the Persistent uploads and shared demo designs section in DEPLOY_FLY.md to check and upload the six files. Do not recreate or detach the volume to address missing demo files.

After copying, inspect `git diff` before committing. The bundle has been checked for plain HTML href values (not Markdown-wrapped URLs), and the /create form action and existing field names are retained. Do not remove the uploads volume or its contents.

Recommended integration from the repository root:
1. Copy the bundle contents into the repository root.
2. Review `git diff --check` and `git diff`.
3. Stage only the intended changed files; do not stage runtime uploads or unrelated local files.
4. Commit, push `master`, and deploy the existing Fly app with `fly deploy -a ipipet`.
