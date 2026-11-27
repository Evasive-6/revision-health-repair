-Post-recovery verification and limits: 1000

+Root cause and local proof:
[1] Startup: Dockerfile CMD ran 'python missing.py', a file not in the image (only app.py is copied); parcelstatus:broken exit with code 2 and logged "python: can't open file '/app/missing.py': [Errno 2] No such file or directory".

Fixed CMD to ['python', 'app.py'].

[2] Health: HEALTHCHECK requested /ready. A route app.py does not serve, so the probe got HTTP 404 and the container became unhealthy while curl /health returned HTTP 200 ({"status": "ok"}).

Fixed only the URL path to /health (interval 2s, timeout 2s, start-period 2s, retries 2 unchanged); parcelstatus:fixed reached healthy with FailingStreak 0, ExitCode 0, probe entries and curl /health HTTP 200.

Warning image identity: docker inspect --format '{{.Image}}' ... = sha256:... ; docker image inspect --format '{{.Id}}' ... ; the healthy container runs the fixed build (not parcelstatus:broken sha256:... or parcelstatus:startup sha256:...).

These are local tags only, not deployed Cloud Run revisions.

+Cloud Run revision and log investigation:
Proposed only (not executed): for service parcelstatus in us-central1, inspect candidate parcelstatus-0002-bad with:

gcloud run revisions describe parcelstatus-0002-bad --region=us-central1

to confirm it is not Ready, then read revi... skipping...