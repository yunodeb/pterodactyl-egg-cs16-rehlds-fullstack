
# Counter-Strike 1.6 – ReHLDS Full Stack

A complete Counter-Strike 1.6 server installation for Pterodactyl, powered by ReHLDS and an extensive plugin stack.

Designed for easy deployment, automated installation and a modern Counter-Strike 1.6 server environment.

## Features

- **ReHLDS** – Enhanced Half-Life Dedicated Server engine.
- **ReGameDLL_CS** – Enhanced Counter-Strike game DLL.
- **MetaMod-R** – MetaMod plugin loader.
- **AMX Mod X 1.10** – Server-side scripting framework.
- **ReAPI** – Extended ReHLDS and ReGameDLL functionality.
- **Reunion** – Steam and non-Steam client support.
- **ReChecker** – Resource integrity checking.
- **WHBlocker** – Wallhack detection and prevention.
- **ReAuthCheck** – Authentication checks.
- **ReVoice** – Voice communication improvements.
- **ReSemiclip** – Semiclip functionality.
- **HitBox Fix** – Hitbox improvements.

## Automatic Installation

The Egg automatically downloads and installs the required server components.

### Automatically Detected GitHub Releases

The following components use GitHub's latest release API during installation:

- ReHLDS
- ReGameDLL_CS
- MetaMod-R
- ReAPI
- Reunion
- ReChecker
- ReVoice
- ReSemiclip

New installations automatically retrieve the latest matching GitHub release available at installation time.

### Fixed Versions

| Component | Version |
|---|---|
| AMX Mod X | 1.10.0-git5391 |
| WHBlocker | 1.5.697 |
| ReAuthCheck | 0.1.6 |
| HitBox Fix | 2.0.3 |

## Configuration

| Variable | Default |
|---|---|
| Server Hostname | CS 1.6 ReHLDS |
| Default Map | de_dust2 |
| Max Players | 32 |
| VAC Port | 26900 |

The primary server port is managed directly by Pterodactyl.

## Requirements

- Pterodactyl Panel
- Linux Docker environment
- Internet access during installation
- SteamCMD-compatible server installation

## Installation

1. Download the Egg JSON file.
2. Open your Pterodactyl Panel.
3. Navigate to Nests and select your desired Nest.
4. Import the Egg.
5. Create a new server using the imported Egg.
6. Start the server and let the automatic installation complete.

## Verification

Use the following commands in the server console:

```text
meta list
amxx list
amxx modules
version
game version
```

## Important Notes

- GitHub-based components are updated according to the latest matching release available during installation.
- Automatically detected releases are not necessarily stable releases.
- Fixed-version components are not automatically updated.
- Reinstalling the server may retrieve newer component versions.
- Back up existing configurations before reinstalling.

## License

MIT License.
