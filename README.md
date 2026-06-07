# Mobile IMU → TurtleBot Gazebo

**CROB Robotics Team Exercise**

The goal of this exercise is to control a TurtleBot3 in Gazebo using IMU sensor data streamed from your phone over UDP.

> **Originally** this exercise uses an ESP32/ESP8266 + physical IMU hardware.  
> If you don't have the hardware, use the provided Android APK — it streams the exact same data from your phone's built-in sensors.

---

## APK Setup

1. Install `VirtualIMU.apk` on your Android phone
2. Make sure your phone and PC are on the **same WiFi network**
3. Find your PC's local IP: `ip addr show` 
4. Open the app → enter your PC's IP → port `1212` → tap **Start UDP Stream**

---

## Data Format

Each UDP packet is a plain UTF-8 string:

```
acc_x,acc_y,acc_z|gyro_x,gyro_y,gyro_z|mag_x,mag_y,mag_z
```

| Group | Unit |
|---|---|
| Accelerometer | m/s² |
| Gyroscope | rad/s |
| Magnetometer | μT |

Groups are separated by `|`, values within a group by `,`.

---

## Reading the Data

```python
import socket

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind(("0.0.0.0", 1212))

while True:
    data, _ = sock.recvfrom(4096)
    groups = data.decode("utf-8").strip().split("|")

    acc  = [float(v) for v in groups[0].split(",")]
    gyro = [float(v) for v in groups[1].split(",")]
    mag  = [float(v) for v in groups[2].split(",")]

    print(f"ACC  {acc}")
    print(f"GYRO {gyro}")
    print(f"MAG  {mag}")
```

Run this first, tilt the phone around, and observe which values change — that tells you what to map to linear and angular velocity.

---

*APK source — [github.com/ANANDHUAJITH/mobile2rosimu](https://github.com/ANANDHUAJITH/mobile2rosimu)*
