As you probably know we can work on the project in windows environment.

Instead of using dos2unix command every time, you can do the following:

1. **put the command** "git config --global core.autocrlf true" in git bash. (it should be done only once)

2. **configure eclipse to support this** :

    - Navigate to the Workspace preferences (General:Workspace)

    - Change the Text File Encoding to UTF-8

    - Change the New Text File Line Delimiter to Other and choose Unix from the pick-list

![configure of eclipse](https://i.stack.imgur.com/qwLz0.jpg)
