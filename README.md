# MultiplayerCore (Steam/PC-Only) [![Build](https://github.com/Morthos304/MultiplayerCore/workflows/Build/badge.svg?branch=main)](https://github.com/Morthos304/MultiplayerCore/actions?query=workflow%3ABuild+branch%3Amain)

A Beat Saber mod that implements core custom multiplayer functionality. This is a core mod and requires a custom server mod (and matching server) to support custom multiplayer features.

## Beat Saber 1.44.1 Port

This fork targets **Beat Saber `1.44.1`** (the final pre-URP Unity 6 build, which fixes the AMD RDNA wall rendering bug present on `1.40.8`), based on upstream [Goobwabber/MultiplayerCore](https://github.com/Goobwabber/MultiplayerCore) (`dev-1.42.0`, MIT License).

* **Recommended Pairing**: Use with **[BeatUpClient 0.18.1](https://github.com/rcelyte/BeatUpRcelyte/releases)** (`1.42.0–1.44.1`, e.g., `master.battletrains.org`). `BeatUpClient` automatically suppresses overlapping lobby/server patches while keeping `MultiplayerCore`'s BeatSaver custom-song auto-downloading and entitlement checking active.
* **What Changed for `1.44.1`**:
  * `MultiplayerCore/manifest.json`: Updated `gameVersion` to `1.44.1`.
  * `MultiplayerCore/MultiplayerCore.csproj`: Added `Microsoft.NETFramework.ReferenceAssemblies.net472` and `Publicize="true"` on `GameInit`.
  * `MultiplayerCore/Networking/MpPacketSerializer.cs`: Implemented `INetworkPacketProcessor<IBeatSaberConnectedPlayer>.PacketProcessedHandler`.
  * `MultiplayerCore/Patches/MainSystemBinderPatch.cs`: Switched static attacher transpilers to `OpCodes.Call` and updated `PlayerSessionProviderAttacher` to `FromBinderNonGeneric`.
  * `MultiplayerCore/Patches/GraphAPIClientPatch.cs`: Switched static `SendAsync` transpiler call to `OpCodes.Call` and added the `HttpClient` argument.
  * `MultiplayerCore/Patches/NoLevelSpectatorPatch.cs`: Returned `true` on the `_playersDataModel == null` fallback for `BeatUpClient` compatibility.

## Installation
1. Ensure you have the [required mods](https://github.com/Morthos304/MultiplayerCore#requirements) installed (and [BeatUpClient 0.18.1](https://github.com/rcelyte/BeatUpRcelyte/releases) if connecting to BeatUpServer).
2. Download the `MultiplayerCore` zip listed under `Assets` **[Here](https://github.com/Morthos304/MultiplayerCore/releases)**.
   * Optionally, development builds are available under `Artifacts` **[Here](https://github.com/Morthos304/MultiplayerCore/actions?query=workflow%3ABuild+branch%3Amain)** (pick the topmost successful build; you must be signed into GitHub to download workflow artifacts).
3. Extract the zip file to your Beat Saber game directory (the folder `Beat Saber.exe` is in).
   * `MultiplayerCore.dll` (and `MultiplayerCore.pdb` if present) should end up in your `Plugins` folder (**NOT** inside `Beat Saber_Data`).
4. **Optional**: Edit `Beat Saber IPA.json` (in your `UserData` folder) and change `Debug` -> `ShowCallSource` to `true`. This enables BSIPA to include file and line numbers from the `.pdb` file when errors occur.

Check out [related mods](https://github.com/Morthos304/MultiplayerCore#related-mods) for compatible custom multiplayer servers and extensions.

## Requirements
Match `MultiplayerCore/manifest.json` (`1.44.1`):
* BSIPA `^4.3.3`
* SongCore `^3.15.2`
* BeatSaverSharp `^3.4.5`
* SiraUtil `^3.1.12`
* BeatSaberMarkupLanguage `^1.12.0`
* System.IO.Compression `^4.6.57`
* System.IO.Compression.FileSystem `^4.7.3056`

## Reporting Issues
* For issues specific to this `1.44.1` build, open an issue on the `Issues` tab of [Morthos304/MultiplayerCore](https://github.com/Morthos304/MultiplayerCore/issues) (please do not report `1.44.1` unofficial-build issues to upstream [Goobwabber/MultiplayerCore](https://github.com/Goobwabber/MultiplayerCore) unless reproduced on an official build).
* Include in your issue:
  * A detailed explanation of your problem (videos/screenshots help)
  * **Important**: The log file from the session where the issue occurred (restarting the game rotates `_latest.log`), found at `Beat Saber\Logs\_latest.log`.

## For Other Modders
How do I send and receive packets???
ok just do this
oh yeah also you have to register the packet before you send it!!!!
```cs
// ok cool wanna make a packet?
public class WhateverTheFuckPacket : MpPacket {
    public override void Serialize(NetDataWriter writer)
    {
        // write data into packet
    }

    public override void Deserialize(NetDataReader reader)
    {
        // read data from packet
    }
}

// ok cool wanna send it and receive it now?
public class WhateverTheFuckManager : IInitializable, IDisposable
{
    [Inject]
    private readonly MpPacketSerializer _packetSerializer;

    public void Initialize()
        => _packetSerializer.RegisterCallback<WhateverTheFuckPacket>(HandlePacket);

    public void Dispose()
        => _packetSerializer.UnregisterCallback<WhateverTheFuckPacket>();

    public void Send()
    {
        // send (you can do this from anywhere really that the game can handle it but i prefer to do it here)
        _multiplayerSessionManager.Send(new WhateverTheFuckPacket());
    }

    public void HandlePacket(WhateverTheFuckPacket packet, IConnectedPlayer player)
    {
        // handle that shit fam 
    }
}
```

## Contributing
Anyone can feel free to contribute bug fixes or enhancements to MultiplayerCore. Please keep in mind that this mod's purpose is to implement core functionality of modded multiplayer, so we will likely not be accepting enhancements that fall out of that scope. GitHub Actions for Pull Requests made from GitHub accounts that don't have direct access to the repository will fail. This is normal because the Action requires a `Secret` to download dependencies.
### Building
Visual Studio 2022 (or `.NET 8 SDK`) with [BeatSaberModdingTools](https://github.com/Zingabopp/BeatSaberModdingTools) / `BeatSaberDir` configured is the recommended build environment.
1. Check out the repository
2. Open `MultiplayerCore.sln` (or run `dotnet build MultiplayerCore/MultiplayerCore.csproj -c Release -p:BeatSaberDir="Full\Path\To\Beat Saber"`)
3. In Visual Studio, right-click the `MultiplayerCore` project, go to `Beat Saber Modding Tools` -> `Set Beat Saber Directory`
   * Or manually create a `MultiplayerCore.csproj.user` file to set the location of your Beat Saber `1.44.1` install:

**Example csproj.user File:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<Project ToolsVersion="Current" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
  <PropertyGroup>
    <BeatSaberDir>Full\Path\To\Beat Saber</BeatSaberDir>
  </PropertyGroup>
</Project>
```

## Donate
You can support upstream development of MultiplayerCore (Goobwabber) at:
* https://www.patreon.com/goobwabber
* https://ko-fi.com/goobwabber

## Related Mods
* [BeatUpClient (BeatUpRcelyte)](https://github.com/rcelyte/BeatUpRcelyte) — Recommended server client for `1.42.0–1.44.1`
* [MultiplayerExtensions](https://github.com/Goobwabber/MultiplayerExtensions)
* [BeatTogether](https://github.com/BeatTogether/BeatTogether)
