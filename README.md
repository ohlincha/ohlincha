# Open software for lab instruments

Lab instruments often outlive the software and computers they were sold with. These projects give them free,
cross-platform software (Windows, macOS, Linux) with ready-made installers, written while using the instruments
in a research lab.

| Project | What it does |
|---|---|
| [**LibreTap**](https://github.com/ohlincha/libretap) | *Your instrument outlived its computer.* Records what old vendor software says to its instrument (serial, USB, Ethernet) next to what its screen shows, so the protocol can be worked out and the old PC retired. Comes with **Tick**, a portable recorder that runs on the old PC itself (Windows 95/2000 to 11). |
| [**LibreRaman**](https://github.com/ohlincha/libreraman) | Raman spectrometer software (first: Anton Paar Cora 5000): acquisition, time series, calibration, reference library. |
| [**LibreUVVis**](https://github.com/ohlincha/libreuvvis) | UV/Vis spectrophotometer software (PerkinElmer Lambda 750/900, Shimadzu UV-2100): scans, single-wavelength and kinetics measurements, one program for all instruments. |
| [**LibreIR**](https://github.com/ohlincha/libreir) | FTIR spectrometer software: measurement, vacuum control, multi-user facility use. |
| [**LibreSorb**](https://github.com/ohlincha/libresorb) | Gas sorption software (Micromeritics TriStar 3000, SmartPrep degasser): isotherms, BET, pore size and micropore analyses with a plain-language assessment. |
| [**LibreDrop**](https://github.com/ohlincha/libredrop) | Contact angle and drop shape analysis from goniometer images and video (battery separators). |
| [**CrossTitrate**](https://github.com/ohlincha/crosstitrate) | Titration software for Metrohm Titrino instruments over RS-232: live plot, diagnostics, simulator. |
| [**victor-dmm**](https://github.com/ohlincha/victor-dmm) | Live display and logging for VICTOR USB multimeters. |
| [**USB Thermo Logger**](https://github.com/ohlincha/usb-thermo-logger) | Live display and CSV logging for TEMPer-compatible USB thermometers and hygrometers. |
| [**pyisocalc**](https://github.com/ohlincha/pyisocalc) | Isotopic pattern calculator for mass spectrometry. |

Issues and pull requests are welcome, and so are reports of which instruments and software versions work.

On Debian 13 and Ubuntu 24.04 all of them install and update with apt from
[ohlincha.github.io/apt](https://ohlincha.github.io/apt/).

Not affiliated with or endorsed by any instrument manufacturer; product names are used only to state compatibility.
