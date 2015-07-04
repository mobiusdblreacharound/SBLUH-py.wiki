# `init` Code Walkthrough
This page is dedicated to a walkthrough of the code found in `init.py`. It will be specific to the version listed in the sidebar.
```python
import bloodCalc
import aspect
import json
import os.path
```
This `import`s the required modules:
- `bloodCalc`, allowing to call `bloodCalc.main(True)` to call an initialization form of the bloodCalc function
- `aspect`, allowing the same function as bloodCalc
- `json`, for using `json.dump()` and `json.load()` for saving data to our savefile in
```python
def main(init):
    path = "./save_data.json" # save data file
    if init == True:
        if os.path.isfile(path):
```
Basically, `sbluh.py` runs `init.main(True)` every time on startup. `if os.path.isfile(path)` runs a welcome message if save_data.json exists. It will use the `["handle"]` object in the file to print said handle.
```python
            with open("save_data.json", "r") as f:
                savefile = json.load(sf)
                print "Welcome, " + savefile["handle"] + "."
        else: # if save_data.json doesn't exist
            unsaved_data = {}
            with open("save_data.json", "w") as f: # creates the file, dont worry about truncating now
                print "========= SBLUH FIRST TIME SETUP ========="
            print "Please enter your handle in the form of:"
            print "firstwordSecondword"
            unsaved_data["handle"] = raw_input("==> ")
            unsaved_data["classpect"] = aspect.main(True)
            unsaved_data["bloodColor"] = bloodCalc.main(True)
```
This enters all of the data into the `unsaved_data` dict. Each module gets called with `init` set to true, so rather than simply printing the data, it returns it as a string or, in the case of classpect, dict.
```python
            with open("save_data.json", "w") as saver:
                json.dump(unsaved_data, saver)
```
This saves the `unsaved_data` into `save_data.json` into a format like this:
```json
{
    "classpect": {
                  "class": "Seer",
                  "aspect": "Space"
    },
    "handle": "enhancedJavascript",
    "bloodColor": "Lime"
}
```
But is compiled and has less indentations, so it looks like this:
```json
{"classpect": {"class": "Seer", "aspect": "Space"}, "handle": "enhancedJavascript", "bloodColor": "Lime"}
```
And yes. This is Spencer's real save data.
Also, for information on the actual USE of this data, see [[Reading Player Data|Reading-Player-Data]].