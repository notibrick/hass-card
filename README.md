# NotiBrick — Home Assistant Lovelace Card

> Under construction.

A Lovelace card to control your NotiBrick on-air sign from Home Assistant. This repo reserves the slug; source will land here once the card is built.

When ready, the card will follow [HACS](https://hacs.xyz/) conventions so it can be installed via the community store.

## What it'll do (planned)

- One-tap toggle for the on-air sign on any Lovelace dashboard.
- Live state mirroring (reads the `notibrick/<device-uuid>/toggle` MQTT topic the broker already publishes).
- Optional auto-flip from a Home Assistant automation (e.g. when a calendar event starts).

## How to control NotiBrick today, without this card

While the card is in flight, you can already drive NotiBrick from Home Assistant by publishing to MQTT directly — the broker config and an example HA package live in [notibrick/notibrick](https://github.com/notibrick/notibrick) under `homeassistant/notibrick_has/`.

## Related repos

Part of the [NotiBrick](https://github.com/notibrick) family:
- [notibrick/notibrick](https://github.com/notibrick/notibrick) — backend, frontend, MQTT broker
- [notibrick/firmware](https://github.com/notibrick/firmware) — ESP32 sketch
- [notibrick/desktop-watcher](https://github.com/notibrick/desktop-watcher) — macOS/Windows auto-toggle
- [notibrick/browser-extension](https://github.com/notibrick/browser-extension) — Chrome/Edge toggle

## License

MIT — see [LICENSE](LICENSE).
