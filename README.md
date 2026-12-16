# Gỏi Cuốn Rush Windows playtest

Public offline playtest builds of **Gỏi Cuốn Rush** for Windows x64, delivered through the EXPLe Arcade launcher.

[Playtest releases](https://github.com/GeorgeQLe/goi-cuon-rush-downloads/releases) · [Play in the browser](https://goi-cuon-rush.vercel.app)

## Install

Install and play from the **EXPLe Arcade** launcher, which downloads, verifies and updates this game. The releases here are the launcher's feed: one prerelease per build (`goi-cuon-rush-<buildId>`, a manifest plus chunked packs) and a channel release (`goi-cuon-rush-channel-playtest`) holding the pointer the launcher reads. They are not a standalone installer. No internet connection is required to play once installed.

## Known issues

This is an **unsigned early playtest**. On PCs with **Windows Smart App Control** turned on (the default on many new Windows 11 installs), the unsigned `GoiCuonRush.exe` may be blocked with "An Application Control policy has blocked this file" until builds are signed. Windows may also show a SmartScreen prompt.

Your stars and coins are saved in `%APPDATA%\Gỏi Cuốn Rush`; browser saves are separate.
