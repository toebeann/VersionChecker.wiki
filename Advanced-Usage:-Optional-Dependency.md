If you would rather not make `VersionChecker` a requirement for your mod and would instead prefer to make it an optional add-on for your users, please follow this guide.

**Note**: Making `VersionChecker` an optional dependency currently requires use of `System.Reflection`, which is easy to mess up and not for the faint of heart. It is also less performant than simply calling `VersionChecker.Check`. Because of this, we recommend where possible that you instead make `VersionChecker` a _requirement_ if you are a novice modder. Please see [Getting Started](https://github.com/tobeyStraitjacket/VersionChecker/wiki#getting-started) for details.

It is recommended that you still add `VersionChecker` to the list of your mod's requirements on Nexus Mods even if you are making it optional. This makes it easier for us to track what mods are using `VersionChecker`, which helps us keep things running smoothly. Feel free to add a note in your requirements section that lets your users know that `VersionChecker` is an optional enhancement and not required.

## Adding VersionChecker as an Optional Dependency to `mod.json`
Because you will be making VersionChecker an optional dependency, you must add it to your `mod.json`'s `LoadAfter` property (adding one if you don't have one) to ensure VersionChecker is loaded before your mod. If VersionChecker doesn't exist in QMods, your mod will work as normal. If it does, VersionChecker will load first, which ensures it is ready to be called from your mod.

If you previously had VersionChecker as a requirement, remove it from your `Dependencies` or `VersionDependencies` property in `mod.json`.

```
{
    ...
    "Dependencies": [ "SMLHelper" ],
    "LoadAfter": [ "Straitjacket.Subnautica.Mods.VersionChecker" ]
    ...
}
```

**Make sure `"Straitjacket.Subnautica.Mods.VersionChecker"` is not in your `Dependencies` or `VersionDependencies` properties of mod.json!**

## Implementing VersionChecker
`VersionChecker` needs a way of tracking your mod's latest version number, just like when it is a required dependency rather than optional.

