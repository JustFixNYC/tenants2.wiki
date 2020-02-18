The following are some basic tips for setting up [Visual Studio Code](https://code.visualstudio.com/) for use with the tenants2 codebase.

1. You'll want to install all Node and Python dependencies locally on your system as per the [Getting started](https://github.com/justFixNYC/tenants2#getting-started) section of the README, even if you're using Docker. This is because VSCode needs to be able to access your dependencies in order to run various development tools (TypeScript, mypy, flake8, and so forth).

    (Note that in the future, we might simplify this by using VSCode's recent [Developing inside a Container](https://code.visualstudio.com/docs/remote/containers) capabilities. You're welcome to give that a spin if you want, but because we haven't tried using it yet, it's not documented here.)

2. Install [VSCode's Python extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python). Make sure that it is using the Python interpreter that is in your project's pipenv environment (this should be at the bottom-left of the VSCode window).

3. Open the [Command Palette](https://code.visualstudio.com/docs/getstarted/userinterface#_command-palette) and type "workspace settings" and press enter.

    A. Type "flake8" into the search field and ensure that "Python > Linting: Flake8 Enabled" is checked.

    B. Type "mypy" into the search field and ensure that "Python > Linting: Mypy Enabled" is checked.

4. Use the Command Palette to run the "TypeScript: Select TypeScript Version..." command and choose "Use Workspace Version".

That _should_ be it.  Happy coding!
