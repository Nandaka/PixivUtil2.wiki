# General Preparation
1. Download and install latest Python 3.9 (or latest version) from http://www.python.org/ (32-bit version is recommended due to library compatibility).
1. Download the [source code](https://github.com/Nandaka/PixivUtil2/archive/master.zip) and extract it on some folder (e.g. c:\pixivutil)
1. Open cmd window and navigate to where you install the python, and go to the script folder (e.g. C:\Python38\Scripts).
1. Run: `pip install -r c:\pixivutil\requirements.txt` to download the required library.
1. Run the `PixivUtil2.py` by double clicking it or from cmd using `python.exe c:\pixivutil\PixivUtil2.py`.

# Visual Studio Code
1. Get Visual Studio Code here: https://code.visualstudio.com/
2. Install the required Extensions:
   1. ms-python.python
3. Install `flake8` and/or `pycodestyle` as the linter.
   1. Configure to ignore E501,E128,E127