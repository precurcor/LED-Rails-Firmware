# Victorian Train Tracker · R9 controller

This is the active ESP32-S3FN8 project for the Victorian 2,572-LED map. The repository's original web installer targets earlier boards. Do not use it to flash R9.

**[Hardware and simulator handoff](https://github.com/precurcor/Victoria-Live-Train-Map/blob/main/victoria/HANDOFF.md)** · [Build notes](FIRMWARE.md) · [Studio and local server](https://github.com/precurcor/LED-Rails-Backend/tree/main/victoria) · [Platform evidence](https://github.com/precurcor/LED-Rails-Backend/blob/main/victoria/PLATFORMS.md)

Open **victoria/firmware** in PlatformIO. Alternatively run these commands inside **victoria** using a Python environment.

~~~sh
python -m pip install "platformio>=6.1,<7"
python -m platformio run -d firmware
~~~

The supplied build settings keep the LED banks and OLED boost disabled. Read FIRMWARE.md before attempting hardware tests. Local server and Studio commands in that file run from the backend repository's victoria directory. No private values or flashable binaries are included.

## Version agreement

Studio 4 uses catalogue **d8774ad3d530c13b** and R9 addresses **8215dcfa23814cf2**. The backend generates Catalog.h and Glyphs.h. All other controller source edits belong here first. Keep the backend's build snapshot in sync and run its tools/check_firmware.py on this firmware directory. Typical host test commands from this folder follow.

~~~sh
c++ -std=c++17 -Ifirmware/include tests/controller.cpp -o controller-test
./controller-test tests/frames/frame*.txt tests/frames/day*.txt
~~~

The test traverses every station and platform selection, validates the 21-line sequence and 96 time steps, renders the PID buffer and accepts or rejects six board frames. The packaged frames are scheduled examples from 14 December 2026 with no live key. Regenerate with tools/fixtures.py in the backend. Only host execution and compilation to target assembly were checked in this release. Full linking, boot and real board operation are outstanding.

The board provides 514 individual LED choices, five choices sharing two lamps and eight display-only choices. The display-only value 65535 is never an LED address. The firmware checks the light count before indexing. A platform may have an LED but no numbered timetable calls. The PID will recommend All platforms.

The firmware licence and Kea Studios attribution are preserved. Timetable examples derived from the State of Victoria, Department of Transport and Planning [GTFS Schedule](https://opendata.transport.vic.gov.au/dataset/gtfs-schedule), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
