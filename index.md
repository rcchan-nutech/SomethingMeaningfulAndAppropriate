# Ryan Chan
**Information Design Student**

|Field | Details |
| ----- | ------- |
| *Name* | Ryan Chan
| *Role* | Technical Communicator
| *Interests* | Photography, visual communication |

> I am totally a technical expert and know all the technical things (*I'm lying*)

---------------------------------------------------------

# Manjaro forum sample--there were 2 samples, right? shows installation, updating, and removal problems dominate topics like Python, Firefox, VLC Media Player, and more, while AppImage uniquely spans seven different problem states 

Forum users frequently ask about third-party software on Manjaro. User inquiries generate various needs for support and related problem states, identifying patterns with software and problem states. This white paper analyzes the top forum topics to identify patterns in third party software and problem states.The samples reveal that installation, updating, and removal issues dominate overall, while AppImage generates various issues across six distinct problem states: 

>*Reply counts register discussion activity and may serve as provisional indicators of user interest or support demand. They do not independently establish the frequency, severity, or technical significance of reported problems. The priorities identified in this analysis are therefore candidates for further investigation, not recommendations for resource allocation. Engineering expertise and operational evidence are required to assess their significance and determine appropriate responses.*

---
# Section 1: Six of ten category topics report installation, updating, or removal problems across eight distinct applications: Python, Firefox, VLC Media Player, FreeCAD, Zoom, DaVinci Resolve, Manjaro Linux, and XLibre--category sample

Users on the Third-Party Software forum on Manjaro generates a large volume of discussion across various topics. Technical communicators need to know which types of problems generate the most apparent need for support. Installation, updating, and removal is the largest issue with third-party applications, with six of the ten rows in TAB1 sharing this problem state. Loading, connectivity, and access problems appear in isolated topics. 

| topic | replies | views | tags | Named Entity 1 | Named Entity 2 | Problem |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| Appimage load error (Shotcut) | 38 | 642 |  | Appimage |  | Loading / startup |
| Is it possible to install and run Python 3.11 script in virtual environment? | 17 | 3137 | plasma | Python |  | Installation / updating / removal |
| Firefox addon:Open in VLC media player? | 16 | 625 |  | Firefox | VLC Media Player | Installation / updating / removal |
| Freecad appimage fails to start after update | 13 | 230 |  | Freecad | Appimage | Installation / updating / removal |
| Manjaro and Zoom | 13 | 215 |  | Manjaro | Zoom | Installation / updating / removal |
| Cannot build OpenShot | 12 | 489 |  | OpenShot |  | Loading / startup |
| Burn bootable Windows 10 ISO image to USB stick with dd? | 11 | 2685 |  | Windows 10 |  | Connectivity / communication |
| How do I install Davinci Resolve on Manjaro Linux? | 11 | 1038 |  | DaVinci Resolve | Manjaro Linux | Installation / updating / removal |
| ThermalRight AIO .exe software | 10 | 3023 |  | Thermal Right AIO |  | Access / modification |
| Installing and using XLibre on Manjaro | 9 | 413 |  | XLibre |  | Installation / updating / removal |
***TAB1** Third-Party Software category sample results ranked by number of replies, with named entities and problem states derived from subject lines.*

 ```
`└── Third-Party Software Category Search Results/`  
    `├── Loading / startup/`  
    `│   ├── AppImage`  
    `│   └── OpenShot`  
    `├── Installation / updating / removal/`  
    `│   ├── Python`  
    `│   ├── Firefox`  
    `│   ├── VLC Media Player`  
    `│   ├── FreeCAD`  
    `│   ├── Zoom`  
    `│   ├── DaVinci Resolve`  
    `│   ├── Manjaro Linux`  
    `│   └── XLibre`  
    `├── Connectivity / communication: Windows 10`  
    `└── Access / modification: ThermalRight AIO` 
```

>***DIA1** Relationships between named entities and problem states, derived from the third-party  software category sample, organized according to the smaller of the two sets.*

---
# Section 2: AppImage issues are distributed amongst seven distinct problem states: connectivity/communication, installation/updating/removal, access/modification, crashing, incorrect output/behavior, loading/startup, and power/session transitions
AppImage is a portable software format that users run on top of Manjaro Linux. A tag search for this software returns ten of the most active forum topics. Users report a variety of errors, but whether AppImage problems stem from one or multiple different technical issues remains unclear. AppImage issues do not cluster to one problem state, but are distributed across the data. The software appears in every row attached to seven distinct problem states. 

| topic | replies | views | tags | Named Entity 1 | Named Entity 2 | Problem |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| Appimage \- error while loading shared libraries: libwebkit2gtk-4.0.so.37 | 16 | 9094 | appimage | Appimage | Orcaslicer | Connectivity / communication |
| Many AppImages have stopped working after today's update :/ | 15 | 5591 | appimage | Appimage | Freecad | Installation / updating / removal |
| New DeLinuxCo Cinnamon ISO with pre-installed AppImages | 9 | 667 | appimage | Appimage | DeLinuxCo | Access / modification |
| How do I start appimages from the terminal (shortcut in /usr/bin)? | 9 | 4126 | xfce; appimage | Appimage |  | Connectivity / communication |
| Continuous coredumps from appimagelauncher | 9 | 2610 | plasma; appimage | Appimage | Appimagelauncher | Crashing |
| AppImage not working \- App opens for around 2-3 seconds the closes | 4 | 4276 | appimage | Appimage |  | Crashing |
| Pcsx2 appimage (execv error: No such file or directory) | 2 | 932 | appimage | Appimage | Pcsx2  | Connectivity / communication |
| Lunar Client window fully transparent | 2 | 1292 | appimage | Appimage | Lunar Client | Incorrect output / behaviour |
| VSCodium AppImage won't launch; symbol lookup error; libgio | 1 | 2610 | qt; appimage | Appimage | VSCodium | Loading / startup |
| Many errors with musescore | 1 | 386 | appimage | Appimage | Musescore | Power / session transitions |

***TAB2** Third-Party Software entity sample results ranked by number of replies, with named entities and problem states derived from subject lines.*


---
# Section 3: In AppImage search results, what drives the distinct pairing between individual problem states and specific software names—where FreeCAD aligns with installation, DeLinuxCo with access, Lunar Client with incorrect behaviour, and MuseScore with power transitions?

The previous section identified AppImage as a major source of various problem states. How do the relationships between AppImage, secondary software, and specific problem states organize? DIA1 visualizes this relationship, confirming AppImage’s association to six different problem states. The remaining eight entities are evenly distributed across the primary nodes, confirming that each secondary entity only appears once. 
```
└── Third-Party Software Entity Search Results/`  
    `├── Connectivity / communication/`  
    `│   ├── AppImage`  
    `│   ├── Pcsx2`  
    `│   └── Orca Slicer`  
    `├── Installation / updating / removal/`  
    `│   ├── AppImage`  
    `│   └── FreeCAD`  
    `├── Access / modification\/`  
    `│   ├── AppImage`  
    `│   └── DeLinuxCo`  
    `├── Crashing/`  
    `│   ├── AppImage`  
    `│   └── AppImageLauncher`  
    `├── Incorrect output / behaviour /`  
    `│   ├── AppImage`  
    `│   └── Lunar Client`  
    `├── Loading / startup/`  
    `│   ├── AppImage`  
    `│   └── VSCodium`  
    `└── Power / session transitions/`  
        `├── AppImage`  
        `└── MuseScore
```
>***DIA1** Relationships between named entities and problem states, derived from the third-party software entity sample, organized according to the smaller of the two sets.*
