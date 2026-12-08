*⌂* HomeHub

# Your whole home, one dashboard.

Control lights, climate and locks, watch your cameras and schedule automations from anywhere.

- ✓ Live switches and sensors
- ✓ Camera monitoring
- ✓ Time-based automation

## Welcome back

Sign in to manage your home

Username Password

Demo accounts: **admin** / **admin123** · **guest** / **guest123**

*⌂* HomeHub

## Dashboard

### Devices

**📹 Live camera (your device)**

DEMO FEED

If camera access is blocked, a simulated front-door feed is shown.

**Snapshots**

No snapshots yet.

**New schedule**

Device

Action

Time

| Device | Action | Time | Enabled |  |
| --- | --- | --- | --- | --- |

No tasks yet.

**Activity log**

**Architecture**

Browser UI→Flask REST API→MQTT broker (Mosquitto)→ESP32 / IoT devices

This page is the front end. State is kept in your browser (localStorage) as a stand-in for SQLite. To run it on a Raspberry Pi, use this Flask + MQTT + SQLite backend and point the fetch calls at it:

```
# app.py  —  pip install flask paho-mqtt
import sqlite3
from flask import Flask, request, jsonify
import paho.mqtt.publish as mqtt

app = Flask(__name__)
db = lambda: sqlite3.connect("home.db")

with db() as c:
    c.execute("CREATE TABLE IF NOT EXISTS devices(id TEXT PRIMARY KEY, name TEXT, state INT)")
    c.execute("CREATE TABLE IF NOT EXISTS log(ts TEXT DEFAULT CURRENT_TIMESTAMP, msg TEXT)")

@app.get("/api/devices")
def devices():
    rows = db().execute("SELECT id,name,state FROM devices").fetchall()
    return jsonify([dict(id=r[0], name=r[1], state=r[2]) for r in rows])

@app.post("/api/devices/<id>")
def toggle(id):
    state = int(request.json["state"])
    mqtt.single(f"home/{id}/set", "ON" if state else "OFF", hostname="localhost")
    with db() as c:
        c.execute("UPDATE devices SET state=? WHERE id=?", (state, id))
        c.execute("INSERT INTO log(msg) VALUES(?)", (f"{id} -> {state}",))
    return jsonify(ok=True)

app.run(host="0.0.0.0", port=5000)
```