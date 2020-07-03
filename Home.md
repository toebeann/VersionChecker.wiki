# VersionChecker Wiki
**This wiki will assume you are already familiar with C#, setting up a class library project and the basics of Subnautica modding via QModManager and Harmony.**

In other words, I won't be giving you a tutorial on how to mod Subnautica here. You should already be capable of building a mod before you attempt to work this utility.

## Getting Started
The `Straitjacket.Utility.VersionChecker` class is the main API between your mod and VersionChecker.

To use it in your projects, you'll need to include a reference to the `Straitjacket.Utility.VersionChecker.dll` assembly found in `Subnautica\QMods\VersionChecker` in your project. The XML documentation file `Straitjacket.Utility.VersionChecker.xml` will provide your IDE with documentation tooltips for working with the API.

You'll also need to add `VersionChecker` to your mods dependencies in its `mod.json` file:
```
{
    ...
    "Dependencies": [
        "Straitjacket.Subnautica.Mods.VersionChecker"
    ]
    ...
}
```

**Don't forget to also include VersionChecker in your mod's requirements on Nexus Mods!**

## Versioning Schema Requirements
Under the hood, `VersionChecker` uses .NET's own [Assembly Versioning](https://docs.microsoft.com/en-us/dotnet/standard/assembly/versioning) versioning schema when comparing version numbers. This means that to work properly, your version numbering should be compatible. Assembly versioning can have a maximum of 4 segments in the version number (e.g. `1.2.3.4`), and all segments must be numerical. Assembly versioning follows the format of MAJOR.MINOR.BUILD.REVISION. [Semantic Versioning (SemVer)](https://semver.org) (MAJOR.MINOR.PATCH) can be considered compatible *as long as all segments of the version number are numerical*, e.g. `1.2.3` and `1.2` are compatible version numbers, but `1.2.0-alpha.2` is not.

## Tracking Your Latest Version
`VersionChecker` needs a way of tracking your mod's latest version number. We recommend that you do this via a public Git repository such as GitHub - assuming you are familiar with using Git - by hosting a file in your mod's public repository that contains the latest version number when you release a build. For example, you can include your mod's `mod.json` file in your Git repository, so that when your push updates to master, the latest version number can be retrieved directly from your repository's master branch. You could alternatively host a plain text `version.txt` file that includes *only* the version number.

If you're not planning to host a public Git repository for your mod (which we *highly* recommend you do), then you will need to find an alternative method to host your latest version number online. This could be done for example either as a static file which you have to make sure you remember to manually update every time you release a new version, or you could look into using the Nexus Mods public API to get your latest version number from there.

## Basic Usage
Once you have a version number online to track, the rest is simple: You merely need to ask `VersionChecker` to check the version number somewhere in your mod, for instance in its entry point:

```csharp
using System.Reflection;
using Harmony;
using Straitjacket.Utility;
using QModManager.API.ModLoading;

namespace MyMod
{
    [QModCore]
    public class HarmonyPatcher
    {
        [QModPatch]
        public static void ApplyPatches()
        {
            var harmony = HarmonyInstance.Create("com.<my-name>.<my-mod-name>");
            harmony.PatchAll(Assembly.GetExecutingAssembly());

            VersionChecker.Check(
                "https://github.com/<my-github>/<my-mod>/raw/master/version.txt"
            );
        }
    }
}
```

## JSON Deserialisation
If you are storing your version number in a JSON format rather than plain text - e.g. in your `mod.json` file - you will need to provide a bare-bones class describing the property within the JSON object that holds the version number, and use the generic method overload `VersionChecker.Check<T>(string URL, string versionProperty = "Version", Version currentVersion = null, string displayName = null)`. Note the second argument `versionProperty` which describes the name of the `property` which holds the version number in the `type` `T`. Since a typical use case will be retrieving the version number from a `mod.json` file, `versionProperty` is set to `"Version"` by default, and `Straitjacket.Utility.ModJson` is a bare-bones class set up specifically for this purpose:

```csharp
using System.Reflection;
using Harmony;
using Straitjacket.Utility;
using QModManager.API.ModLoading;

namespace MyMod
{
    [QModCore]
    public class HarmonyPatcher
    {
        [QModPatch]
        public static void ApplyPatches()
        {
            var harmony = HarmonyInstance.Create("com.<my-name>.<my-mod-name>");
            harmony.PatchAll(Assembly.GetExecutingAssembly());

            VersionChecker.Check<ModJson>(
                "https://github.com/<my-github>/<my-mod>/raw/master/mod.json"
            );
        }
    }
}
```

If however you will be retrieving your version number from a JSON object that does not store the version number in a property named `Version`, you will need to define your own class:
```csharp
internal class MyJsonFile
{
    // All we need to know is the property which holds the version number (must be a string!)
    public string MyVersion { get; set; }
}
```

and then pass the name of the property when you call `VersionChecker.Check`:
```csharp
VersionChecker.Check<MyJsonFile>(
    "https://github.com/<my-github>/<my-mod>/raw/master/myJsonFile.json",
    versionProperty: "MyVersion"
);
```

## Passing the Current Version Number
By default, `VersionChecker` will retrieve the current version number of your mod from its currently executing assembly. If you prefer to pass the version number manually however, you can pass it via the optional `Version currentVersion` argument:
```csharp
VersionChecker.Check<ModJson>(
    "https://github.com/<my-github>/<my-mod>/raw/master/version.txt",
    currentVersion: new System.Version("1.0.4")
);
```

## Passing a Custom Display Name for Your Mod
By default, `VersionChecker` will use the name of your mod's assembly title as its display name. You can customise this by passing it via the optional `string displayName` argument:
```csharp
VersionChecker.Check<ModJson>(
    "https://github.com/<my-github>/<my-mod>/raw/master/version.txt",
    displayName: "My Super Epic Mod"
);
```