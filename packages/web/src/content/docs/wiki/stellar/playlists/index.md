---
title: Playlists
description: Explore Stellar’s audio CD mixes and download portable M3U tracklists for your own library.
sidebar:
  label: Overview
  order: 1
---

These mixes were sequenced for audio CD. Pick a title for the full running order and track times. Each M3U is a plain-text template for your own library. It contains no audio or links to recordings.

| Mix | Tracks | Listed time | M3U template |
|:---|---:|---:|:---|
| [ALICIA](/wiki/stellar/playlists/alicia/) | 18 | 75:03 | <a href="/wiki/stellar/playlists/alicia.m3u" download>alicia.m3u</a> |
| [x](/wiki/stellar/playlists/x/) | 22 | 78:57 | <a href="/wiki/stellar/playlists/x.m3u" download>x.m3u</a> |

Listen for oOoOO’s “Sedsumting” on both discs. On **ALICIA** it leads into Justice’s “D.A.N.C.E. (WWW)”. On **x** it lands between “Christmas Wrapping” and “rudolph”.

## Use a playlist

The M3Us contain track information and relative paths. You supply the audio.

1. Save each M3U in its own folder and create a `tracks` folder beside it.
2. Match your files to the tracklist. For example, **x** opens with Wu‐Tang Clan’s “Bring da Ruckus” at `tracks/01.flac`. If your file has a different name or format, edit that path in the M3U with a text editor. Keep each `#EXTINF` line with the path directly below it.
3. Open the M3U in a music player or follow the [mr-img audio CD guide](https://github.com/obrien-k/mr-img#make-an-audio-cd) to check the mix before burning.

Listed times add up the whole seconds in the playlist. Actual CD length depends on your audio files and CD frame boundaries.
