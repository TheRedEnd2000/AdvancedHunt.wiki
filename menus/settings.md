# Settings Menu

The modern plugin does not expose a standalone `/advancedhunt settings` command. Settings are split between:

- Global configuration in `config.yml`
- Collection-level options inside the collection editor

## Collection-Level Settings Exposed In The Menu

Depending on the collection and editor context, the settings area can expose:

- Enabled or disabled state
- ACT rule access
- Progress reset schedule access
- Reward configuration access
- Single-finder behavior
- Delete handling
- Hide when not available
- Default treasure reward preset actions
- Bulk preset override actions

## What Is Not On This Page

These are global config topics, not collection editor settings:

- Updater behavior
- Storage backend selection
- Particle settings
- Global sound definitions
- Firework palette configuration
- Hint minigame configuration

See [Configuration](../Configuration) for those settings.

## Current Limitation

The collection editor exposes a hide-after-found style control in the UI, but that path is currently marked in development. Do not treat it as a finished documented feature.
