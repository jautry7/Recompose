# Recompose

> *This readme was written by a human and is intended to be read by humans :)*

![screenshot](docs/screenshot.png)

Recompose is a simple app that can reconstruct an `.icon` document from the compiled asset catalog of a macOS app. Just drag and drop any macOS app into Recompose and it will locate the app's icon and reconstruct it as a fully editable Icon Composer document. You can also drag and drop a compiled asset catalog (`Assets.car` file) directly into Recompose for the same effect.

[Download Recompose](https://github.com/jautry7/recompose/releases/latest)

## Notes and callouts

- **Recompose cannot perfectly reconstruct the icon document as originally authored:** Because compilation can discard, transform, or specialize the icon data, the original `.icon` can never be perfectly recovered. The reconstruction pipeline is considered mature and has been heavily validated (by humans), but perfect fidelity is not guaranteed.
- **Recompose is not signed:** This is an open-source hobby project, so Recompose is distributed as an unsigned app. The first time you open it, macOS will say it cannot verify the app as safe (I promise it is); you'll need to allow it from the "Privacy & Security" panel in System Settings.
- **Recompose relies on private APIs which may break between releases:** Recompose uses private CoreUI interfaces and undocumented Apple behavior, so results may vary or break with later macOS releases. The app was built and tested against frameworks present in macOS Golden Gate 27; reconstruction of Tahoe-era icons are supported, but running the app itself on macOS Tahoe is currently not supported and WIP.

## How it works

When an app is built and compiled for distribution, the original Icon Composer document created by the developer is compiled into the app's asset catalog (`Assets.car` file) as an `IconImageStack` asset. Recompose reverses that process by identifying the `IconImageStack` asset(s) within the compiled catalog and then reassembling the underlying layer stack and rendering annotations into an editable `.icon` file.

Recompose accepts `.car` files directly, but you can also drag and drop an app directly into Recompose and it will use the standard asset catalog at `Contents/Resources/Assets.car`.

If multiple `IconImageStack` assets are present in the catalog, Recompose will offer a dropdown to save each of the assets it finds.

Note that not all apps use Icon Composer documents for their icon, so Recompose will not work for every app:

- If an asset catalog contains the traditional bitmap icon set that was standard for Mac apps prior to 2025, Recompose will explain that this icon format was found but cannot be reconstructed into an Icon Composer document.
- If an asset catalog does not contain any app icon, or if an app doesn't contain an asset catalog at all, Recompose will report that no icon was found.

## Command-line interface

Recompose includes a command-line tool at `Recompose.app/Contents/Helpers/recompose`.

### Usage:

```text
recompose Assets.car [--asset NAME] [--output OUTPUT.icon] [--generation 26|27]
recompose reconstruct Assets.car [--asset NAME] [--output OUTPUT.icon] [--generation 26|27]
recompose extract Assets.car [--asset NAME] [--output DIRECTORY]
recompose assemble DIRECTORY [--output OUTPUT.icon] [--generation 26|27]
recompose list Assets.car [--json]
```

When an asset catalog contains one icon stack, it is selected automatically. Multiple icon stacks can be selected interactively or with `--asset NAME`. Reconstruction uses the earliest compatible document specification unless `--generation` supplies an explicit version.

See the [complete command-line reference](docs/cli.md) for details.

## Why?

Recompose began as an experiment when I discovered that the flattened renditions of an app's icon stored in `Assets.car` were still being rendered in the Tahoe-era Liquid Glass style, even on macOS 27 Golden Gate. This meant the platform offered no static asset of an app's icon in the new Golden Gate-era rendering style. For my own curiosity, I wanted to look into how I could inspect these gorgeous new icons in high resolution... la di da di da, a few Figma explorations and a few million Codex tokens later, and now here we are.

This is a hobbyist project made by someone who loves iconography on the Mac, intended for design lovers to inspect and admire the nuanced design details of modern Mac icons; **please do not use Recompose to plagiarize another developer's icon.**
