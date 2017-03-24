# What is SonarQube

SonarQube is a platform for "continuous code quality".  What this means is the it works together with our CI server (jenkins) to analyze our code to finds bugs, vulnerabilities and different code smells in our code and offer solutions to fix them.  Among other things it also regulates naming conventions to follow the official Java conventions.

# How to use SonarQube

Our SonarQube is can be found [here](http://kapalex.ddns.net:9000/projects).
Under the 'Issues' tab we can find all the issues that were found in the latest version pushed to github.  Those issues can be filtered by type and severity to find the issues that require the most focus.
For every issue SonarQube offers a full explanation as to what the issue means, in addition to an example of what this problem looks like and an example of a solution for such a problem.
This makes solving this problem a lot easier and quicker.

# Usage with Eclipse

In addition to our server analysis it is recommended to install [SonarLint](http://www.sonarlint.org/eclipse/) for eclipse, which marks at least some of the errors found by SonarQube while working in the IDE, to allow quicker fixes for them.