# BotController

BotController is a SourceMod extension for creating fake clients controlled
entirely by your plugins. Instead of relying on the game's built-in bot AI, the
extension submits an empty user command for each bot every game frame.
SourcePawn plugins can then supply movement, view angles, buttons, and other
input through SourceMod's `OnPlayerRunCmd` forward.

Use it to write custom bot behavior, scripted players, or test clients.

## Installation

1. Download the archive for your server's operating system and SourceMod version
   (1.12 or 1.13) from
   [Releases](https://github.com/voided/sourcemod-botcontroller/releases).
2. Extract the archive into your game directory (for example, `tf/` on a TF2
   server) so its `addons/` directory merges with the existing SourceMod
   installation.
3. Compile and load a plugin that includes BotController. Use `sm exts list`
   in the server console to verify that BotController loaded.

Packages contain both supported server architectures. SourceMod automatically
selects the matching x86 or x64 extension for the server process. Metamod:Source
1.12 is required.

## Using BotController in a plugin

Add `#include <botcontroller>` to your SourcePawn plugin. The include is
provided in `addons/sourcemod/scripting/include/` in every release.

BotController provides one native:

```sourcepawn
native int BotController_CreateBot(const char[] botName);
```

It creates a fake client using the specified name and returns its client index.
If a bot cannot be created (for example, if the server has no open client slots),
the native raises a SourcePawn error.

Use the SDKTools `OnPlayerRunCmd` forward to set the bot's input each frame.
The following example registers an admin command, `sm_createbot`, to create a
bot that attempts to walk forward once alive.

```sourcepawn
#include <sourcemod>
#include <sdktools>
#include <botcontroller>

int g_BotUserId;

public void OnPluginStart()
{
    RegAdminCmd("sm_createbot", Command_CreateBot, ADMFLAG_GENERIC);
}

public Action Command_CreateBot(int client, int args)
{
    if (GetClientOfUserId(g_BotUserId) != 0)
        return Plugin_Handled;

    int bot = BotController_CreateBot("Example Bot");
    g_BotUserId = GetClientUserId(bot);

    return Plugin_Handled;
}

public Action OnPlayerRunCmd(int client, int &buttons, int &impulse,
                             float vel[3], float angles[3], int &weapon,
                             int &subtype, int &cmdnum, int &tickcount,
                             int &seed, int mouse[2])
{
    if (client != GetClientOfUserId(g_BotUserId) ||
        !IsClientInGame(client) || !IsPlayerAlive(client))
    {
        return Plugin_Continue;
    }

    buttons |= IN_FORWARD;
    vel[0] = 200.0;
    return Plugin_Continue;
}
```

- Use the game's normal team, class, and spawn mechanisms as needed.
  BotController does not choose a team or class or provide AI or pathfinding.
- Only modify commands for bots your plugin created. Track their user IDs rather
  than storing client indexes indefinitely, since indexes can be reused when
  players disconnect.
- Use normal SourceMod client functions, such as `KickClient`, to remove a bot
  when you are finished with it. Consider cleaning up your bots when your
  plugin unloads.

[SourcePawn API reference (`botcontroller.inc`)](scripting/botcontroller.inc)

## Supported games

| Engine | Linux and Windows |
| --- | --- |
| Team Fortress 2 (`tf2`) | x86, x64 |
| Counter-Strike: Source (`css`) | x86, x64 |
| Day of Defeat: Source (`dods`) | x86, x64 |
| Half-Life 2: Deathmatch (`hl2dm`) | x86, x64 |
| Source SDK 2013 (`sdk2013`) | x86 |
| Left 4 Dead (`l4d`) | x86 |
| Left 4 Dead 2 (`l4d2`) | x86 |
| Counter-Strike: Global Offensive (legacy dedicated server, `csgo`) | x86 |

## Building from source

Use AMBuild 2.2, a C++17 compiler (Clang 18 or newer on Linux), Metamod:Source
`1.12-dev`, the matching SourceMod branch (`1.12-dev` or `master`), and
the selected HL2SDK branches. Initialize SourceMod's `hl2sdk-manifests`,
`public/amtl`, and `sourcepawn` submodules first.

The [build workflow](.github/workflows/ci.yml) shows the dependency setup and
build commands. For a local Linux build with dependencies under `/path/to/deps`:

```sh
mkdir build
cd build
CC=clang CXX=clang++ python ../configure.py --enable-optimize \
  --sm-path=/path/to/deps/sourcemod \
  --mms-path=/path/to/deps/metamod-source \
  --hl2sdk-root=/path/to/deps
ambuild
```

Use `--sdks="tf2 css"` or `--sdks=present` to select engines and
`--targets=x86` or `--targets=x86_64` to select an architecture. Building both
architectures on Linux requires the multilib toolchain. Set
`--version MAJOR.MINOR.PATCH[.BUILD]` to override the version reported by the
extension. Build outputs are in `build/package/`. Linux CI uses Clang 22
and verifies that extensions do not export conflicting C++ runtime symbols;
run `python buildbot/verify_linux_symbols.py build/package` to make the
same check locally.
