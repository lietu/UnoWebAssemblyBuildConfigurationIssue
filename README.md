Created with

```shell
dotnet new unoapp -o UnoWebAssemblyBuildConfigurationIssue -preset "recommended" -platforms "android" -platforms "wasm" -platforms "desktop" -ci "github" -theme "fluent" -http "none" -tests "unit" -tests "ui" -id "com.companyname.Example"
```

Out of the box if you attempt to run `UnoWebAssemblyBuildConfigurationIssue (WebAssembly)` configuration in Rider you get an error like this after build:

```
/usr/share/dotnet/dotnet /home/lietu/src/UnoWebAssemblyBuildConfigurationIssue/UnoWebAssemblyBuildConfigurationIssue/bin/Debug/net9.0/UnoWebAssemblyBuildConfigurationIssue.dll
A fatal error was encountered. The library 'libhostpolicy.so' required to execute the application was not found in '/home/lietu/src/UnoWebAssemblyBuildConfigurationIssue/UnoWebAssemblyBuildConfigurationIssue/bin/Debug/net9.0/'.
Failed to run as a self-contained app.
  - The application was run as a self-contained app because '/home/lietu/src/UnoWebAssemblyBuildConfigurationIssue/UnoWebAssemblyBuildConfigurationIssue/bin/Debug/net9.0/UnoWebAssemblyBuildConfigurationIssue.runtimeconfig.json' was not found.
  - If this should be a framework-dependent app, add the '/home/lietu/src/UnoWebAssemblyBuildConfigurationIssue/UnoWebAssemblyBuildConfigurationIssue/bin/Debug/net9.0/UnoWebAssemblyBuildConfigurationIssue.runtimeconfig.json' file and specify the appropriate framework.

Process finished with exit code 131.
```

The obvious issue to note there seems to be that it says `bin/Debug/net9.0` not `bin/Debug/net9.0-browserwasm`.

So I tried to edit the run/debug configuration and changed the target framework to `net9.0-browserwasm` (and configured my default browser to Chromium as Rider doesn't seem to like Firefox as the default browser for some reason).

![img.png](img.png)

Afterwards attempts to run the project work fine, but the configuration doesn't seem to want to stick.

However, if I edit [UnoWebAssemblyBuildConfigurationIssue/Properties/launchSettings.json](UnoWebAssemblyBuildConfigurationIssue/Properties/launchSettings.json) and add `"compatibleTargetFramework": "browserwasm"` to the WebAssembly target, and restart Rider, clicking "Run" just works.

And it seems the configuration in Rider is not needed at all if I just keep the `launchSettings.json` change.
