# Snake Royale

Snake Royale is a real-time, two-player arena game built with Python and Pygame. Challenge another player, dodge obstacles, and collect pies to recover health. Other players can watch the match live and cheer for either side.

Built for **EECE 350 – Computing Networks** at the American University of Beirut.

## Screenshots

### Multiplayer lobby

![Snake Royale lobby showing the Game Option and Players buttons and the selected snake color](docs/screenshots/lobby.webp)

### Live match

![Two snakes in the arena with obstacles, a collectible pie, health bars, and a match timer](docs/screenshots/gameplay.webp)

## Run locally

Use Python 3.10 or newer. Run these commands from the directory containing `server.py`, `client.py`, and `assets/`. In the original project layout, this is the `Snake_Royal/` folder.

1. Install Pygame on each computer that will run a client.

   ```bash
   python -m pip install pygame
   ```

2. Start the server in a terminal and leave it running. This example uses TCP port `5050`.

   ```bash
   python server.py 5050
   ```

3. Open a separate terminal for each player and start the client.

   ```bash
   python client.py
   ```

4. Enter the server address and port in each client. Use `127.0.0.1` if the client runs on the server computer. From another computer on the same local network, use the server computer’s LAN IPv4 address. Use the same port for all clients.
5. Register a different username in each window. In the lobby, open **Players**, select the other player, and click **Challenge**. The match begins after the other player accepts and the countdown ends.

For a quick local demo, run one server and two client windows on the same computer. Open a third client with a different username to try spectating.

## Controls and rules

- **Movement.** Use **W** to move up, **A** to move left, **S** to move down, and **D** to move right. Change your movement keys and snake color under **Game Option** in the lobby.
- **Health.** Each snake starts with 50 HP. A pie restores 10 HP, and collisions can cost 5 HP. The match ends when a snake reaches zero health. If the 120-second timer runs out, the player with more health wins. Equal health at timeout is a draw.
- **Crown.** A purple power pie appears after five regular pies. Collect it to gain the crown, which makes the other snake take damage when the two snakes collide. The crown expires after three more regular pies are collected.
- **Chat and spectating.** Select a player in the lobby to open a direct chat. Select a player in an active match and click **Spectate** to watch. Spectators can cheer for either player.

## How it works

The server runs the simulation at five ticks per second and determines movement, collisions, health, and match results. Player clients send direction inputs. Players and spectators receive the same authoritative match state, which the Pygame client renders.

The client and server exchange UTF-8 JSON over TCP. Each message starts with a four-byte length field so the receiver can reconstruct complete messages from the TCP byte stream. The server handles each connected client in its own thread and runs the active match in a separate loop.

| File | Responsibility |
| --- | --- |
| `server.py` | TCP connections, registration, lobby, challenges, chat routing, and match broadcasts |
| `game_engine.py`, `models.py`, `constants.py` | Game rules, state, collision handling, power-ups, and results |
| `protocol.py` | Message types, JSON encoding, and TCP framing |
| `client.py`, `network.py`, screen modules | Pygame interface, input handling, and background network reception |

## Team

- **Marc-Anthony Bou Mikhael** — Game engine and state rules
- **Maher Karam** — Server and network protocol
- **Alexandre Yammine** — Client interface, lobby, customization, and results screens
