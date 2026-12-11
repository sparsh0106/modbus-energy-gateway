# Serial & Bus Configuration (`config/`)

Contains `wl4000.json`, the JSON serial-port configuration read by `modbus/client.py`:

```json
{
  "port": "/dev/ttyACM0",
  "baudrate": 9600,
  "parity": "E",
  "stopbits": 1,
  "bytesize": 8,
  "timeout": 2,
  "device_id": 1
}
```

Update `port` (e.g., `/dev/ttyUSB0` on Linux or `COM3` on Windows) and serial framing parameters to match your physical RS-485 transceiver and meter settings.