Please see the [Tracking Your Latest Version](https://github.com/tobeyStraitjacket/VersionChecker/wiki#tracking-your-latest-version) section of the basic `VersionChecker` implementation for details.

You also **must not** add `VersionChecker` to your projects references. This will cause your mod to fail to load for users who do not have `VersionChecker` installed - adding it to your references tells .NET that it *must* be available.

## Tracking Your Version Number Via a .txt File
As with the the basic implementation, you need to invoke `VersionChecker`'s `static` `Check` method. The only snag is, you can't reference the `VersionChecker` assembly, so you can't just call `VersionChecker.Check` as normal. Because of this, you'll have to use `System.Reflection` and `Harmony`'s `AccessTools` API to get the job done:

```csharp
using System;
using System.Reflection;
using System.Linq;
using Harmony;
using QModManager.API.ModLoading;

[QModCore]
public class MyMod {
    [QModPatch]
    public static void Init() {
        if (AppDomain.CurrentDomain.GetAssemblies().Any(assembly => assembly.GetName().Name == "Straitjacket.Utility.VersionChecker")) {
            // Code in here only executes if VersionChecker is loaded
            var versionCheck = AccessTools.Method(
                "Straitjacket.Utility.VersionChecker:Check",
                new Type[] { typeof(string), typeof(Version), typeof(string) });
            if (versionCheck != null) {
                // Code in here only executes if we found the VersionChecker.Check method
                versionCheck.Invoke(null, new object[] {
                    "https://github.com/<my-github>/<my-mod>/raw/master/version.txt" // URL where version can be tracked online
                    new Version("1.2.3"), // Current version of the mod, if null VersionChecker will figure it out
                    "MyMod" // Display name of your mod for VersionChecker to use, or null to let VersionChecker figure it out
                });
            }
        }

        // apply harmony patches etc
    }
}
```

As you can see, this is far less trivial than simply calling `VersionChecker.Check("https://github.com/<my-github>/<my-mod>/raw/master/version.txt")`.

Because we are calling the methods via reflection, we have to first ensure that the assembly has been loaded by checking the `AppDomain`. We have to use reflection to find the `VersionChecker.Check` method, and ensure that we found it correctly. Finally, we must pass every argument, even the optional ones, or our mod will trigger a `System.Reflection.TargetInvocationException` exception and fail to load.

## Tracking your Version Number Via JSON Deserialization
The easiest way to track your version number is via your mod's `mod.json` file. To use `VersionChecker` as an optional dependency, this requires a little extra work.

`VersionChecker` uses a `generic` method `Check<T>` for handling JSON deserialization, where the type `T` refers to a class representing an object with a property describing the version number.

### `mod.json`
For use with `mod.json`, `VersionChecker` provides a `ModJson` class for this purpose. To call the generic version `Check<T>` via reflection, we have to pass the type of `T` in the third parameter of `AccessTools.Method` when looking up the method.

```csharp
using System;
using System.Reflection;
using System.Linq;
using Harmony;
using QModManager.API.ModLoading;

[QModCore]
public class MyMod {
    [QModPatch]
    public static void Init() {
        if (AppDomain.CurrentDomain.GetAssemblies().Any(assembly => assembly.GetName().Name == "Straitjacket.Utility.VersionChecker")) {
            // Code in here only executes if VersionChecker is loaded
            var versionCheck = AccessTools.Method(
                "Straitjacket.Utility.VersionChecker:Check",
                new Type[] { typeof(string), typeof(string), typeof(Version), typeof(string) },
                new Type[] { AccessTools.TypeByName("Straitjacket.Utility.ModJson") });
            if (versionCheck != null) {
                // Code in here only executes if we found the VersionChecker.Check method
                versionCheck.Invoke(null, new object[] {
                    "https://github.com/<my-github>/<my-mod>/raw/master/version.txt" // URL where version can be tracked online,
                    "Version", // the property in the .json file to get the version from, CANNOT BE NULL
                    null, // Current version of the mod, if null VersionChecker will figure it out
                    null // Display name of your mod for VersionChecker to use, or null to let VersionChecker figure it out
                });
            }
        }

        // apply harmony patches etc
    }
}
```

Again, we **must** pass **all of the arguments** via the `object[]` array parameter of `versionCheck.Invoke`, or our mod will trigger a `System.Reflection.TargetInvocationException` exception and fail to load - including if we are just passing `null`.

Take note of the second argument in the `object[]` array, `"Version"` in the above example. This **cannot be null**, even though it is an optional parameter, because the default value is `"Version"`, and not `null`. This may be changed in a future update, but for now _you **must** pass it_. The default is `"Version"` and if you are using a `mod.json`, this is the correct value.

### Custom JSON File
It is possible, if you desire, to use a custom JSON file for storing and tracking your version number, though this is not recommended as it is a required property of your `mod.json` file anyway.

If you do want to do this, you'll need to set up a custom class to describe the shape of the .json file you are tracking the version number in. Please see the [JSON Deserialization](https://github.com/tobeyStraitjacket/VersionChecker/wiki#json-deserialisation) section of the basic implementation wiki for an example.

You'll then need to pass the `Type` of that class in the third parameter of `AccessTools.Method` to identify it as the `generic` type used for `VersionChecker.Check<T>`, and update the second argument of the `object[]` array to reflect the correct name of the property which holds the version number.

```csharp
using System;
using System.Reflection;
using System.Linq;
using Harmony;
using QModManager.API.ModLoading;

internal class MyJsonFile
{
    // All we need to know is the property which holds the version number (must be a string!)
    public string MyVersion { get; set; }
}

[QModCore]
public class MyMod {
    [QModPatch]
    public static void Init() {
        if (AppDomain.CurrentDomain.GetAssemblies().Any(assembly => assembly.GetName().Name == "Straitjacket.Utility.VersionChecker")) {
            // Code in here only executes if VersionChecker is loaded
            var versionCheck = AccessTools.Method(
                "Straitjacket.Utility.VersionChecker:Check",
                new Type[] { typeof(string), typeof(string), typeof(Version), typeof(string) },
                new Type[] { typeof(MyJsonFile) });
            if (versionCheck != null) {
                // Code in here only executes if we found the VersionChecker.Check method
                versionCheck.Invoke(null, new object[] {
                    "https://github.com/<my-github>/<my-mod>/raw/master/version.txt" // URL where version can be tracked online,
                    "MyVersion", // the property in the .json file to get the version from, CANNOT BE NULL
                    null, // Current version of the mod, if null VersionChecker will figure it out
                    null // Display name of your mod for VersionChecker to use, or null to let VersionChecker figure it out
                });
            }
        }

        // apply harmony patches etc
    }
}
```