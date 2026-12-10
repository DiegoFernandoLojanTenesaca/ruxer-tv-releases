<p align="center"><img src="docs/ruxer-512.png" width="140" alt="Ruxer TV logo"></p>

<h1 align="center">Ruxer TV</h1>

<p align="center">Live TV, movies, series and radio for Windows, in one light native app</p>

<p align="center"><b>English</b> · <a href="README.es.md">Español</a></p>

<p align="center"><a href="https://github.com/DiegoFernandoLojanTenesaca/ruxer-tv-releases/releases/latest"><b>Download the latest version for Windows</b></a></p>

<table align="center">
  <tr>
    <td align="center"><b>13,000+</b><br><sub>live channels</sub></td>
    <td align="center"><b>67,000+</b><br><sub>radio stations</sub></td>
    <td align="center"><b>580+</b><br><sub>movies and series</sub></td>
    <td align="center"><b>~60 MB</b><br><sub>memory at rest</sub></td>
  </tr>
</table>

## Highlights

- **Home that follows you:** a featured carousel and rows like Because you watched, Just added, Top rated, three genres a day and Short movies for tonight
- **Explore:** every genre and collection as a card, with filters and four ways to sort
- **Rich details:** HD backdrops, title logos, IMDb rating, genres, director and cast
- **Live TV:** channels from around the world without repeats, a live preview, and pause and rewind up to 30 minutes
- **Radio:** stations by country with 13 genres, an alarm and a sleep timer
- **Your own sources:** M3U lists and Xtream accounts
- **Player:** inside the window with hardware decoding, audio and subtitle options, a mini player and a floating window
- **Profiles:** each with its favorites, lists, history, theme and language; a Kids profile with a PIN
- **Your look:** eight themes, six Home layouts and 145 backgrounds
- **Keyboard, mouse or gamepad**, in Spanish or English
- **Light:** written in Rust, no browser inside, about 60 MB of memory at rest

<table>
  <tr>
    <td width="50%"><img src="docs/radio.jpg" alt="Radio in rows by country, with every station as a record"></td>
    <td width="50%"><img src="docs/ajustes.jpg" alt="Settings on Appearance with the themes and the Home layouts"></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/fondos.jpg" alt="Backgrounds with the one on screen and the style cards"></td>
    <td width="50%"><img src="docs/rendimiento.jpg" alt="Performance with 62 MB of memory and under 1 % of processor"></td>
  </tr>
</table>

## Install

1. Download `ruxer-tv-<version>-setup.exe` from the [latest release](https://github.com/DiegoFernandoLojanTenesaca/ruxer-tv-releases/releases/latest)
2. Open it. It installs for your user in `%LOCALAPPDATA%\Programs\Ruxer TV`, without admin rights, with a Start menu shortcut
3. The installer is not signed, so Windows SmartScreen warns the first time: **More info > Run anyway**

## Updates

- A few seconds after opening, the app checks this repository for a new version and asks before installing it, showing what is new
- **Update now** downloads it, checks its SHA-256, installs it on top and opens the app again
- Settings > About > Check for updates looks whenever you want
- Profiles, favorites and settings are kept: they live in `%APPDATA%\Ruxer TV`, outside the program folder

## Requirements

- Windows 11 x64
- An internet connection to load the catalog (after that, the app opens with what it saved)

## Privacy

No account, no telemetry, no local servers or open ports. The update check only asks GitHub for the latest version.

<p align="center"><a href="https://slint.dev"><img src="made-with-slint.svg" height="48" alt="Made with Slint"></a></p>
