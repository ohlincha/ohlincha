# Open software for lab instruments

Lab instruments often outlive the software and computers they were sold with. These projects give them free,
cross-platform software (Windows, macOS, Linux) with ready-made installers, written while using the instruments
in a research lab. Some of the programs control no instrument at all: they analyse the files an instrument has
written (listed under *Analysis only*), whichever software recorded them.

### Instruments

| Project | What it does |
|---|---|
| [**LibreTap**](https://github.com/ohlincha/libretap) | *Your instrument outlived its computer.* Records what old vendor software says to its instrument (serial, USB, Ethernet) next to what its screen shows, so the protocol can be worked out and the old PC retired. Comes with **Tick**, a portable recorder that runs on the old PC itself (Windows 95/2000 to 11). |
| [**LibreRaman**](https://github.com/ohlincha/libreraman) | Raman spectrometer software (first: Anton Paar Cora 5000): acquisition, time series, calibration, reference library. |
| [**LibreUVVis**](https://github.com/ohlincha/libreuvvis) | UV/Vis spectrophotometer software (PerkinElmer Lambda 750/900, Shimadzu UV-2100): scans, single-wavelength and kinetics measurements, calibration with uncertainties, one program for all instruments. |
| [**LibreIR**](https://github.com/ohlincha/libreir) | FTIR spectrometer software: measurement, vacuum control, multi-user facility use. |
| [**LibreSorb**](https://github.com/ohlincha/libresorb) | Gas sorption software (Micromeritics TriStar 3000, SmartPrep degasser): isotherms, BET, pore size and micropore analyses with a plain-language assessment. |
| [**LibreEchem**](https://github.com/ohlincha/libreechem) | Potentiostat software (Gamry Interface 1010E) and electrochemistry analysis: corrosion, impedance, voltammetry, transients. Comes with **DTA Converter** (Gamry .DTA files to Excel and CSV). |
| [**LibreCycler**](https://github.com/ohlincha/librecycler) | Cycler software (Neware BTS): follows the channels live and analyses the tests (capacity, first cycle, comparison of cells). |
| [**LibreDrop**](https://github.com/ohlincha/libredrop) | Contact angle and drop shape analysis from goniometer images and video (battery separators). |
| [**CrossTitrate**](https://github.com/ohlincha/crosstitrate) | Titration software for Metrohm Titrino instruments over RS-232: live plot, diagnostics, simulator. |
| [**LibreScope**](https://github.com/ohlincha/librescope) | Software and open firmware for the Hantek DSO-2250 USB oscilloscope. |
| [**LibreRED**](https://github.com/ohlincha/librered) | Reverse electrodialysis benches (PCCell): data acquisition, conductivity, power supply, multimeter. *No installer yet.* |
| [**victor-dmm**](https://github.com/ohlincha/victor-dmm) | Live display and logging for VICTOR USB multimeters. |
| [**USB Thermo Logger**](https://github.com/ohlincha/usb-thermo-logger) | Live display and CSV logging for TEMPer-compatible USB thermometers and hygrometers. |

### Analysis only

| Project | What it does |
|---|---|
| [**LibreXRD**](https://github.com/ohlincha/librexrd) | Powder X-ray diffraction: phases, amounts with uncertainty and limits, cells, crystallite sizes, layer spacings. |
| [**LibreXPS**](https://github.com/ohlincha/librexps) | Fits XPS spectra and checks peak fits, with a plain verdict on what can be reported. |
| [**LibreThermal**](https://github.com/ohlincha/librethermal) | TGA and DSC: steps, peaks, and the composition of a sample from your own reference runs. |
| [**LibreEDS**](https://github.com/ohlincha/libreeds) | Reads Oxford AZtec EDS projects and EMSA spectra without AZtec. *A library and command-line tool; no installer yet.* |
| [**LibreMaterials**](https://github.com/ohlincha/librematerials) | One sample, all its measurements in one table (XRD, XPS, EDS, Raman, IR, TGA, cycling), and one composition from all of them. |
| [**pyisocalc**](https://github.com/ohlincha/pyisocalc) | Isotopic pattern calculator for mass spectrometry. |

### Computational chemistry

| Project | What it does |
|---|---|
| [**ECCE**](https://github.com/FriendsofECCE/ECCE) | The Extensible Computational Chemistry Environment: build a molecule or a periodic system, set up a calculation (quantum chemistry: ECCE's own ECCE-QM, ORCA, Gaussian, NWChem, MOPAC, xTB; molecular dynamics: NWChem, GROMACS; solids: NWChem, Quantum ESPRESSO, CP2K; GROMACS, Quantum ESPRESSO and CP2K experimental), run it on your own computer or a cluster, and look at the results. |

Issues and pull requests are welcome, and so are reports of which instruments and software versions work.

On Debian 13 and Ubuntu 24.04 the programs with an installer install and update with apt from
[ohlincha.github.io/apt](https://ohlincha.github.io/apt/) (all except pyisocalc, LibreEDS, LibreRED and ECCE).

Not affiliated with or endorsed by any instrument manufacturer; product names are used only to state compatibility.
