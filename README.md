# HITL FlatSat

[![CI](https://github.com/IkerSimarro/hitl-flatsat/actions/workflows/ci.yml/badge.svg)](https://github.com/IkerSimarro/hitl-flatsat/actions/workflows/ci.yml)

A hardware-in-the-loop FlatSat: four Raspberry Pi Pico 2 subsystem boards (the flight computer running on real hardware today, the other three being assembled), tested against a simulated orbit from NASA's [NOS3](https://github.com/nasa/nos3) small-satellite testbed.

> **Status:** the flight software runs on a Raspberry Pi Pico 2 against NOS3 (hardware in the loop, October 2026), after a software-in-the-loop campaign against the system requirements. The firmware for the other three boards is written, with drivers for the CAN, power-monitor and radio chips that are unit-tested against models of those chips. Assembling the boards comes next.

## What it looks like

The flight computer has just detumbled the spacecraft after deployment and pointed it at the Sun, and the satellite is in the middle of a pass over the ground station. These are COSMOS screens with live data from the software-in-the-loop setup, captured by `tools/capture_screens.sh`.

![Mission overview: modes, attitude, wheels, power and radio, with the pointing error falling from 110 degrees to zero](docs/images/cosmos_overview.png)

*Mission overview over the umbilical. The pointing error falls from 110° to 0.06° as the wheels slew the spacecraft to the Sun. The ADCS node's reaction wheel (in this run, the plant model of the physical wheel, until the board is assembled) tracks simulated wheel 0 at 1/10 scale.*

![Ground station: pass geometry, link quality and the last beacon received over the radio](docs/images/cosmos_ground_station.png)

*Ground station over the radio link, mid-pass over NASA Wallops. The elevation rises to 62°, and the received signal strength follows it, from −120 to −111 dBm. The beacon and events arrive only while the spacecraft is above the horizon.*

## Concept

![The FlatSat: NOS3 and 42 on the PC simulate space and the spacecraft's sensors; four Raspberry Pi Pico 2 boards are the real flight hardware, joined by a CAN bus, with a LoRa link to a ground modem](docs/images/system.svg)

| Subsystem | Real hardware | Simulated by NOS3 |
|---|---|---|
| Flight computer (OBC) | Pico 2: command handling, mode management, ADCS software | Sensor data, through the USB umbilical and the HIL bridge |
| ADCS actuator node | Pico 2 + encoder motor reaction wheel | Spacecraft attitude (42 dynamics) |
| Power node (EPS) | Pico 2 + INA219 rail monitors + 18650 cell | Solar input and eclipses |
| Comms | LoRa link between the FlatSat and the ground station | Ground-station contact windows |
| Inter-board bus | CAN (MCP2515) | – |

## Repository layout

| Path | Contents |
|---|---|
| `nos3/` | Submodule: [fork of NOS3](https://github.com/IkerSimarro/nos3) (`hitl` branch). Adds the HIL bridge component (`components/hil_bridge`) and the `HIL=1` launch mode. |
| `firmware/` | Subsystem firmware. `common/`: CCSDS packets, mission clock, scheduler, umbilical client and the generated interface header; `obc/`: flight computer software (commands, modes, events, telemetry, sensor acquisition, attitude control); `obc/adcs/`: ADCS control laws (B-dot, sun pointing, momentum management); `obc/devices/`: drivers for the NOS3-simulated sensors and actuators; `nodes/adcs/`: reaction wheel speed control node; `nodes/eps/`: power monitoring and load switch node; `hal/linux/`: software-in-the-loop backend (pty umbilical, SocketCAN, shared-memory plant harness); `sil_plant/`: plant model of the physical FlatSat (wheel motor, 18650 cell, charger, rails); `drivers/`: drivers for the FlatSat's own chips (MCP2515 CAN controller, INA219 power monitors, SX1262 LoRa radio, SH1106 OLED, wheel encoder decoder), portable and tested against models of the chips; `hal/pico/`: the Raspberry Pi Pico 2 backend for every board (USB umbilical, CAN board, watchdog, status LED, resource measurements) and the boards' pins: radio, motor, power monitors and switches; `modem/`: the ground modem, a pure radio on the ground station PC's USB port; `tests/`: unit tests on a fake HAL, the SIL device test and on-target checks (`tests/pico/`). |
| `ground/` | Ground station software (`flatsat_gs.py`): contact windows and pass prediction from 42's orbit, an RF link emulator with a flight-like link budget, and a telecommand queue. With `--modem DEV`, the uplink and downlink go through the real ground modem instead of the emulator. Also the RF frame code (`flatsat_rf.py`) and the generated Python codec (`flatsat_icd.py`). The COSMOS targets `FLATSAT` (umbilical) and `FLATSAT_RF` (radio), with their screens, are generated into the NOS3 fork (`nos3/components/hil_bridge/gsw/`). |
| `sil/` | Software-in-the-loop environment: NOS3 simulators, 42 and the HIL bridge in one container (`sil/sil.sh`), the plant model and CAN nodes (`sil/start_nodes.sh`), and the one-command launcher (`sil/launch.sh`) |
| `tests/` | Unit tests, COSMOS definition cross-check and headless COSMOS end-to-end test (`tests/cosmos/`), system tests (`tests/system/`), the regression campaign (`tests/run_all.sh`) |
| `docs/` | [Interface control document](docs/icd/ICD.md) (v1 draft) with generated [byte layouts](docs/icd/ICD_layouts.md); [ADCS design note](docs/design/ADCS_DESIGN.md); [non-conformance log](docs/ncr/NCR_LOG.md); [system requirements](docs/requirements/REQUIREMENTS.md), [test plan](docs/test/TEST_PLAN.md), [test procedures](docs/test/TEST_PROCEDURES.md) and the [test report](docs/test/report/TEST_REPORT.md) |
| `tools/` | `icd_gen.py`: generates all interface code from `docs/icd/flatsat_icd.yaml`. `test_docs.py`: generates the requirements and test procedures from `docs/test/verification.yaml`. `test_report.py`: writes a campaign's test report (results, plots, traceability, defects). `capture_screens.sh`: screenshots of the COSMOS screens with live data. `pico/`: the Pico 2 build image, scripts to build, flash and attach the firmware, and `console.py`, which shows what a board says on USB without NOS3, for bringing the boards up. |
| `hardware/` | [Bill of materials](hardware/BOM.md), [pin allocation](hardware/PINOUT.md) for all four boards, the [wiring](hardware/WIRING.md) harness by harness with its diagram, and the [integration procedure](hardware/INTEGRATION.md) that builds the FlatSat up one board and harness at a time |

## Getting started

```bash
git clone --recurse-submodules https://github.com/IkerSimarro/hitl-flatsat.git
cd hitl-flatsat/nos3
make prep && make config && make            # NOS3: simulators, 42 (with the NCR-010 fix), HIL bridge
scripts/gsw/gsw_cosmos_build.sh             # COSMOS configuration, including the FLATSAT target
cd ..
docker run --rm -v $PWD:$PWD -w $PWD ivvitc/nos3-64:20260619 bash -c \
    'cmake -S firmware -B firmware/build && make -C firmware/build'   # flight software (Linux build)
```

An existing NOS3 installation needs the 42 fix from [NCR-010](docs/ncr/NCR_LOG.md#ncr-010) (the SIL scripts check for it): `cd ~/.nos3/42 && git apply <repo>/nos3/scripts/cfg/patches/42-ipc-parse-bound.patch && make`.

### Run it

```bash
sil/launch.sh               # 42 3D view and ground track, COSMOS, simulators, bridge, OBC, ADCS and EPS nodes
sil/launch.sh --headless    # the same without windows
```

The spacecraft starts with NOS3's deployment tip-off (2.8°/s). The flight computer detects it, detumbles with the magnetorquers, and then points +X at the Sun with the reaction wheels, all on its own; the ADCS node's wheel (the plant model of the physical wheel until the board is assembled) mirrors simulated wheel 0. See the [ADCS design note](docs/design/ADCS_DESIGN.md).

The flight computer also talks to a ground station over a simulated LoRa radio link. The ground station is at ESA's ESAC near Madrid, and the first pass begins about 19 minutes after start. Between passes, the spacecraft's events and the ground's commands wait in queues, as on a real mission.

In COSMOS, accept the agreement and start the **Command and Telemetry Server** (keep it open). Then open:
- **Telemetry Viewer**, for the dashboards: *FLATSAT OVERVIEW* (everything over the umbilical) and *FLATSAT_RF GROUND_STATION* (what arrives over the radio, with the pass geometry, the link and the next pass);
- **Packet Viewer**, for every packet;
- **Command Sender**, for commands, which go through the umbilical (target `FLATSAT`) or the radio (target `FLATSAT_RF`).

The flight computer's status display (on the hardware, a small OLED) is written to `oled.txt` in the log directory the launcher prints at start: `watch cat <log dir>/oled.txt` shows it. Ctrl-C in the terminal stops everything. To put the ground station elsewhere, set `SIL_GS_ARGS` (for example `"--lat 37.9402 --lon -75.4664"` for NASA Wallops, with a pass about 4 minutes in). Or use the screen's contact buttons.

### Run it on a Raspberry Pi Pico 2

The OBC firmware also runs on a Pico 2, with its umbilical on the Pico's USB port: hardware in the loop. Under WSL the port reaches Linux through [usbipd-win](https://github.com/dorssel/usbipd-win).

```bash
tools/pico/build.sh         # firmware/build-pico/obc.uf2 and the other boards' (Pico SDK 2.3.1, in Docker)
tools/pico/flash.sh         # restarts the Pico in its bootloader, copies the firmware, attaches it to WSL
sil/launch.sh --pico        # as above, with the Pico as the flight computer (no CAN nodes yet)
tests/run_all.sh --pico     # the whole test campaign with the OBC on the Pico (about 35 minutes)
tests/run_all.sh hil        # test case TC-16 on the Pico: the bench set-up, without the CAN bus
```

The first time:
1. Hold the Pico's BOOTSEL button while plugging it in, then run `tools/pico/flash.sh`. Later flashes need no button.
2. In PowerShell as administrator, install usbipd-win and share the FlatSat firmware's USB ID:
   `winget install --exact dorssel.usbipd-win`, then `usbipd bind --hardware-id 2e8a:0009`.

The on-board LED blinks twice a second while the flight software runs. In the campaign the CAN nodes still run on the PC; the bridge carries their bus to the Pico over its USB link until the CAN boards are fitted.

The same build makes the other three boards' firmware: `adcs_node.uf2`, `eps_node.uf2` and `modem.uf2`, each flashed with `tools/pico/flash.sh firmware/build-pico/<name>.uf2`. Every board looks for its add-on boards when it starts. The OBC uses its CAN board and radio when they answer, and the umbilical when they don't, so the same firmware runs on the bench and in the FlatSat. The CAN nodes print their log on their USB serial port, and `tools/pico/console.py` shows any board's messages without NOS3. [WIRING.md](hardware/WIRING.md) gives the connections, and the [integration procedure](hardware/INTEGRATION.md) the order to make them in, with a check for each step.

See [`nos3/components/hil_bridge/README.md`](nos3/components/hil_bridge/README.md) for the bridge protocol and the end-to-end test.

### Tests

The FlatSat is verified against nine [system requirements](docs/requirements/REQUIREMENTS.md) (detumble, sun pointing, fault response, node and bus health, power, commanding, RF link, physical wheel, resource margins). The [test plan](docs/test/TEST_PLAN.md) describes the approach. The [test procedures](docs/test/TEST_PROCEDURES.md) list eighteen test cases, each with numbered steps and pass criteria. Every step traces to a requirement, and each automated check prints its step ID ("PASS [TC-08.3] ..."). The [test report](docs/test/report/TEST_REPORT.md) gives the latest campaign's results, plots and traceability matrix. Defects found along the way are in the [NCR log](docs/ncr/NCR_LOG.md).

**Latest campaigns (17 October 2026):** every automated step passed, and all nine requirements are verified. Until the three CAN boards are assembled, the wheel, power and bus requirements are verified against the plant model of the FlatSat's hardware. Eight are verified twice: with the flight software on the PC (software in the loop, 109 steps) and with the flight computer on a Raspberry Pi Pico 2 (hardware in the loop, 104 steps), including a full orbit without intervention on each. The ninth, the resource budget, is measured on the Pico over its whole campaign: 2.8 % of its flash, 7 % of its RAM, at most 45 % of its stack and 10 % of its processor time. A regression of both campaigns after the status display was added passed too. The [test report](docs/test/report/TEST_REPORT.md) puts every step side by side and adds the flight computer's timing budget on both. The benchmark against NASA's reference attitude control (TC-15) is blocked by [NCR-015](docs/ncr/NCR_LOG.md#ncr-015).

**What hardware in the loop found.** In its first minute on the Pico, the flight software sent a reaction wheel "nan" as a torque: the Pico SDK's `printf` formats a negative zero that way ([NCR-017](docs/ncr/NCR_LOG.md#ncr-017)). On the Pico, commands took up to 200 ms to answer, against a 100 ms requirement; the SDK's 64-byte USB buffers and the scheduling were behind it ([NCR-018](docs/ncr/NCR_LOG.md#ncr-018)). And a hands-on test, pulling the Pico's power in flight, showed that after a restart the actuators kept their last commands and turned the spacecraft ([NCR-020](docs/ncr/NCR_LOG.md#ncr-020)); it is now test case TC-17.

```bash
tests/run_all.sh            # the regression campaign, with a summary table and a test report (about 30 minutes)
tests/run_all.sh all        # also the one-orbit endurance test (about 2½ hours)
tests/run_all.sh orbit      # only the stages whose name contains a word
```

Each run leaves its logs, recorded data and report in `tests/logs/run-<time>/`. On GitHub, every push runs the checks that need no simulator ([CI](.github/workflows/ci.yml)): the interface definitions and documents, the firmware unit tests, and the Pico 2 firmware build for all four boards, whose `.uf2` files can be downloaded from the run. To publish a run's report: `docker run --rm -v $PWD:$PWD -w $PWD flatsat-report python tools/test_report.py tests/logs/run-<time> --out docs/test/report`.

The main stages one by one (the [test procedures](docs/test/TEST_PROCEDURES.md) give every stage's set-up):

```bash
# Interface definitions: generated files up to date, codec and RF unit tests, COSMOS cross-check and screens
python3 tools/icd_gen.py --check
python3 -m unittest discover -s tests/unit
tests/cosmos/check_defs.sh && python3 tests/cosmos/check_screens.py

# Firmware unit tests (in the NOS3 build image)
docker run --rm -v $PWD:$PWD -w $PWD ivvitc/nos3-64:20260619 firmware/tests/run_unit_tests.sh

# Flight computer drivers against the live NOS3 simulators and 42 truth (software-in-the-loop)
SIL_INIT_RATES="2 -3 4" sil/sil.sh firmware/build/test_devices --umb-pty '$SIL_UMB_PTY' --can none   # tumbling

# Flight computer commanding and telemetry over the umbilical, with the plant model and the ADCS and EPS
# nodes on virtual CAN (software-in-the-loop)
sil/sil.sh 'sil/start_nodes.sh && sil/start_obc.sh &&
            python3 tests/system/test_obc_umbilical.py'

# The CAN nodes: physical wheel speed control, power telemetry, switch and reset fault injection
sil/sil.sh 'sil/start_nodes.sh && sil/start_obc.sh &&
            python3 tests/system/test_can_nodes.py'

# Sensor fault injection through NOS3's command bus: persistence filtering and per-bus isolation
sil/sil.sh tests/system/test_fault_persistence.sh

# The RF link through the ground station: store and forward, telecommands, corrupted frames, loss, LOS (about 4 minutes)
SIL_GS_ARGS="--mode never --seed 1" sil/sil.sh 'sil/start_nodes.sh && sil/start_obc.sh &&
            python3 tests/system/test_rf_link.py'

# A real pass over NASA Wallops, from 42's orbit: prediction vs reality, link budget (about 12 minutes)
SIL_GS_ARGS="--lat 37.9402 --lon -75.4664 --alt 10 --seed 1" sil/sil.sh 'sil/start_nodes.sh &&
            sil/start_obc.sh && python3 tests/system/test_rf_pass.py'

# Attitude control in the loop with 42, from a tumble, checked against 42's truth (about 8 minutes)
SIL_INIT_RATES="2 -3 4" sil/sil.sh 'sil/start_nodes.sh && sil/start_obc.sh &&
            python3 tests/system/test_adcs.py'

# Fault injection beyond the sensors: wheel, magnetometer, node crashes, CAN bus loss (about 8 minutes)
sil/sil.sh 'sil/start_nodes.sh && sil/start_obc.sh &&
            python3 tests/system/test_failures.py'

# The FlatSat's own hardware against the plant model's truth: wheel steps, rail measurement, OBC hang (about 8 minutes)
sil/sil.sh 'sil/start_nodes.sh && sil/start_obc.sh &&
            python3 tests/system/test_hardware_twin.py'

# One full orbit without intervention: pointing, eclipses, wheel momentum, health (about 100 minutes)
sil/sil.sh 'sil/start_nodes.sh && sil/start_obc.sh &&
            python3 tests/system/test_orbit.py'

# Ground segment end to end: NOS3's COSMOS configuration, headless, commanding the OBC
# (after NOS3's make config and scripts/gsw/gsw_cosmos_build.sh)
tests/cosmos/test_cosmos_e2e.sh
```

## Licence

NOS3 is released by NASA under the NASA Open Source Agreement 1.3; see `nos3/LICENSE`.
