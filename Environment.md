# Visual Studio Code

* https://code.visualstudio.com/
* Introduction
  * [Visual Studio Code Introductory Videos](https://code.visualstudio.com/docs/getstarted/introvideos)
  * [Get Started Tutorial for Python in Visual Studio Code](https://code.visualstudio.com/docs/python/python-tutorial)
  * [C++ programming with Visual Studio Code](https://code.visualstudio.com/docs/languages/cpp)
* [Settings Reference for Python](https://code.visualstudio.com/docs/python/settings-reference)
* Extensions
  * [Python - Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=ms-python.python)
  * [C/C++ - Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)
  * .
  * [Code Runner \- Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=formulahendry.code-runner)
  * [GitLens — Git supercharged \- Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)
  * [Git History \- Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=donjayamanne.githistory)
  * [Vim \- Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=vscodevim.vim)
  * [One Dark Pro \- Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=zhuangtongfa.Material-theme) (Atom's Theme)
## Settings

settings.json

```json
{
    "python.pythonPath": "C:\\Users\\veliu\\Anaconda3\\python.exe",
    "python.linting.flake8Enabled": true,
    "python.linting.flake8Args": ["--max-line-length=88"],
    "python.linting.pylintEnabled": false,
    "python.linting.enabled": true,
    "python.formatting.provider": "black",
    "python.formatting.blackArgs": ["--line-length", "88"]
}
```

(88 is the default value of Black.)

tasks.json for `C` compilation

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "type": "shell",
            "label": "gcc.exe build active file",
            "command": "C:\\MinGW\\bin\\gcc.exe",
            "args": [
                "-g",
                "${file}",
                "-o",
                "${fileDirname}\\${fileBasenameNoExtension}.exe"
            ],
            "options": {
                "cwd": "C:\\MinGW\\bin"
            },
            "problemMatcher": [
                "$gcc"
            ],
            "group": {
                "kind": "build",
                "isDefault": true
            }
        }
    ]
}
```

# Code Formatter

* [Auto formatters for Python 👨‍💻🤖 – 3YOURMIND\-Tech – Medium](https://medium.com/3yourmind/auto-formatters-for-python-8925065f9505)
* [hhatto/autopep8: A tool that automatically formats Python code to conform to the PEP 8 style guide\.](https://github.com/hhatto/autopep8)
* [google/yapf: A formatter for Python files](https://github.com/google/yapf)
* [ambv/black: The uncompromising Python code formatter](https://github.com/ambv/black) -> Let's try this one.
* https://code.visualstudio.com/docs/python/editing#_formatting

# Linter

* [Linting Python in Visual Studio Code](https://code.visualstudio.com/docs/python/linting)
* https://www.pylint.org/
* http://flake8.pycqa.org -> Let's try this one.