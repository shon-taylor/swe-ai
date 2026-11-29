# QR Toolkit: How to Use It

This guide walks you through installing and using QR Toolkit, from nothing installed to a working app. No programming knowledge is needed. For API details and project structure, see `README.md`.

## Quick start

If you already have Python 3.12 or newer and the project folder, open a terminal in the project and run:

```
cd backend
python -m venv venv
venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

Then open **http://localhost:5000** in your browser. On macOS or Linux, use `source venv/bin/activate` instead of the activate line above.

If any step fails, see **Troubleshooting** at the bottom.

## Before you start

### 1. Install Python
1. Download Python 3.12 or newer from https://www.python.org/downloads/
2. **Windows:** on the first installer screen, check **"Add python.exe to PATH"** before clicking Install. This prevents most "command not found" problems later.
3. Check it worked by opening a terminal and running `python --version`. You should see 3.12 or higher. (On Windows, `py --version` also works.)

### 2. Get the project
Either clone it with git:

```
git clone <repository-url>
```

or on the GitHub page click **Code, then Download ZIP**, and unzip it somewhere you can find it.

### 3. Open a terminal in the project
- **Windows:** open the project folder in File Explorer, click the address bar, type `powershell`, and press Enter.
- **macOS:** right-click the folder and choose "New Terminal at Folder".
- **VS Code:** open the folder, then use Terminal, then New Terminal.

## Install the libraries (one time only)

In the terminal, from the project folder:

```
cd backend
python -m venv venv
```

Turn on the virtual environment (a private space for this project's libraries):

- Windows PowerShell: `venv\Scripts\Activate.ps1`
- Windows Command Prompt: `venv\Scripts\activate.bat`
- macOS / Linux: `source venv/bin/activate`

You should now see `(venv)` at the start of your terminal line. Then run:

```
pip install -r requirements.txt
```

This downloads the exact library versions the project was tested with. It can take a minute or two.

## Start the app

Every time you want to use it, open a terminal in the `backend` folder, turn on the virtual environment (see above), and run:

```
python app.py
```

You'll see a few lines of text, including a warning that this is a "development server". That is normal and expected. Leave the terminal open while you use the app, then open **http://localhost:5000** in your browser.

To stop the app, click the terminal and press **Ctrl+C**.

## Using the app

The page has two panels.

### Generate a QR code
1. Type any text or a web address in the **Text or URL** box.
2. Pick a **Box size** (how big the code is) and an **Error correction** level.
3. Click **Generate QR code**.
4. Your code appears below. Click **Download PNG** to save it.

**Which error correction level?** Higher levels let the code survive more damage but make it denser.

| Level | Survives about | Good for |
|-------|----------------|----------|
| L | 7% damage | Clean codes shown on a screen |
| M | 15% damage | Everyday use (default) |
| Q | 25% damage | Printed codes |
| H | 30% damage | Codes that may get scuffed or have a logo on them |

Text longer than 2000 characters is rejected.

### Scan (decode) a QR code
1. Under **Scan**, click the file box and choose an image that contains a QR code (a screenshot or a photo works).
2. Click **Decode image**.
3. The text stored in the code appears underneath.

### Try the full round trip
1. Generate a code.
2. Click **Use generated code** in the Scan panel, then **Decode image**.
3. The text you typed comes back. This is the fastest way to check everything is working.

### Tips for scanning photos
- The whole code must be in the picture, with a blank margin around it.
- Use good, even lighting and avoid glare.
- Hold the camera straight on and keep the image sharp. Steep angles and blur often fail.
- Screenshots work better than photos of screens.

## Run the tests (optional)

From the `backend` folder, with the virtual environment on:

```
python -m pytest --cov=. --cov-report=term-missing
```

You should see **27 passed** and about 99% coverage.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `python` is not recognized | Python isn't on your PATH. Reinstall it and check **Add python.exe to PATH**, or try `py` instead of `python`. |
| `pytest` is not recognized | Run it as `python -m pytest ...` instead of `pytest ...`. |
| PowerShell says running scripts is disabled when you activate the venv | Run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`, then activate again. This only affects the current window. Or use Command Prompt and `venv\Scripts\activate.bat`. |
| `ModuleNotFoundError: No module named 'generator'` (or `scanner`, or `flask`) | You're not in the `backend` folder, or the virtual environment is off. Run `cd backend`, activate the venv, and try again. Also check that `generator.py` and `scanner.py` are next to `app.py`. |
| `pip install` fails on `opencv` or `numpy` | Make sure Python is 3.12 or newer (`python --version`) and that you're online. Upgrade pip with `python -m pip install --upgrade pip`, then retry. |
| Page won't load at localhost:5000 | Check that the terminal running `python app.py` is still open and shows no error. Also check the `frontend` folder sits next to `backend`, not inside it. |
| Port 5000 is already in use (common on macOS, where AirPlay Receiver uses it) | Turn off AirPlay Receiver in System Settings, or close the other program using port 5000. |
| "no QR code found in image" | The image has no readable code. See the scanning tips above, or test with a code you generated here. |
| "could not read image data" | The file isn't a valid image. Try a PNG or JPG. |
| "data must be a non-empty string" | The text box is empty. Type something first. |

## Safety notes

- The app only listens on your own computer (`127.0.0.1`), so other people on your network can't reach it.
- Debug mode is off by default. Only turn it on for development, by setting `FLASK_DEBUG=1` before starting the app.
- The built-in server is for demos and learning, not for hosting on the public internet.
