# VersionChecker Wiki
This wiki is intended for use by Subnautica and Subnautica: Below Zero mod developers for the purpose of making their mods compatible with VersionChecker.

If you are not a modder, simply [install VersionChecker](https://www.nexusmods.com/subnautica/mods/467) and have fun!

## Making Your Mod Compatible
To work with VersionChecker your mod needs two things:
- You must use Assembly Versioning for your mod's version number (both in the `mod.json` and on Nexus Mods)
- A simple edit to your `mod.json` to link your mod to your Nexus Mods page

And that's it!

**Please consider adding VersionChecker to your Requirements on Nexus Mods** (with a note mentioning that it's optional).

Not only does this increase awareness of VersionChecker which leads to more players keeping their mods up-to-date - which is good for everybody - it also helps us to keep track of which mods are making use of VersionChecker, enabling us to focus on making sure everything is working correctly - which is good for you!

**NOTE**: *Don't* add VersionChecker as a reference to your project! You don't need to do this, and in fact doing so means that your mod won't load unless the user has it installed, which is not the intended use case for VersionChecker!

## Editing Your `mod.json` for VersionChecker
You just need to add a simple `NexusId` property to your `mod.json` to link it to your mod's Nexus page.
Here's the `mod.json` we use for VersionChecker on Subnautica, as an example:
```json
{
    "Id": "VersionChecker",
    "DisplayName": "VersionChecker",
    "Author": "Tobey Blaber",
    "Version": "1.2",
    "AssemblyName": "Straitjacket.Utility.VersionChecker.dll",
    "Enable": true,
    "Game": "Subnautica",
    "VersionDependencies": {
        "SMLHelper": "2.7.0"
    },
    "NexusId": {
        "Subnautica": "467"
    }
}
```
The `"Subnautica": "467"` entry corresponds to the game and Nexus Mod ID for the mod. To find your mod's Nexus Mod ID, simply visit your mod's Nexus Mods page, and it is the number that appears after `/mods/` in the URL, for example for VersionChecker the URL is: `https://www.nexusmods.com/subnautica/mods/467` which gives us a mod ID of `467`.

Note that for VersionChecker we ship a different a `mod.json` file for both the Subnautica and Below Zero versions of the mod. If however you ship a single `mod.json` with both, and have a Nexus mods page for each game, then your `mod.json` might look more like this:
```json
{
    "Id": "VersionChecker",
    "DisplayName": "VersionChecker",
    "Author": "Tobey Blaber",
    "Version": "1.2",
    "AssemblyName": "Straitjacket.Utility.VersionChecker.dll",
    "Enable": true,
    "Game": "Both",
    "VersionDependencies": {
        "SMLHelper": "2.7.0"
    },
    "NexusId": {
        "Subnautica": "467",
        "BelowZero": "57"
    }
}
```

## Legacy Support
Prior to VersionChecker 1.2, we also used the `VersionChecker` property in your `mod.json` to point to an online version of your `mod.json`, which would always reflect the latest version number of your mod.

Since VersionChecker 1.2, the `NexusId` property takes precedence over the `VersionChecker` property, but we fallback to it in the event the `NexusId` property is not set or there was an error retrieving the version number from Nexus Mods API.

For reference, the rest of the legacy documentation follows.

### Putting Your `mod.json` Online
Really, it's up to you how you achieve this. But the *easiest* and **recommended** method is simply to make your mod's GitHub repo public, and grab the link to the raw `mod.json` from there.

**Note**: We need the *raw* link, not the blob. For example, for VersionChecker, the correct link is: "https://github.com/tobeyStraitjacket/VersionChecker/raw/master/VersionChecker/mod.json".

### Editing Your `mod.json` for VersionChecker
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

#### Why didn't you just add `LatestVersionURL` without making it part of the `VersionChecker` dictionary/property?
Simply put, I plan to extend the developer-focused features of VersionChecker, and to do so I'll be using more properties in `mod.json`. Wrapping them all in a `VersionChecker` dictionary avoids polluting the `mod.json` namespace more than we need to.