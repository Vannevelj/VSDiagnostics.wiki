# New release? Here's a checklist:

* Update the NuGet specification to account for the next version.
* Update AssemblyInfo.cs to update the assembly.
* Verify the AppVeyor build succeeds.
* Create a release on Github.
* Push the new NuGet package.

# How do I create a local NuGet feed?

Right now, the generated nupkg file will be placed in the root. However if you want to put it in a different folder, simply create a local user environment variable called `NUGETLOCAL` with the value being the destination folder (surrounded with quotation marks). This is specified in more detail [here](http://www.vannevel.net/2015/06/22/generating-a-nuget-package-in-a-localized-directory-on-each-build/).
