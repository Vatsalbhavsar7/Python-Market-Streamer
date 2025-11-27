# Multi-Instrument Market Data Relay System (Python + PyQt5 + Socket Streaming)

A complete real-time multi-instrument market data system built using Python.
It includes:

✔ Dummy Exchange Market Data Generator
✔ Relay Server with GUI
✔ Subscriber Client with Live Plotting
✔ Optional Database Logging
✔ Time-Based Auto Connect/Disconnect Logic
✔ Multi-Expiry Management
✔ Works on LAN (Local Network)

This project simulates live exchange broadcast and allows multiple subscribers to listen, visualize, and analyze the live feed.

🚀 Project Modules
Module	Purpose
dummy_server.py	Simulates exchange market feed and streams JSON/protobuf style tick data over multiple ports. 

dummy_server


relay_server.py	Reads streams from dummy server, processes, stores (optional DB), and rebroadcasts to subscribers. Includes PyQt5 GUI. 

relay_server


subscriber.py	GUI client that connects to broadcast ports and renders real-time Price, IV, Straddle, Volume graphs using PyQtGraph. 

subscriber

🧱 Architecture Overview
     ┌──────────────────┐
     │  Dummy Server    │  (multi-port feed for each expiry)
     └───────┬──────────┘
             │ SOCKET STREAM
             ▼
     ┌──────────────────┐
     │   Relay Server   │  (DB + Decode + Rebroadcast)
     └───────┬──────────┘
             │ MULTICAST / SOCKET
             ▼
     ┌──────────────────┐
     │   Subscribers    │ (Graphs + Controls)
     └──────────────────┘


🖥 Screenshots
<img width="1920" height="1080" alt="Screenshot 2025-11-27 101805" src="https://github.com/user-attachments/assets/70152df9-ec47-4153-b1d6-1a00bec2ec89" />
<img width="1920" height="1080" alt="Screenshot 2025-11-27 101730" src="https://github.com/user-attachments/assets/dc5f80f6-f946-41e0-aed2-eb92fe884f93" />
<img width="1920" height="1080" alt="Screenshot 2025-11-27 101710" src="https://github.com/user-attachments/assets/d1721f29-e758-4400-83d0-fe0d21c04048" />
<img width="1920" height="1080" alt="Screenshot 2025-11-27 101834" src="https://github.com/user-attachments/assets/85cdb2e2-7d75-4266-9663-f870f82692ca" />


⚙️ Features

Multi-instrument & multi-expiry support

Automatic connection based on market schedule

Reconnect logic for unstable networks

JSON + fallback protobuf decoding

Live plot with separate tabs:

Price

Volatility (IV)

Straddle

Base Price

Toggle visibility per expiry

Auto-color assignment

GUI data status LEDs:

Connected

Receiving Data

Market Open/Closed indicator

Optional MySQL storage (raw + decoded values)

▶️ How to Run
Step 1 — Start Dummy Feed (Simulated Market)
python dummy_server.py

Step 2 — Start Relay Server (GUI)
python relay_server.py


Use GUI buttons to start broadcasting.

Step 3 — Start Subscriber (GUI)
python subscriber.py


Launch plot windows for any instrument.

📍 Use-Cases

✔ Testing algorithm latency over LAN
✔ Local exchange streaming simulation
✔ Strategy visualization
✔ Multi-feed analysis research environment

🧑‍💻 Future Enhancements (Roadmap)

WebSocket broadcast mode

REST endpoint for last ticks

Frontend dashboard (React + Websocket)

Strategy plugin support
