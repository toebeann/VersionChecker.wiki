# VersionChecker Wiki
This wiki is intended for use by Subnautica and Subnautica: Below Zero mod developers for the purpose of making their mods compatible with VersionChecker.

If you are not a modder, simply [install VersionChecker](https://www.nexusmods.com/subnautica/mods/467) and have fun!

## Making Your Mod Compatible
To work with VersionChecker your mod needs two things:
- A URL online where your latest `mod.json` will always be stored in raw format (for example... your GitHub repo's `master` branch)
- A simple edit to your `mod.json` to let VersionChecker know where to find the latest version of your `mod.json` online

And that's it!

**Please consider adding VersionChecker to your Requirements on Nexus Mods** (with a note mentioning that it's optional).

Not only does this increase awareness of VersionChecker which leads to more players keeping their mods up-to-date - which is good for everybody - it also helps us to keep track of which mods are making use of VersionChecker, enabling us to focus on making sure everything is working correctly - which is good for you!

**NOTE**: *Don't* add VersionChecker as a reference to your project! You don't need to do this, and in fact doing so means that your mod won't load unless the user has it installed, which is not the intended use case for VersionChecker!

## Putting Your `mod.json` Online
Really, it's up to you how you achieve this. But the *easiest* and **recommended** method is simply to make your mod's GitHub repo public, and grab the link to the raw `mod.json` from there.

**Note**: We need the *raw* link, not the blob. For example, for VersionChecker, the correct link is: "https://github.com/tobeyStraitjacket/VersionChecker/raw/master/VersionChecker/mod.json".

## Editing Your `mod.json` for VersionChecker
You just need to add a simple VersionChecker property to your `mod.json` containing information about where to find your latest mod.json version.
Here's the `mod.json` we use for VersionChecker, as an example:
```json
{
    "Id": "VersionChecker",
    "DisplayName": "VersionChecker",
    "Author": "Tobey Blaber",
    "Version": "1.1.2.1",
    "AssemblyName": "Straitjacket.Utility.VersionChecker.dll",
    "Enable": true,
    "Game": "Both",
    "VersionDependencies": {
        "SMLHelper": "2.8"
    },
    "VersionChecker": {
        "LatestVersionURL": "https://github.com/tobeyStraitjacket/VersionChecker/raw/master/VersionChecker/mod.json"
    }
}
```

Note that `VersionChecker` property. It's a dictionary, with the property `LatestVersionURL`. On load, VersionChecker looks through a user's installed QMods, reads their `mod.json` files, and looks for any that contain the `VersionChecker` property. It then grabs the `LatestVersionURL` property from within it. That's really all there is to it!

### Why didn't you just add `LatestVersionURL` without making it part of the `VersionChecker` dictionary/property?
Simply put, I plan to extend the developer-focused features of VersionChecker, and to do so I'll be using more properties in `mod.json`. Wrapping them all in a `VersionChecker` dictionary avoids polluting the `mod.json` namespace more than we need to.