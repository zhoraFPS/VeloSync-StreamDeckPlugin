# VeloSync Stream Deck Plugin

Control your VeloSync FACEIT overlay directly from your Elgato Stream Deck. Show/hide overlays, display live ELO, view match status, and automate OBS scenes.

## Installation

1. Download the latest `VeloSync.streamDeckPlugin` file from the [Releases](https://github.com/zhoraFPS/VeloSync-StreamDeckPlugin/releases) page or the root of this repository.
2. Double-click the file to install it to your Stream Deck software.
3. Confirm the installation in the Stream Deck app.

## Setup

Once installed, you need to connect your VeloSync account:

1. Drag any VeloSync action (e.g., "ELO Display") to a key on your Stream Deck.
2. Click the key to open the Property Inspector.
3. You will see a "Get Started" wizard.
4. Follow the on-screen instructions to enter your API Key.
   - You can get your API Key from your [VeloSync Dashboard](https://velosync.vercel.app/dashboard/streamdeck).

## Features

### Overlay Controls
- **Toggle Overlay:** Switch the overlay visibility on/off.
- **Show Faceoff:** Display the match lineups and faceoff screen.
- **Show Outro:** Display the match results screen.
- **Hide Overlay:** Instantly hide the overlay.

### Live Stats
- **ELO Display:** Shows your current FACEIT ELO and updates in real-time.
- **Match Status:** Indicates if you are currently IDLE or LIVE in a match.
- **Session Stats:** View today's Win/Loss record and ELO change.
- **Win Prediction:** See the win probability for your current match.

### Automation
- **OBS Scene Switcher:** Automatically switch scenes in OBS based on your match status (e.g., switch to "In-Game" when a match starts).
- **Opponent Scout:** One-click opponent analysis.

## Support

If you encounter issues or have feature requests, please open an issue in this repository.