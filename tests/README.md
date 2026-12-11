# Hardware Diagnostic Scripts (`tests/`)

Standalone diagnostic utilities for commissioning and verifying an RS-485 bus connected to L&T WL4000 energy meters before running continuous acquisition (`../collect.py`).

## Diagnostics

| Script | Purpose |
| :--- | :--- |
| `check_modbus.py` | Verifies basic serial port connectivity and a single Modbus register read. |
| `slave_discovery.py` | Scans Modbus slave IDs across the RS-485 bus to discover online energy meters. |
| `word_order_test.py` | Tests IEEE 754 float endianness / word order (`high_low` vs `low_high`) against known electrical values (e.g., 50 Hz mains frequency). |
| `read_all_tests.py` | Polls every configured electrical field in `REGISTER_MAP` from a target meter and prints decoded values. |
| `rate_test.py` | Benchmarks polling throughput and round-trip latency across the serial link. |

## Usage

Run from the repository root with your RS-485 adapter connected:

```bash
python tests/slave_discovery.py
python tests/word_order_test.py
python tests/read_all_tests.py
```
