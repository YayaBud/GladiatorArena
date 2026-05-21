# Gladiator Arena

![Gladiator Arena battle scene](PvP_BlockChain/Resources/Images/Background/arena.jpg)

Gladiator Arena is a hybrid project: a native SFML fighting game paired with an on-chain backend for character ownership, battle rewards, weapons, currency, trophies, and marketplace listings.

## Repository map

- `PvP_BlockChain/` - Main C++/SFML game client. This is the supported client.
- `blockchain/` - Hardhat contract project. The core contracts live in `contracts/GladiatorArenaSystem.sol`.
- `node_bridge/` - Express bridge that signs transactions with a deployer key for local demos.
- `web/` - Static download page for packaged builds.
- `GladiatorSFML/` - Experimental ImGui + SFML menu shell. It is not wired into the bridge or the main game loop.

## What is wired today

- Local two-player combat is implemented in `PvP_BlockChain`.
- Wallet addresses entered on the main menu are used as `player1` and `player2` during battle settlement.
- Optional character token IDs can be entered on the main menu and are forwarded as `winnerCharacterId`, allowing the bridge to call `recordVictory` for the winning gladiator.
- Post-match settlement flows from the game to `POST /mintNFT` on the bridge and then to `BattleArena.settleBattle` on-chain.
- The in-game store has demo bridge actions for health, currency, and weapon minting, while offline upgrades stay local-only.
- Marketplace list/buy endpoints exist in the contracts and bridge API, but they are not exposed in the SFML UI.

## Bridge configuration

The client reads optional JSON from `Resources/bridge_config.json`. The search path includes the working directory and `PvP_BlockChain/` itself, so the file can live alongside the executable or in the project resources folder. If the file is missing, the client falls back to local bridge defaults.

Copy the example config and edit it as needed:

- [`PvP_BlockChain/Resources/bridge_config.example.json`](PvP_BlockChain/Resources/bridge_config.example.json) -> `Resources/bridge_config.json`

Supported keys:

- `baseUrl` - for example `http://localhost:3000`
- `mintPath` - default `/mintNFT`
- `weaponName` - string sent in the battle settlement JSON for metadata and display

## How it fits together

1. The SFML game runs locally and resolves a match.
2. The winner confirms settlement in the client.
3. The client posts JSON to `node_bridge` using the URL from `bridge_config.json`.
4. The bridge calls `BattleArena.settleBattle` on-chain.
5. `BattleArena` mints arena currency, mints a trophy NFT, and optionally calls `GladiatorCharacter.recordVictory` when `winnerCharacterId` is set.

## Local setup

### 1. Blockchain

```powershell
cd blockchain
copy .env.example .env
npm install
npm run compile
npm test
```

Start a local chain in a separate shell if needed, then deploy:

```powershell
npm run deploy:local
```

That writes `blockchain/deployments.generated.json` and `node_bridge/contracts.generated.json` when the destination is writable.

### 2. Bridge

```powershell
cd node_bridge
copy .env.example .env
npm install
npm start
```

### 3. Game client

```powershell
cd PvP_BlockChain
cmake -S . -B build
cmake --build build --config Release
```

Run the built executable with the `Resources/` folder beside it, or from a directory where `findResourcePath` can resolve `Resources/`.

## Platform notes

- HTTP in the game is implemented with WinHTTP in `PvP_BlockChain/http_client.cpp`.
- Non-Windows builds can still compile, but bridge calls return an error string unless you add a portable HTTP backend.

## Security note

The bridge marketplace endpoints accept raw private keys. That is acceptable only for a local private-chain demo. A production deployment should move those actions to user-signed wallet transactions instead of server-side key handling.

Battle settlement from the game is also server-signed via `PRIVATE_KEY` on the bridge, so it should be treated as a local-testing pattern rather than a production design.
