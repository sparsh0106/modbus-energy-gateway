# `modbus` Driver Package

Core Python library for communicating with **L&T WL4000** industrial energy meters over an RS-485 **Modbus RTU** bus using `pymodbus`.

## Modules

| File | Description |
| :--- | :--- |
| `client.py` | `ModbusGateway` — loads serial bus parameters from [`../config/wl4000.json`](../config/wl4000.json) and manages `ModbusSerialClient` lifecycle and register reads. |
| `register_map.py` | `REGISTER_MAP` — zero-based PyModbus holding/input register map verified against the L&T WL4000 memory map (line voltages `VRY/VYB/VBR/VLN_AVG`, phase voltages `VR/VY/VB`, phase & total currents, frequency, power, energy). |
| `decoder.py` | `FloatDecoder` — decodes pairs of 16-bit Modbus registers into IEEE 754 32-bit floats supporting configurable word orders (`high_low` / `low_high`). |
| `meter.py` | `WL4000` — high-level device abstraction combining `ModbusGateway`, `REGISTER_MAP`, and `FloatDecoder` to poll named electrical parameters by slave ID. |
