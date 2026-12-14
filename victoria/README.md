# Victorian Train Tracker · R10 controller

[R10.4 hardware](https://github.com/precurcor/Victoria-Live-Train-Map/tree/victoria-r10/victoria/R10.4) uses the same 2,573 LED addresses and GPIO assignments. Pair the R10.2 ten-second [server](https://github.com/precurcor/LED-Rails-Backend/tree/victoria-r10/victoria) with this controller. The firmware keeps both LED banks and OLED boost disabled until commissioning.

This is the active ESP32-S3FN8 project for the Victorian 2,573-LED map. The repository's original web installer targets earlier boards. Do not use it to flash R10.

**[Hardware and simulator handoff](https://github.com/precurcor/Victoria-Live-Train-Map/blob/victoria-r10/victoria/HANDOFF.md)** · [Build notes](FIRMWARE.md) · [Studio and local server](https://github.com/precurcor/LED-Rails-Backend/tree/victoria-r10/victoria) · [Platform evidence](https://github.com/precurcor/LED-Rails-Backend/blob/victoria-r10/victoria/PLATFORMS.md)

Open **victoria/firmware** in PlatformIO. Alternatively run these commands inside **victoria** using a Python environment.

~~~sh
python -m pip install "platformio>=6.1,<7"
python -m platformio run -d firmware
~~~

The supplied build settings keep the LED banks and OLED boost disabled. Read FIRMWARE.md before attempting hardware tests. Local server and Studio commands in that file run from the backend repository's victoria directory. No private values or flashable binaries are included.

## Version agreement

Studio 5 uses catalogue **8000b59230fa4e2a** and R10 addresses **9f69f59c2ee33318**. The backend generates Catalog.h and Glyphs.h. All other controller source edits belong here first. Keep the backend's build snapshot in sync and run its tools/check_firmware.py on this firmware directory. Typical host test commands from this folder follow.

~~~sh
c++ -std=c++17 -Ifirmware/include tests/controller.cpp -o controller-test
./controller-test tests/frames/*.txt
~~~

The test traverses every station and platform selection, validates the 21-line sequence and signed ten-second steps, renders the PID buffer and accepts or rejects six board frames. The four older examples (day34, day95, frame1 and frame2) must be rejected. The six current frames are scheduled examples from 14 December 2026 with no live key. Regenerate with tools/fixtures.py in the backend. Use the matching ten-second backend. Physical boot, fitted LED timing, electrical and thermal behaviour still require commissioning.

All 527 choices have a lamp. 514 use a dedicated lamp and 13 share three lamps. Platform timing remains independent. Frankston P1, P2 and P3 select D691, D5502 and D692 respectively. The 94 unnumbered regional stations offer All platforms only.

The firmware licence and Kea Studios attribution are preserved. Timetable examples derived from the State of Victoria, Department of Transport and Planning [GTFS Schedule](https://opendata.transport.vic.gov.au/dataset/gtfs-schedule), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
