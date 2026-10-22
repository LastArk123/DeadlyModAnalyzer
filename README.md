# DeadlyModAnalyzer

A PowerShell script for checking a Minecraft `mods` folder during a screenshare. It tells you which jars are the real published files and which ones need a closer look.

## What it does

1. **Launch check.** If Minecraft is running, it reads the `javaw.exe` command line and flags `-Dfabric.addMods`, which loads mods from outside the `mods` folder.
2. **Hash lookup.** It computes the SHA-1 of each jar and asks the [Modrinth API](https://docs.modrinth.com/api/) for that exact file. If Modrinth knows it, the jar is **verified**.
3. **Fallback matching.** If the hash is unknown, it tries the mod id from the jar's metadata, then the filename. Those results are labelled *close match* or *latest version*, and a size difference from the release is reported as an integrity mismatch.
4. **Signature scan.** Jars that could not be verified, and verified ones too, are searched for strings from a list of known cheat-client class and module names.
5. **Download origin.** On Windows it reads the `Zone.Identifier` stream to show where a file was downloaded from (Modrinth, Discord, MEGA and so on).

## Run it

Windows, PowerShell 5.1 or newer. It needs internet access for the Modrinth lookups.

```powershell
powershell -ExecutionPolicy Bypass -File .\DeadlyModAnalyzer.ps1
```

Enter a mods folder path, or press Enter for `%APPDATA%\.minecraft\mods`.

## Reading the results

A signature match is a lead, not proof. The scan looks for strings inside the jar, and some entries in the list are ordinary words (`Velocity`, `Reach`, `Friends`, `Flight`, `Discord`). Legitimate mods can trigger them. Check the flagged file before making a decision about a player.

An unverified mod is not automatically a bad one. It may just be missing from Modrinth.

## Credits

Based on earlier work by Hadron, TonyNoh and YarpLetapStan. Combined and extended by Deadly.
