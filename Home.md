# NiceNamesGenerator

This plugin allows to generate random names, built from a number of syllables. There are text configuration files with sets of syllables which allows to generate names that consist of a specific set of syllables (i.e. making them sound elvish, or roman or whatever) or from all of them.

The plugin hooks into Placeholder API (PAPI), so a random name can be generated and retrieved through a simple placeholder.

*Example 1*

Get a random name in the console by typing

```
/papi parse me %nicenames_name%
```        

## Unique Names

For some use cases, it may be important for the names to be unique. In order to do this, a special placeholder "uname" must be used:

`%nicenames_uname%`        

The plugin will try to generate unique names, although not with a 100% percent certainty. It will persist every generated unique name in the filesystem under "/plugins/NiceNamesGenerator/existing", as an empty text file. Every time it generates a new unique name, it will check if a file already exists for that name, and if so, it will make up to 100 more attempts at creating a name, increasing the number of syllables by 1 after the 25., the 50. and the 75. time.
