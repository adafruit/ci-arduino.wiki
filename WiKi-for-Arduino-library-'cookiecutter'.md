This is mostly for internal usages but may be handy for others, here's the things to do to get our Arduino repo into good shape!

# Adding library.properties
You can use this as a basis: https://github.com/adafruit/Adafruit_MCP9808_Library/blob/master/library.properties

Change
* *Name* to match
* *url* to match github url
* set *Version* to 1.0.0 (semver)
* sentence/paragraph description
* category must be one of the ones listed here https://github.com/arduino/Arduino/wiki/Arduino-IDE-1.5:-Library-specification
* *author* and *maintainer* can be copy-pasted as is!

# Code of Conduct

Add this markdown file https://github.com/adafruit/Adafruit_Community_Code_of_Conduct/blob/master/code-of-conduct.md as **code-of-conduct.md** in the base of the repo

# License file
Use whichever is appropriate:

* [BSD License (3-clause)](https://github.com/adafruit/Adafruit_MCP9808_Library/blob/master/license.txt)
* [MIT License](https://github.com/adafruit/Adafruit_MLX90393_Library/blob/master/LICENSE)

# README.md

Use this as a template: https://github.com/adafruit/Adafruit_MCP9808_Library/blob/master/README.md