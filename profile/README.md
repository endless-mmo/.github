# Endless

An isometric, multiplayer RPG written in Rust — authoritative server, Bevy client, shared rules crate.

All repositories are **private**. Everything builds from source with a normal Rust toolchain; the crates
depend on each other through sibling paths (`../endless-core`), so clone them side by side.

## Projects

| Repository | What it is |
| --- | --- |
| [endless-core](https://github.com/endless-mmo/endless-core) | Shared crate: grid types, wire messages (serde), RON content definitions and pure game rules. No Bevy, no networking. |
| [endless-server](https://github.com/endless-mmo/endless-server) | Headless authoritative game server (Bevy + bevy_quinnet, QUIC). SQLite persistence for accounts and characters. |
| [endless-client](https://github.com/endless-mmo/endless-client) | Bevy client: isometric tilemap, egui HUD, quinnet networking. |
| [endless-editor](https://github.com/endless-mmo/endless-editor) | Map editor that opens and saves `content/maps/*.ron` using the game's own renderer. |
| [endless-chat](https://github.com/endless-mmo/endless-chat) | Standalone QUIC chat service (map and global channels) kept off the game server. |
| [endless-bot](https://github.com/endless-mmo/endless-bot) | Headless scripted clients for soak and load testing of `endless-server`. |

## Layout

```
endless-core      shared types, content, rules
├── endless-server    authoritative game server
│   └── endless-bot       load / soak clients
├── endless-client    Bevy client
│   └── endless-editor    map editor (uses the client renderer)
└── (endless-chat)    standalone chat service
```

## Getting started

```bash
git clone git@github.com:endless-mmo/endless-core.git
git clone git@github.com:endless-mmo/endless-server.git
git clone git@github.com:endless-mmo/endless-client.git

cd endless-server && cargo run -- --port 7000 --content ../endless-core/content --db endless.db
cd ../endless-client && cargo run -- --name Alice --password secret1 --register
```

Each repository's README covers its own requirements, flags and test setup.
