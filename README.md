# LowCloud – Google OAuth and Flask-Login

This project adds Google login to the LowCloud website. The client uses **OAuth 2.0 / OpenID Connect** to sign users in with their Google account and **Flask-Login** to manage the login session. Each user's Google ID (`current_user.id`) is sent to the server with every request, and the server keeps each user's files in their own folder, so users can only list and download their own files.

Docker and nginx are not used for this assignment. Both Flask apps run directly in VS Code with an ad-hoc HTTPS certificate.

```
Browser ──HTTPS──▶ client.py :444 ──redirect──▶ Google login
                        │  ◀──── /login/callback (code → token → user info)
                        │
                        │  HTTPS, with userid
                        ▼
                  server.py :443 ──▶ instance/uploads/<userid>/<file>
```

## Files

| File | Folder | Purpose |
|---|---|---|
| `client.py` | client | Flask client with Google login, logout and per-user upload/download |
| `server.py` | server | Flask server that stores and lists files per user |
| `db.py` | client | SQLite database helpers (from the Real Python guide, `click` lines commented out) |
| `user.py` | client | `User` class used by Flask-Login |
| `schema.sql` | client | Creates the `user` table |
| `client_OAUTH_requirements.txt` | client | Python libraries for the client |
| `server_OAUTH_requirements.txt` | server | Python libraries for the server |

## Setup (Windows / PowerShell)

The pinned library versions need **Python 3.12**. Newer versions try to build `cffi` from source and fail.

```powershell
# Install Python 3.12 if needed
winget install Python.Python.3.12

# Server folder
py -3.12 -m venv .venv
.\.venv\Scripts\pip install --no-cache-dir -r server_OAUTH_requirements.txt

# Client folder
py -3.12 -m venv .venv
.\.venv\Scripts\pip install --no-cache-dir -r client_OAUTH_requirements.txt
```

## Running

**Terminal 1 – server** (in the server folder):

```powershell
.\.venv\Scripts\python.exe -m flask --app server.py run --port 443 --cert=adhoc
```

**Terminal 2 – client** (in the client folder). The environment variables only last for that terminal session:

```powershell
$env:GOOGLE_CLIENT_ID="<client id from the assignment>"
$env:GOOGLE_CLIENT_SECRET="<client secret from the assignment>"
$env:SECRET_KEY="<any long random text>"
.\.venv\Scripts\python.exe -m flask --app client.py run --port 444 --cert=adhoc
```

Then open **https://localhost:444** and accept the certificate warning.

## Changes to client.py

| Task | Change |
|---|---|
| 4 | Imports for `flask_login`, `oauthlib.oauth2.WebApplicationClient`, `db` and `user` |
| 5 | Reads `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` and sets `GOOGLE_DISCOVERY_URL` |
| 6 | Sets `app.secret_key` from `SECRET_KEY`, creates the `LoginManager`, initializes the database and OAuth client, and adds the `user_loader` |
| 7 | `/` redirects to `/login` if `current_user.is_authenticated` is false |
| 8 | `/login` sends the user to Google's login page |
| 9 | `/login/callback` exchanges Google's code for a token, gets the user's profile, saves the user in the database and calls `login_user()` |
| 10 | `/download/<userid>/<filename>` checks that the logged-in user matches `userid` and serves the file from `DOWNLOAD_PATH/<userid>` |
| 11 | Upload sends `userid` with the file: `requests.post(url + '/files', files=files, data={'userid': current_user.id}, verify=False)` |
| 12 | Download gets `<server>/getfile/<userid>/<filename>`, saves it in `DOWNLOAD_PATH/<userid>` and redirects with the userid |
| 13 | Refresh list sends `{'userid': current_user.id}` as JSON to `/list` |
| 14 | `get_google_provider_cfg()` reads Google's discovery document |
| 15 | `submitlogout = SubmitField('Logout')` added to `CommsForm` |
| 16 | `/logout` calls `logout_user()` |

Key snippet – the login check on `/` (Task 7):

```python
@app.route('/', methods=['GET', 'POST'])
def index():
    if not current_user.is_authenticated:
        return redirect(url_for('login'))
    ...
```

Key snippet – the per-user download page (Task 10):

```python
@app.route('/download/<userid>/<filename>')
def dispfilename(userid, filename):
    if not current_user.is_authenticated or current_user.id != userid:
        abort(403)
    user_dir = os.path.join(app.config['DOWNLOAD_PATH'], userid)
    return send_from_directory(user_dir, filename)
```

## Changes to server.py

| Task | Change |
|---|---|
| 17 | `/files` reads `userid` from the form and saves the file in `UPLOAD_PATH/<userid>` |
| 18 | `/list` reads `userid` from the JSON and lists only `UPLOAD_PATH/<userid>` |
| 19 | `/getfile/<userid>/<arg1>` serves the file from `UPLOAD_PATH/<userid>` |

```python
@app.route("/files", methods=['POST'])
def files_post():
    uploaded_file = request.files['file']
    userid = secure_filename(request.form['userid'])
    user_dir = os.path.join(app.config['UPLOAD_PATH'], userid)
    os.makedirs(user_dir, exist_ok=True)
    uploaded_file.save(os.path.join(user_dir, secure_filename(uploaded_file.filename)))
    return redirect(url_for('index'))

@app.route("/list", methods=['GET'])
def getlist():
    data = request.get_json(silent=True) or {}
    userid = secure_filename(data.get('userid', ''))
    user_dir = os.path.join(app.config['UPLOAD_PATH'], userid)
    if userid == '' or not os.path.isdir(user_dir):
        return json.dumps([])
    return json.dumps(os.listdir(user_dir))

@app.route('/getfile/<userid>/<arg1>')
def getfetch(userid, arg1):
    user_dir = os.path.join(app.config['UPLOAD_PATH'], secure_filename(userid))
    return send_from_directory(user_dir, arg1)
```

## db.py note

The assignment says to comment out `import click` and `@click.command("init-db")`. `@with_appcontext` and `click.echo(...)` also depend on click, so they are commented out too; otherwise the client crashes on startup. `client.py` calls `init_db_command()` inside `app.app_context()` instead, and `click.echo` is replaced with `print`.

## Testing

1. Open **https://localhost:444**. You are redirected to Google's login page.
2. Sign in. You return to the LowCloud form, which shows "Logged in as <name> (<email>)".
3. Use **https**, **localhost** and port **443** in the form.
4. Upload `test.txt`. The server saves it in `instance/uploads/<your Google ID>/`.
5. Click **Refresh list**. Only your files appear.
6. Select `test.txt` and click **Download**. The URL is `https://localhost:444/download/<your Google ID>/test.txt`.
7. Click **Logout**. You are sent back to the Google login.

## Security notes

- The Google client secret and `SECRET_KEY` are read from environment variables and are not stored in the code.
- `sqlite_db`, the `.venv` folder and the `instance` folder are created locally and should not be submitted or committed.
