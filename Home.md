# NiceNamesGenerator

This plugin allows to generate random names, built from a number of syllables. There are text configuration files with sets of syllables which allows to generate names that consist of a specific set of syllables (i.e. making them sound elvish, or roman or whatever) or from all of them.

The plugin hooks into [Placeholder API (PAPI)](https://www.spigotmc.org/resources/placeholderapi.6245/), so a random name can be generated and retrieved through a simple placeholder.

*Example 1*

Get a random name in the console by typing

```
/papi parse me %nicenames_name%
```

This simple default version will always use the syllables from the "all.txt" configuration file, which is simply the contents of all the other syllable files merged into one (more syllables equals more variation in names). But if a name should use only syllabes from a certain configuration file, the name of that file (without suffix) can be appended to the placeholder with a "-", like this:

```
/papi parse me %nicenames_name-elven%
/papi parse me %nicenames_name-roman%
```

Furthermore, the number of syllables can optionally be specified too - otherwise, it defaults to 2. In order to specify the number, add a colon (":") followed by a number:

```
/papi parse me %nicenames_name-elven:4%
```

In order to specify a random number of syllables within a certain range use two numbers, separated by dash ("-"):


```
/papi parse me %nicenames_name-elven:3-5%
```

This would generate a random name with syllables from the "elven.txt" file, and with either 3, 4 or 5 syllables.

## Unique Names

For some use cases, it may be important for the names to be unique. In order to do this, a special placeholder "uname" must be used:

`%nicenames_uname%`        

The plugin will try to generate unique names, although not with a 100% percent certainty. It will persist every generated unique name in the filesystem under "/plugins/NiceNamesGenerator/existing", as an empty text file. Every time it generates a new unique name, it will check if a file already exists for that name, and if so, it will make up to 100 more attempts at creating a name, increasing the number of syllables by 1 after the 25., the 50. and the 75. time.

## Re-Use Last Generated Name

Sometimes you will want to generate a name with one command, and then re-use that value in multiple follow-up commands. To do this, use one of these placeholders first to generate the new name:

* `%nicenames_name%` or `%nicenames_uname%`

In the follow-up commands, in to get the same value again, use either one of these values:

* `%nicenames_lastname%` - returns the last generated name 1:1 (with capital first letter)
* `%nicenames_lname%` - returns the last generated name 1:1 (with capital first letter)
* `%nicenames_lastnameLow%` - returns the last generated name all lowercased (e.g. to be used as ID for a WorldGuard region)
* `%nicenames_lnameLow%` - returns the last generated name all lowercased (e.g. to be used as ID for a WorldGuard region)

## Syllables

It is possible to adjust / extend the configuration of available syllables. Check the separate topic [Syllables](Syllables) for more information.

## Usage Example

The plugin could be used, for example, to create random unique names for "Citizen" NPCs, with 3 to 4 elven-sounding syllables:

```
/npc create %nicenames_uname-elven:3-4%
```

Or for getting unique (important) random names for "WorldGuard" regions, 5 syllables long:

```
/rg define %nicenames_uname-all:5%
```

## Placeholders

List of valid example placeholders:

* `%nicenames_name%` - Generates a random name from the "all" configuration file, with 2 syllables.
* `%nicenames_name-elven%` - Generates a random name from the "elven" configuration file, with 2 syllables.
* `%nicenames_name-roman:4%` - Generates a random name from the "roman" configuration file, with 4 syllables.
* `%nicenames_name-all:2-5%` - Generates a random name from the "all" configuration file, with 2, 3, 4 or 5 syllables.
