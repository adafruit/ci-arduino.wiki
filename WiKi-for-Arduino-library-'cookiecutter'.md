This is mostly for internal usages but may be handy for others, here's the things to do to get our Arduino repo into good shape!

## Adding library.properties
You can use this as a basis: https://github.com/adafruit/Adafruit_MCP9808_Library/blob/master/library.properties

Change
* *Name* to match
* *url* to match github url
* set *Version* to 1.0.0 (semver)
* sentence/paragraph description
* category must be one of the ones listed here https://github.com/arduino/Arduino/wiki/Arduino-IDE-1.5:-Library-specification
* *author* and *maintainer* can be copy-pasted as is!

## Add Code of Conduct

Add this markdown file https://github.com/adafruit/Adafruit_Community_Code_of_Conduct/blob/master/code-of-conduct.md as **code-of-conduct.md** in the base of the repo

## Add License file
Use whichever is appropriate:

* [BSD License (3-clause)](https://github.com/adafruit/Adafruit_MCP9808_Library/blob/master/license.txt)
* [MIT License](https://github.com/adafruit/Adafruit_MLX90393_Library/blob/master/LICENSE)

## Add README.md

Use this as a template: https://github.com/adafruit/Adafruit_MCP9808_Library/blob/master/README.md

Remove any mention of: 
```
To download. click the DOWNLOADS button in the top right corner, rename the uncompressed folder Adafruit_MCP9808. Check that the Adafruit_MCP9808 folder contains Adafruit_MCP9808.cpp and Adafruit_MCP9808.h

Place the Adafruit_MCP9808 library folder your arduinosketchfolder/libraries/ folder. You may need to create the libraries subfolder if it's your first library. Restart the IDE.
```

replace with text like

```To install, use the Arduino Library Manager and search for 'Adafruit MCP9808' and install the library```

## Add Travis CI and Doxygen

Follow our detailed guide here https://learn.adafruit.com/the-well-automated-arduino-library/

# Add to the Arduino library manager
1. Set `library.properties` version to 1.0.0 (or whatever)
2. Make a tagged "release" with 1.0.0 (to match library.properties)
3. [Submit to Arduino library manager by opening an issue at https://github.com/arduino/Arduino/issues](https://github.com/arduino/Arduino/issues)

later on [you can check if a library is in the Manager by searching here!](https://www.arduinolibraries.info/)

## Update Guide
* Change guide to use library manager instead of manual installation
* If there are any other dependencies required, note them in the guide and show how to install those as well
* Link Doxygen HTML generated dox as an outlink'd page from guide