# Flatpak for DuckStation

To comply with the CC-BY-NC-ND-4.0 and PolyForm-Strict-1.0.0 license of the project, the AppImage is used instead of compiling the project. 

## Installation

1. [Set up Flatpak](https://www.flatpak.org/setup/)

2. Install DuckStation from [Flathub](https://flathub.org/apps/details/org.duckstation.DuckStation)

`flatpak install -y org.duckstation.DuckStation`

3. Run DuckStation

`flatpak run org.duckstation.DuckStation`

To uninstall: `flatpak uninstall -y org.duckstation.DuckStation`

## Build

The `flatpak-builder` package is required.

- Install the SDK

`flatpak install org.freedesktop.Platform/x86_64/26.08 org.freedesktop.Sdk/x86_64/26.08`

- Build DuckStation

`flatpak run org.flatpak.Builder --user --install --force-clean build-dir org.duckstation.DuckStation.yml`
