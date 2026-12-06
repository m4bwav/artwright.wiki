Errors a missing or wrong prerequisite gives, and their fixes. For errors from `aw.py` itself, see [Errors and edge cases](Errors-and-Edge-Cases).

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`SyntaxError` on the first line of `aw.py`**, or `doctor` reports `"python_ok": false`. The Python is older than 3.9. Install a newer one.
- **`ModuleNotFoundError: No module named 'aw_measure'`**. `aw.py` was copied without its two sibling files. Keep `aw.py`, `aw_measure.py` and `aw_geom.py` in one folder ([Getting started](Getting-Started#where-awpy-is)).

## Images

- **`doctor` notes "PNG only"**, or a JPEG or WebP fails to open. Neither Pillow nor ffmpeg is installed. Install either: `python -m pip install pillow` ([Install Python](Install-Python#optional-pillow)) or [Install ffmpeg](Install-Ffmpeg).
- **`error: externally-managed-environment`** from pip on Linux. Install Pillow from the distribution instead: `sudo apt install python3-pil`.
- **Installed ffmpeg but `doctor` still says `"ffmpeg": false`.** The terminal or agent started before the install. Open a new terminal or restart the agent.

## The plugin

- **The skills never fire.** Check the plugin is installed and enabled: in Claude Code, `/plugin` lists it. In other agents, check all four skill folders sit side by side in the skills folder ([Getting started](Getting-Started#install-in-other-agents)).
