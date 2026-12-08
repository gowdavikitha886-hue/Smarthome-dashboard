# Smarthome-dashboard
# HomeHub: Smart Home Automation System

A web dashboard to control IoT devices and schedule automation tasks.

## Features
- Secure sign-in (demo: admin/admin123, guest/guest123)
- Control lights, AC, fan, door lock, TV and water heater
- Live temperature, humidity and power readings
- Camera view with snapshots
- Scheduled automations (turn a device on/off at a set time)
- Activity log, responsive UI, light/dark theme

## Tech stack
- Front end: HTML, CSS, JavaScript (single file, `smart-home.html`)
- Backend (Raspberry Pi): Python, Flask, paho-mqtt, SQLite

## Run the front end
Open `smart-home.html` in a browser.

## Run the backend
pip install flask paho-mqtt
python app.py   # serves the API on port 5000, publishes to MQTT topics home/<device>/set

## Architecture
Browser UI → Flask REST API → MQTT broker (Mosquitto) → ESP32 / IoT devices

## Notes
The demo front end stores its state in the browser's localStorage in place of SQLite. The demo login is client-side only, so add server-side authentication before using it on a real network.
