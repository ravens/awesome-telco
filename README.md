# Awesome Telco [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of telecommunication resources, tools, and projects for building and understanding mobile networks.

Whether you're a student, developer, security researcher, or telecom professional, this list provides resources spanning the entire mobile network stack—from SIM cards to core network functions.

## New to Telecom?

If you're just getting started, here's a suggested learning path:

1. **Understand the basics** → Start with the [Documentation & Standards](#documentation--standards) section for 3GPP specs and tutorials
2. **Learn the architecture** → Read [ShareTechNote](http://www.sharetechnote.com/) and [Nick vs Networking](https://nickvsnetworking.com/category/plmn/)
3. **Set up a lab** → Try [Open5GS Docker](https://github.com/herlesupreeth/docker_open5gs) or [UERANSIM](https://github.com/aligungr/UERANSIM)
4. **Join the community** → Check the [Community](#community) section for Discord, Slack, and mailing lists

### Quick Glossary

| Term | Meaning |
|------|---------|
| **UE** | User Equipment (your phone/modem) |
| **RAN** | Radio Access Network (base stations) |
| **eNB/gNB** | 4G/5G base station |
| **EPC** | Evolved Packet Core (4G core network) |
| **5GC** | 5G Core Network |
| **MME** | Mobility Management Entity (4G control plane) |
| **AMF** | Access and Mobility Function (5G equivalent of MME) |
| **SGW/PGW** | Serving/Packet Gateway (4G user plane) |
| **UPF** | User Plane Function (5G user plane) |
| **SIM/USIM** | Subscriber Identity Module |
| **IMS** | IP Multimedia Subsystem (VoLTE/VoWiFi) |

See also: [3gpp.guru](https://3gpp.guru) for comprehensive 3GPP abbreviations.

### Status Indicators

| Icon | Meaning |
|------|---------|
| ⚠️ | Deprecated/Archived project |

**Freshness dates**: Key projects show a `[YYYY-MM]` tag indicating their last update. Run `scripts/update-freshness.py` to refresh these dates.

### Mobile Network Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              MOBILE NETWORK OVERVIEW                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────┐     ┌──────────────────────┐     ┌──────────────────────────┐ │
│  │          │     │    Radio Access      │     │      Core Network        │ │
│  │    UE    │────▶│      Network         │────▶│                          │ │
│  │  (Phone) │     │                      │     │  ┌─────┐  ┌─────┐        │ │
│  │          │     │  ┌────┐    ┌────┐    │     │  │ MME │  │ AMF │ (CP)   │ │
│  └──────────┘     │  │eNB │    │gNB │    │     │  └─────┘  └─────┘        │ │
│       │           │  │(4G)│    │(5G)│    │     │  ┌─────┐  ┌─────┐        │ │
│  ┌──────────┐     │  └────┘    └────┘    │     │  │S/PGW│  │ UPF │ (UP)   │ │
│  │   SIM    │     │                      │     │  └─────┘  └─────┘        │ │
│  │  (USIM)  │     └──────────────────────┘     │           │              │ │
│  └──────────┘                                  └───────────┼──────────────┘ │
│                                                            │                │
│                                                            ▼                │
│                                               ┌────────────────────────┐    │
│                                               │   Internet / IMS / DN  │    │
│                                               └────────────────────────┘    │
│                                                                             │
│  Legend: CP = Control Plane, UP = User Plane, DN = Data Network             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Data flow**: UE ↔ SIM (authentication) → RAN (radio) → Core (routing/policy) → Internet/Services

---

## Getting Started Tutorials

Step-by-step guides for common tasks:

### Deploy a 5G Core + RAN Simulator (No Hardware)

The fastest way to understand 5G architecture:

1. **Install Docker** on your machine
2. **Clone Open5GS Docker**: `git clone https://github.com/herlesupreeth/docker_open5gs`
3. **Follow the README** to bring up the 5G core
4. **Install UERANSIM**: `git clone https://github.com/aligungr/UERANSIM`
5. **Connect UERANSIM to Open5GS** - simulate a gNB and UE
6. **Monitor with Wireshark** - capture NGAP/GTP traffic

📚 Full guide: [Open5GS Docker README](https://github.com/herlesupreeth/docker_open5gs)

### Program a SIM Card

To test with real UEs, you need programmable SIM cards:

1. **Buy programmable SIMs** from [sysmocom](https://shop.sysmocom.de/SIM-cards/)
2. **Get a SIM card reader** (PC/SC compatible)
3. **Install pySIM**: `pip install pysim`
4. **Read your SIM**: `pySIM-read.py -p 0`
5. **Program IMSI/Ki/OPc** to match your core network

📚 Full guide: [pySIM Wiki](https://osmocom.org/projects/pysim/wiki)

### Capture Live LTE Traffic

For research and debugging:

1. **Get a Qualcomm-based phone** (rooted) or modem
2. **Install QCSuper**: `git clone https://github.com/P1sec/QCSuper`
3. **Enable DIAG mode** on your device
4. **Capture**: `./qcsuper.py --usb-modem /dev/ttyUSB0 --wireshark-live`
5. **Analyze in Wireshark** with GSMTAP dissector

📚 Full guide: [QCSuper README](https://github.com/P1sec/QCSuper)

---

## Contents

- [SIM Cards](#sim-cards) - USIM, eSIM, SIM programming and management
- [User Equipment](#user-equipment) - Phones, modems, UE simulators
- [Radio Access Network](#radio-access-network) - 2G/3G/4G/5G base stations, PHY and SDR on ESP32
- [Core Network](#core-network) - EPC, 5GC, MME, AMF, UPF, etc.
- [Interconnect](#interconnect) - IMS, SBC, SS7, Diameter
- [Wireline & Fixed Access](#wireline--fixed-access) - BNG, PON, DSL, DOCSIS, TR-069, PSTN/ISDN, Minitel
- [Protocols](#protocols) - Libraries and frameworks for telco protocols
- [Satellite Communication](#satellite-communication) - LEO/GEO satellite tooling
- [LPWAN / LoRaWAN](#lpwan--lorawan) - LoRaWAN network servers, gateways, simulators, tooling and LoRa mesh
- [Wi-Fi](#wi-fi) - 802.11 baseband, access point firmware, controllers and CSI sensing
- [Infrastructure](#infrastructure) - NFV, SDN, Kubernetes for telco
- [Orchestration](#orchestration) - Automation and deployment
- [Lab & Testbeds](#lab--testbeds) - Ready-to-use environments
- [Testing](#testing) - TTCN-3, load testing, validation
- [AI & Machine Learning](#ai--machine-learning) - LLMs, PHY/RF ML, network optimization, RL environments
- [Security](#security) - Research, tools, IMSI catcher detection, and talks
- [Learning Resources](#learning-resources) - Blogs, docs, tutorials
- [Organizations](#organizations) - Standards bodies and industry alliances
- [Community](#community) - Forums, mailing lists, Discord, Slack

---

## SIM Cards

### SIM/USIM Tools & Hardware

- [PySIM](https://osmocom.org/projects/pysim/wiki) `[2025-12]` - Set of tools to read/explore/decode and program (write) SIM/USIM/ISIM cards. Essential for managing programmable SIM cards.
- [sysmoISIM-SJA5](https://www.sysmocom.de/products/sim/sysmoisim-sja5/) - Latest generation programmable SIM/UICC/USIM/ISIM card with 3GPP Release 17 support. Ideal for lab/research networks.
- [sysmo-usim-tool](https://gitea.sysmocom.de/sysmocom/sysmo-usim-tool) - Utility for managing proprietary bits of sysmoUSIM/sysmoISIM programmable cards.
- [SIMTrace2](https://osmocom.org/projects/simtrace2) - Hardware device + firmware to trace communication between phone and SIM card. Supports card-side emulation. Works with [ngff-cardem](https://osmocom.org/projects/ngff-cardem/wiki).
- [SIMTester](https://github.com/srlabs/SIMTester) `[2023-02]` - Assess SIM card security: cryptanalytic attack surface and application attack surface.
- [GlobalPlatformPro](https://github.com/martinpaljak/GlobalPlatformPro) `[2026-11]` - CLI tool to load and manage applets on JavaCards, by Martin Paljak.
- [ant-javacard](https://github.com/martinpaljak/ant-javacard) `[2026-11]` - Ant task to build JavaCard applets (JavaCard 2.1.1 to 3.2.0). Used to build SIM Toolkit applets.
- [JCardEngine](https://github.com/martinpaljak/JCardEngine) `[2026-12]` - Java Card runtime simulator. Runs applet code without a physical card. Fork/rewrite of jcardsim, Apache 2.0.
- [mvn.javacard.pro](https://mvn.javacard.pro) - Maven repository for JavaCard developers. The `vnd.etsi` group holds the UICC and SIM JavaCard API export files from TS 102 241, TS 102 705 and TS 31.130: uicc-toolkit, sim-toolkit, uicc-usim-suci, uicc-usim-gba_u and more. Also Oracle JavaCard SDKs, GlobalPlatform API export files, and builds of GlobalPlatformPro, ant-javacard, JCardEngine and apdu4j. Every artifact is a reproducible repack of a public source.
- [ARA-M Applet](https://github.com/bertrandmartel/aram-applet) `[2018-02]` - ARA-M implementation for JavaCards by Bertrand Martel.
- ⚠️ [HelloSTK2](https://github.com/mrlnc/HelloSTK2) `[2025-01]` - Guide to build and install SIM-Toolkit applets.
- [SUPI with pysim](https://gist.github.com/mrlnc/01d6300f1904f154d969ff205136b753) - Notes on enabling SUPI with pysim.
- [asterix](https://github.com/suma12/asterix) `[2019-06]` - Framework for smartcard communication based on pyscard.
- [SimServerAndroid](https://github.com/zhuowei/SimServerAndroid) `[2022-07]` - Get SIM card ICCID and run 3G Authentication over ADB shell.
- [ScapySMS](https://github.com/mnemonic-no/ScapySMS) `[2021-10]` - Scapy implementation of SMS-SUBMIT and (U)SIM Application Toolkit command packets.
- [USIM-https-server](https://github.com/fasferraz/USIM-https-server) `[2022-02]` - USIM HTTPS server API exposing AKA authentication over HTTP. Useful for lab/testing setups.
- [swicc-pcsc](https://github.com/tomasz-lisowski/swicc-pcsc) `[2024-07]` - PC/SC IFD handler bridging swICC-based software SIM cards to PC/SC applications. Companion to swSIM/swICC.
- [android-apdu-proxy](https://gitea.osmocom.org/sim-card/android-apdu-proxy) - Android app acting as APDU proxy for UICC/eUICC/SE communication. Hosted on **Osmocom Gitea**.
- [kiopcgenerator](https://gitea.osmocom.org/fixeria/kiopcgenerator) - Ki/OPc USIM card key generation from Op and Transport keys. Hosted on **Osmocom Gitea**.
- [SIM Explorer](https://sourceforge.net/projects/sim-explorer/) - SIM card explorer/decoder using smart card readers. Browse filesystem, decode EF/DF, export Cellebrite-compatible XML. Hosted on **SourceForge**.
- [apdu4j](https://github.com/martinpaljak/apdu4j) `[2026-11]` - APDU-level smart card communication library for Java. PC/SC and remote JSON interfaces. From the GlobalPlatformPro author.
- [UiccBrowser](https://github.com/cheeriotb/UiccBrowser) `[2026-06]` - Android app to browse the file system of a UICC/eUICC via the OMAPI. From the ISD-R-AccessProvider author.
- [sim-toolkit-refresh](https://github.com/cheeriotb/sim-toolkit-refresh) `[2020-08]` - Java Card applet implementing the SIM Toolkit REFRESH proactive command for SIM/STK testing on Android.
- [osmocom-sim-tools (mirror)](https://github.com/cheeriotb/osmocom-sim-tools) `[2018-12]` - Active fork of Osmocom sim-tools with additional features for sysmoUSIM/sysmoISIM cards.
- [onomondo-softsim-cli](https://github.com/onomondo/onomondo-softsim-cli) `[2026-12]` - CLI tool to provision Onomondo SoftSIM profiles.
- [mcc-mnc-itu](https://github.com/onomondo/mcc-mnc-itu) `[2025-07]` - Library to look up MCC/MNC operator information from the official ITU dataset.
- [simshell](https://github.com/kurbatoff/simshell) `[2025-10]` - Interactive shell for SIM, GlobalPlatform and JavaCard VM operations over APDU.
- [TSMS](https://github.com/BSI-Bund/TSMS) `[2026-02]` - German BSI reference Java API and OpenAPI spec for a Trusted Service Management System (BSI-TR-03165), used to install and personalize JavaCard applets on smartphone secure elements.
- [uicc-chip-packages](https://github.com/CursedHardware/uicc-chip-packages) `[2024-01]` - UICC Chip Packaging.
- [imsi-pseudo](https://gitea.osmocom.org/cellular-infrastructure/imsi-pseudo) - IMSI Pseudonymization for 2G/3G/4G. Hosted on **Osmocom Gitea**.
- [sysmo-usim-tool](https://github.com/herlesupreeth/sysmo-usim-tool) `[2020-10]` - Modified version of sysmo-usim-tool
- [sim-tools](https://github.com/herlesupreeth/sim-tools) `[2021-01]` - Clone from the Osmocom sim-tools.git with added features
- [pysim](https://github.com/herlesupreeth/pysim) `[2025-05]` - Pysim repository from Osmocom with added features
- [osmo-subscr-impex](https://gitea.osmocom.org/sim-card/osmo-subscr-impex) - Osmocom subscriber authentication data importer/exporter. Hosted on **Osmocom Gitea**.
- [osmo-ccid-firmware](https://gitea.osmocom.org/sim-card/osmo-ccid-firmware) - USB CCID firmware project for (currently only) sysmoOCTSIM. Hosted on **Osmocom Gitea**.
- [osmo-sim-auth](https://gitea.osmocom.org/sim-card/osmo-sim-auth) - A command line tool for (U)SIM authentication. Hosted on **Osmocom Gitea**.
- [usim_modifier_v3](https://github.com/minghsu/usim_modifier_v3) `[2026-02]` - USIM editor for IMSI, ICCID, MCC/MNC, SPN, GID1 and GID2 on programmable cards.
- [kiopcgenerator](https://github.com/iotconnectivity/kiopcgenerator) `[2026-08]` - Generate Ki/eKi and OPc triplets and programming batches for sysmocom and programmable USIM cards.
- [globalplatform](https://github.com/kaoh/globalplatform) `[2026-12]` - C library and command-line tool (gpshell) for Open-/GlobalPlatform smart cards: applet loading, key management, secure channel.
- [oracle_javacard_sdks](https://github.com/martinpaljak/oracle_javacard_sdks) `[2026-11]` - Oracle JavaCard Classic SDKs packaged as a Git submodule for ant-javacard projects.
- [javacard-curated-list](https://github.com/crocs-muni/javacard-curated-list) `[2026-12]` - Curated list of open-source Java Card applets and related tooling, from CRoCS at Masaryk University.
- [scp](https://github.com/PeculiarVentures/scp) `[2026-05]` - Go implementation of GlobalPlatform Secure Channel Protocols SCP03 and SCP11. See also [gobalplatform](https://github.com/skythen/gobalplatform) (Go GlobalPlatform data structures) and [scp03](https://github.com/skythen/scp03).
- [osmo-ras](https://gitea.osmocom.org/osmocom/osmo-ras) - Osmocom Remote Administration Server for RAM-over-HTTP (GlobalPlatform SCP-81): OTA management of SIM/eUICC applets over HTTPS. Hosted on **Osmocom Gitea**.
- [scraw](https://github.com/tomasz-lisowski/scraw) `[2026-02]` - Cross-platform library that sends raw T=0 or T=1 APDUs to smart cards.
- [scsisim](https://github.com/ccoff/scsisim) `[2025-12]` - User-space Linux driver for USB SIM card readers that use SCSI.
- [wwan-go](https://github.com/damonto/wwan-go) `[2026-12]` - Go library for UICC, USIM and ISIM access through modems and readers.
- [Multi-IMSI Home Switcher](https://github.com/billzai/multi-imsi-home-switcher) `[2026-12]` - Diagnostic and recovery tool that switches Multi-IMSI roaming SIM and eSIM cards back to their home IMSI over PC/SC using standard 3GPP USAT/STK APDUs.

### eSIM / eUICC

- [eUICC and eSIM Developer Manual](https://euicc-manual.osmocom.org) - Comprehensive eSIM developer documentation from Osmocom.
- [Known eSIM Test Profiles](https://euicc-manual.osmocom.org/docs/rsp/known-test-profile/) - List of known test profiles for eSIM/eUICC testing and development.
- [lpac](https://github.com/estkme-group/lpac) `[2026-12]` - C-language implementation of a Consumer eSIM LPAd. Download/activate/deactivate profiles on eUICC.
- [EasyLPAC](https://github.com/creamlike1024/EasyLPAC) `[2026-12]` - lpac GUI Frontend for Linux and macOS.
- [OpenEUICC](https://github.com/estkme-group/openeuicc) `[2026-12]` - Fully open-source eSIM LPA (Local Profile Assistant) implementation for Android. System privilege required. Also available as [Magisk module](https://github.com/hzy132/OpenEUICC_for_Magisk).
- ⚠️ [~~LPAUnbound~~](https://github.com/Dr-TSNG/LPAUnbound) `[2026-08]` - Xposed module that unlocks the restricted eSIM LPA on HyperOS CN (Chinese Xiaomi) devices.
- [LPAd SM-DP+ Connector](https://github.com/Truphone/LPAd_SM-DPPlus_Connector) `[2023-05]` - Local Profile Assistant for Device (LPAd) SM-DP+ Connector.
- [Generic-eUICC-Test-Profile](https://github.com/GSMATerminals/Generic-eUICC-Test-Profile-for-Device-Testing-Public) `[2026-05]` - Standardized test profiles for embedded UICCs.
- [ISD-R Access Provider](https://github.com/cheeriotb/ISD-R-AccessProvider) `[2021-01]` - Content provider for communicating with ISD-R in soldered eSIM on Android (Pixel4).
- [rlpa-server](https://github.com/estkme-group/rlpa-server) `[2024-07]` - Remote LPA Server for eSIM profile management, from the lpac team.
- [esim-local-manager](https://github.com/Laiqingde/esim-local-manager) `[2026-12]` - Removes the region and count limits of the Samsung LPA on China-market phones, or drives the eUICC with lpac over QMI/QRTR. Root needed.
- [Flexible eSIM Transfer](https://github.com/doccstat/flexible-esim-transfer) `[2026-12]` - Xposed module that selects which eUICC (including removable eUICCs) receives Android eSIM transfers and downloads.
- [MiniLPA](https://github.com/EsimMoe/MiniLPA) `[2024-12]` - Professional cross-platform LPA UI for eSIM/eUICC management (GSMA SGP.22), built with Java Swing.
- [NekokoLPA](https://github.com/iebb/NekokoLPA) `[2026-12]` - Open-source LPA software for managing eSIM profiles on Android and iOS.
- [eUICC Probe](https://github.com/CursedHardware/euicc-probe) `[2025-10]` - eUICC diagnostic and probing tool in Kotlin. Inspect eUICC capabilities and profile information.
- [OpenRSP](https://github.com/Blockchain-Powered-eSIM/OpenRSP) `[2025-04]` - Open source Remote SIM Provisioning implementation for eSIM profile management.
- [smdpp](https://github.com/ianchen0119/smdpp) `[2026-01]` - Early-stage open SM-DP+ (Subscription Manager Data Preparation+) implementation for eSIM remote provisioning research.
- [onomondo-eim](https://github.com/onomondo/onomondo-eim) `[2026-03]` - Open implementation of an eIM (eUICC IoT Manager) per GSMA SGP.31 for IoT eSIM remote provisioning. From Onomondo.
- [onomondo-ipa](https://github.com/onomondo/onomondo-ipa) `[2026-12]` - IoT Profile Assistant (IPA) implementation per SGP.32 providing on-device functions for SGP.32 eUICC provisioning by an SM-DP+. From Onomondo.
- [euicc-go](https://github.com/damonto/euicc-go) `[2026-12]` - Pure-Go implementation of the eUICC profile management protocol (SGP.22). Building block for LPA tooling.
- [notccid](https://github.com/estkme-group/notccid) `[2024-10]` - ESTKme-RED reader protocol, the non-CCID protocol used by the ESTKme programmable eSIM reader/writer hardware.
- [NekokoLPA2](https://github.com/iebb/NekokoLPA2) `[2026-12]` - Second-generation cross-platform open-source LPA UI for eSIM management on Android/iOS, by the original NekokoLPA author.
- [remocard](https://github.com/iebb/remocard) `[2026-01]` - Remote OMAPI companion app for NekokoLPA2, exposing a phone's secure element/eUICC over the network for remote LPA operations.
- [SecureElementAccessBypass](https://github.com/EsimMoe/SecureElementAccessBypass) `[2023-12]` - Android module to bypass SE ARA & ARF access restrictions for full SE access. Used in eUICC/SIM research on locked-down devices.
- [gsma-sgp22-asn1](https://github.com/CursedHardware/gsma-sgp22-asn1) `[2023-12]` - Standalone GSMA SGP.22 ASN.1 schema definitions extracted for use in eSIM tooling and codegen.
- [eSIM Wallet](https://github.com/Blockchain-Powered-eSIM/eSIM-Wallet) `[2024-06]` - Mobile eSIM wallet app, the user-facing companion to OpenRSP. From the Blockchain-Powered-eSIM project.


- [XiaomiEsimLPA](https://github.com/tehcneko/XiaomiEsimLPA) `[2026-01]` - A Magisk/KernelSU module trying to add native eSIM management support for Xiaomi devices with MIUI and Xiaomi HyperOS.
- ⚠️ [HookEuicc](https://github.com/Unicorn369/HookEuicc) `[2026-09]` - Xposed module that spoofs eSIM support on Android devices in order to obtain eSIM activation codes (Chinese).
- [luci-app-epm](https://github.com/stich86/luci-app-epm) `[2025-10]` - LuCI app to manage eSIM Profile on OpenWrt Web Interface.
- [oneplus13t-esim](https://github.com/kinginu/oneplus13t-esim) `[2026-08]` - A Magisk module to enable native eSIM profile management for physical SIMs (e.g., 5ber, eSTK.me) directly with in the ColorOS settings app.
- ⚠️ [~~ecp-lpa-sdk-decompiled~~](https://github.com/CursedHardware/ecp-lpa-sdk-decompiled) `[2024-08]` - ECP LPA SDK (Decompiled).
- [YggdraSIM](https://github.com/1oT/YggdraSIM) `[2026-12]` - Python toolkit for SIM/eSIM and eUICC work: SCP03, SCP80, SCP11 (relay, local, eIM), SAIP profile packages, and a simulated UICC/eUICC engine. Uses upstream pySim dependencies.
- [esim-qrcode-portal](https://github.com/CursedHardware/esim-qrcode-portal) `[2026-07]` - eSIM QRCode Portal.
- ⚠️ [luci-app-hermes-euicc](https://github.com/KilimcininKorOglu/luci-app-hermes-euicc) `[2026-08]` - LuCI Web Interface App for Managing eSIM Profiles via Hermes eUICC.
- [openeuicc-bridge](https://github.com/Laiteux/openeuicc-bridge) `[2026-02]` - An Android ContentProvider that exposes OpenEUICC/EasyEUICC LPA functionality via ADB, enabling programmatic eSIM profile management.
- [euicc-manual](https://gitea.osmocom.org/sim-card/euicc-manual) - Osmocom eUICC and eSIM Developer Manual. Hosted on **Osmocom Gitea**.
- [gsma-esim-iot](https://gitea.osmocom.org/sim-card/gsma-esim-iot) - playground for exploring GSMA IoT eSIM. Hosted on **Osmocom Gitea**.
- [eSIM-SMS-Forwarder](https://github.com/cyDione/eSIM-SMS-Forwarder) `[2026-03]` - eUICC/eSIM管理 短信接收与转发
- [onomondo-traffic](https://github.com/onomondo/onomondo-traffic) `[2025-04]` - Fetch your organization's traffic based on ip, iccid, or simid
- Additional sim-card sub-projects: [aram-applet](https://gitea.osmocom.org/sim-card/aram-applet), [hello-stk](https://gitea.osmocom.org/sim-card/hello-stk), [sim-tools](https://gitea.osmocom.org/sim-card/sim-tools), [simtrace2](https://gitea.osmocom.org/sim-card/simtrace2)
- [sigmo](https://github.com/damonto/sigmo) `[2026-12]` - Self-hosted web UI and API for managing ModemManager-based cellular modems and eSIM profiles.
- [react-native-sim-cards-manager](https://github.com/odemolliens/react-native-sim-cards-manager) `[2025-11]` - React Native plugin to manage SIM cards and eSIM.
- [SimAdmin](https://github.com/3899/SimAdmin) `[2026-11]` - SIM/eSIM, cellular network, SMS and DDNS management system for cellular CPE, travel routers and soft routers.
- [nothing-euicc](https://github.com/reindex-ot/nothing-euicc) `[2026-02]` - Magisk module that force-enables the eUICC (eSIM) on Nothing phones.
- [7600lpa](https://github.com/assofour/7600lpa) `[2026-04]` - SGP.22 eSIM LPA for the SIM7600G-H module: profile download, install and enable.
- [lumina-euicc](https://github.com/Syngnat/lumina-euicc) `[2026-08]` - Flutter UI for eUICC/eSIM profile management, aligned with EasyEUICC.
- [luci-app-lpac](https://github.com/tsaQB/luci-app-lpac) `[2026-10]` - Native LuCI front-end for the lpac eSIM manager on OpenWrt.
- [Japanese_ICCardReader](https://github.com/reindex-ot/Japanese_ICCardReader) `[2026-03]` - Compatibility database of PC/SC smart card readers for removable eUICC chips.
- [openiotrsp](https://github.com/openiotrsp/openiotrsp) `[2026-12]` - Open-source SGP.32 eIM (eSIM IoT remote Manager) implementation.
- [eSIM-Tools](https://github.com/Silentely/eSIM-Tools) `[2026-12]` - Web toolset that converts a Giffgaff or Simyo physical SIM to an eSIM, with device swap and QR code generation.
- [dell-dw5821e-dw5829e-esim-linux](https://github.com/freedomcomedelivery/dell-dw5821e-dw5829e-esim-linux) `[2026-10]` - eSIM on Dell DW5821e/DW5829e (Snapdragon X20) modems under Linux: lpac profiles, QMI/PPP data sessions and udev rules.
- [glinet-slate7-esim](https://github.com/mrukavishnikov/glinet-slate7-esim) `[2026-08]` - eSIM management UI for the GL.iNet Slate 7 with a USB Quectel modem. Switch, rename, delete and download profiles from the router.
- [8bercue](https://github.com/sidnvy/8bercue) `[2026-10]` - Android eSIM manager for removable eUICCs such as 5ber, with no vendor account. Beta.
- [esim-on-sim](https://github.com/Vinciepincie/esim-on-sim) `[2026-11]` - Android app to use and manage eSIM profiles on removable eUICC cards without the card maker's app.
- [pixel-watch-esim-writer](https://github.com/AllMySlop/pixel-watch-esim-writer) `[2026-10]` - Provision an eSIM profile to a Pixel Watch from a QR code.
- [luci-app-e5-esim](https://github.com/XiaoMengXinX/luci-app-e5-esim) `[2026-11]` - LuCI eSIM management app for OpenWrt E5 devices, built on lpac: profile enable, disable, rename and delete, activation-code download, notifications and multi-SE (ESTKme) cards.
- [Remoble](https://github.com/Alumnae/remoble) `[2026-11]` - Android and iOS BLE-to-HTTP bridge that exposes a Bluetooth eUICC reader through the RemoCard v2 API for remote eUICC management from NekokoLPA2.
- [HyperOS4-ESTKme-eSIM-LPA](https://github.com/jabe1122/HyperOS4-ESTKme-eSIM-LPA) `[2026-11]` - Xiaomi HyperOS 4 module for removable ESTKme eSIM cards: OMAPI SIM2 bridge and integration with the system LPA.
- [eSIM-Matrix](https://github.com/hg552/eSIM-Matrix) `[2026-11]` - Remote eSIM profile switching from a spare Android phone: baseband roaming watchdog, profile download and SMS/OTP forwarding gateway.
- [esp32-euicc](https://github.com/cyyself/esp32-euicc) `[2026-12]` - Firmware that turns an ESP32-S3 into a consumer eUICC (SGP.22) wired to the SIM contacts of a phone or modem. Ships the public SGP.26 test certificates, so it works with test SM-DP+ servers such as osmo-smdpp.
- [freersp](https://github.com/cyyself/freersp) `[2026-12]` - SM-DP+ (GSMA SGP.22 v2, ES9+) with a built-in SM-DS, written in Rust. For private LTE/IMS networks and test eUICCs (SGP.26).

### SIM Emulation & Virtualization

See also: [VoLTE/VoWiFi & Carrier Privileges](#voltevowifi--carrier-privileges).

- [swSIM](https://github.com/tomasz-lisowski/swsim) `[2026-11]` - A software-only SIM card.
- [swICC](https://github.com/tomasz-lisowski/swicc) `[2026-11]` - Framework for creating smart cards (ICC-based cards with contacts).
- [vsmartcard](https://github.com/frankmorgner/vsmartcard) `[2026-12]` - Umbrella project for emulation of smart card readers or smart cards.
- [Onomondo UICC](https://github.com/onomondo/onomondo-uicc) `[2026-12]` - Pure software implementation/emulation of SIM/UICC/USIM functionalities.
- [osmo-remsim](https://osmocom.org/projects/osmo-remsim/wiki) - Forward SIM card traffic to a remote SIM card via TCP/IP.
- [mobile-atlas](https://github.com/sbaresearch/mobile-atlas) `[2025-11]` - Geographically decouple SIM card and modem for scalable measurement platforms.
- [softsim-quecopen-unisoc-lte](https://github.com/onomondo/softsim-quecopen-unisoc-lte) `[2026-12]` - Onomondo SoftSIM integration for Quectel LTE modules using the UNISOC SDK, extending SoftSIM beyond the Nordic nRF91.
- [Onomondo SoftSIM](https://github.com/onomondo/nrf-softsim) `[2026-12]` - SoftSIM integration for Nordic Semiconductor nRF91 Series. Software-based SIM for IoT. From Onomondo.
- [osmo-remsim](https://gitea.osmocom.org/sim-card/osmo-remsim) - Osmocom Remote SIM Software Suite. Hosted on **Osmocom Gitea**.
- [simLAB](https://github.com/kamwar/simLAB) `[2026-04]` - Smartcard editor and SIM/SAT simulator for exploring and emulating SIM/USIM card behavior.

### VoLTE/VoWiFi & Carrier Privileges

- [UICC_SIM_Wiki](https://github.com/herlesupreeth/UICC_SIM_Wiki) `[2019-12]` - SIM part of steps involved in enabling UICC carrier privileges.
- [CoIMS_Wiki](https://github.com/herlesupreeth/CoIMS_Wiki) `[2025-10]` - Guide for overriding IMS settings to enable VoLTE/VoWiFi using Carrier Privileges. Companion app: [CoIMS](https://play.google.com/store/apps/details?id=com.sherle.coims).
- [pixel_ims_module](https://github.com/cxOrz/pixel_ims_module) `[2024-04]` - Magisk module that enables VoLTE, VoNR, and Wi-Fi Calling on rooted Pixel devices by modifying carrier config boolean flags.
- [aram-cardlet](https://github.com/cheeriotb/aram-cardlet) `[2018-12]` - Sample Java Card ARA-M applet for the Android Secure Element CTS, useful for carrier-privilege experimentation on SIMs.
- [App ARA-M Calculator](https://github.com/EsimMoe/AppARA-MCalculator) `[2023-12]` - Helper to compute the App ARA-M hash needed for Android carrier-privilege rules and SE access entries.
- [IMS-DC SDK (5G New Calling)](https://github.com/GSMATerminals/IMS-DC-SDK-Open-Source) `[2026-12]` - GSMA-published 5G New Calling Terminal SDK. Adds an IMS Data Channel on top of IMS audio/video and exposes AIDL interfaces for building data-channel apps (file sharing, doodle, customer service line). From China Telecom Research Institute via GSMA Terminals.
- [Pixel IMS (pixel-volte-patch)](https://github.com/kyujin-cho/pixel-volte-patch) `[2026-12]` - Rootless replacement for the Tensor Pixel VoLTE/IMS patch. Related Pixel IMS tooling: [Carrier IMS / TurboIMS](https://github.com/ryfineZ/carrier-ims-for-pixel) `[2026-02]`, [TurboIMS config tool](https://github.com/Turbo1123/TurboIMS) `[2025-10]`, [ImsForPixel](https://github.com/svenuks/ImsForPixel) `[2026-06]` (rootless VoLTE/VoNR/VoWiFi, no Shizuku), [Pixel 5G/VoLTE enabler](https://github.com/WZL203/Pixel-turn-on-5G-Volte-and-automatically-register-with-IMS) `[2025-10]`, [PixelIMS](https://github.com/VinujaHerath/PixelIMS) `[2026-05]` (for carriers without official Pixel support), [Pixel-IMS-5G](https://github.com/barrylk/Pixel-IMS-5G) `[2026-08]` (Shizuku-powered 5G/VoLTE/VoNR enabler with Tensor radio diagnostics).
- [phhims-volte-o2](https://github.com/Silvertax/phhims-volte-o2) `[2026-12]` - KernelSU/Magisk module for VoLTE and SMS over IMS on the Snapdragon Galaxy S20 FE, with the open-source PhhIms stack.
- [Samsung-IMS-Patcher](https://github.com/rezaf28/Samsung-IMS-Patcher) `[2025-09]` - LSPosed module to unlock Samsung-restricted carrier features on rooted Galaxy devices (VoWiFi, VoLTE, ViLTE, RCS, SMS over IP).
- [VoHive](https://github.com/1239t/vohive) `[2026-07]` - Management and proxy platform for Qualcomm 4G/LTE/5G modules: VoWiFi/IMS calling, SMS send/receive, and eSIM management (Chinese). Docker images: [vohive-docker](https://github.com/dannyge/vohive-docker).
- [mdd-sim-gateway](https://github.com/MddIdd/mdd-sim-gateway) `[2026-12]` - Self-hosted SIM/eSIM gateway for VoWiFi calling, SMS, cellular data and isolated regional egress.
- [lgv60-ims-volte-vowifi-lineageos](https://github.com/greatluke/lgv60-ims-volte-vowifi-lineageos) `[2026-10]` - VoLTE and VoWiFi configuration overlay for the LG V60 ThinQ on LineageOS.
- [joan-volte-lineage](https://github.com/ShapeShifter499/joan-volte-lineage) `[2026-11]` - Native IMS/VoLTE bring-up for the LG V30 on LineageOS with SIP/AKA and IPsec support.
- [Pixel-VoLTE-VoWIFI-5G-Enabler](https://github.com/EstebanForge/Pixel-VoLTE-VoWIFI-5G-Enabler) `[2026-08]` - Magisk module that enables VoLTE, VoWiFi and 5G on Google Pixels in unsupported countries.
- [android_vendor_mediatek_ims](https://github.com/techyminati/android_vendor_mediatek_ims) `[2026-02]` - Common MediaTek IMS implementation for Android S+ VNDK targets, for custom ROM VoLTE/VoWiFi bringup.
- [CarrierSIM](https://github.com/ios-bundles/CarrierSIM) `[2026-10]` - Installs carrier bundles on iPhone and iPad to enable VoWiFi, 5G and EVS for operators in Russia and Belarus.
- [pixel-5g](https://github.com/SaeedDev94/pixel-5g) `[2026-11]` - Android app that configures the NR mode of the Google Pixel modem.
- [NetToggle](https://github.com/Dhangofa/NetToggle) `[2026-10]` - Android Quick Settings tiles to switch between 5G only (SA/NR), LTE only and preferred network modes.
- [VoWin](https://github.com/unikgyd/VoWin) `[2026-10]` - VoWiFi client for Windows, in C#.
- [voLTE-exynos](https://github.com/zombienerd8000/voLTE-exynos) `[2026-09]` - VoLTE for Samsung Exynos devices on custom ROMs such as LineageOS, with PhhIms and a microphone routing fix.
- [carrier-ims](https://github.com/NKU100/carrier-ims) `[2026-09]` - LSPosed module that enables VoLTE, VoWiFi, ViLTE and VoNR. It injects the carrier configuration on the read path.
- [volte-toggle](https://github.com/charlie-xing/volte-toggle) `[2026-09]` - Enables VoLTE, VoNR and 5G SA for Chinese operator SIMs on Google Pixel without root.
- [shannon-pixel-modem-tweaks-app](https://github.com/davwheat/shannon-pixel-modem-tweaks-app) `[2026-03]` - Android app that applies mobile network tweaks to Google Pixel phones with Samsung Shannon modems.
- [5G Network Mode Switcher](https://github.com/OpenAppsLabs/5G) `[2026-11]` - Android app that switches the preferred network mode, for example NR only.
- [SimMaster](https://github.com/autisticryptic/SimMaster) `[2026-12]` - IMS and VoWiFi registration with voice and video calls, SMS tasks and Asterisk trunk support. Documentation in Chinese.
- [OP-Band-Control](https://github.com/nhCoder/OP-Band-Control) `[2026-08]` - KernelSU module for live LTE/5G NR monitoring and per-SIM band selection on Android.
- [VoLTEEnabler](https://github.com/HeshamNoaman/VoLTEEnabler) `[2026-10]` - Rootless Android app (Shizuku) to enable VoLTE and IMS settings on Samsung One UI.
- [bb10-volte (Octo-o-o-o)](https://github.com/Octo-o-o-o/bb10-volte) `[2026-12]` - Enables VoLTE on BlackBerry Q10, Q20 and Passport for the three Chinese carriers. Experimental.
- [bb10-volte (bb10root)](https://github.com/bb10root/bb10-volte) `[2026-11]` - VoLTE support add-on for BlackBerry 10 devices.
- [TideCard](https://github.com/DustinYe/TideCard-Android) `[2026-10]` - Android tool that changes the SIM region configuration without root, through wireless debugging.
- [VoWiFiX](https://github.com/iniwex5/VoWiFiX) `[2026-12]` - Native-baseband VoWiFi and international roaming enhancements for Qualcomm phones, as a KernelSU/Magisk/LSPosed module (Chinese).
- [vowifi-ims](https://github.com/jiang551518/vowifi-ims) `[2026-12]` - Software VoWiFi (IKEv2/EAP-AKA and IMS) that registers as the Android IMS service for native calls and SMS. KernelSU/Magisk module with a WebUI (Chinese).
- [SamsungRegionOverride](https://github.com/RitelDevs/SamsungRegionOverride) `[2026-12]` - Temporarily changes the SIM region that Android reports to Samsung and other region-locked apps. Uses Shizuku, no root.
- ⚠️ [~~Trrn~~](https://github.com/UserJoo9/Trrn) `[2026-12]` - Turns a SIM-holding Android phone into a home cellular gateway, relaying two-way voice calls (CallKit), dual-SIM controls and SMS over Wi-Fi.
- [OpenU60](https://github.com/Yakultt-t/openu60) `[2026-12]` - Router agent and UI for the ZTE U60 Pro (MU5250) 5G pocket router that bridges the SIM card's SMS, MMS and VoLTE calls over Wi-Fi.
- [carrier-ims-for-pixel-xposed](https://github.com/AxoNex/carrier-ims-for-pixel-xposed) `[2026-12]` - Xposed module for Tensor Pixel phones on Android 16+: VoLTE, VoNR, VoWiFi and 5G settings, with automatic IMS re-registration.


## User Equipment

### 4G

See also: [SDR on ESP32](#sdr-on-esp32).

- [srsUE](https://github.com/srslte/srslte) `[2026-12]` - UE 4G modem part of the srsLTE project.
- [srsUE PR external NAS](https://github.com/srsLTE/srsLTE/pull/474) `[2026-12]` - a PR for srsLTE for external NAS message injection.
- [OAI UE](https://gitlab.eurecom.fr/oai/openairinterface5g/wikis/home) `[2026-12]` - Open Air Interface software UE (lte-uesoftmodem for 4G, nr-uesoftmodem for 5G NR) to run on SDR-based radios or the RF simulator.
- [UZ801-LTE-USB-MODEM](https://github.com/theXappy/UZ801-LTE-USB-MODEM) `[2026-03]` - Research notes and tooling for the cheap UZ801 4G LTE USB modem (MSM8916-based) sold on AliExpress.
- [ril](https://github.com/hamsadev/ril) `[2026-12]` - C library for interfacing with Quectel cellular modules: AT command handling, SMS, TCP/IP, GNSS.
- [koppar-lte-modem](https://github.com/Koppar-AI/koppar-lte-modem) `[2026-11]` - Open-hardware KiCad board for LTE data, SMS and voice over USB-C, with call audio on USB.
- [huawei-lte-api](https://github.com/Salamek/huawei-lte-api) `[2026-12]` - Python API for Huawei LTE modems and routers.
- [cake-autorate](https://github.com/lynxthecat/cake-autorate) `[2026-12]` - Adjusts CAKE shaper bandwidth to cut latency and jitter on variable-rate 4G, 5G and Starlink links.
- [MU300-Linux](https://github.com/dikeckaan/mu300-linux) `[2026-12]` - Linux (Ubuntu or OpenWrt) next to Android on the ZTE F50, MU300 and U30 Air 5G hotspots (Unisoc T760): installer, vendor kernel and mainline kernel.
- [s21-modem](https://github.com/PhialsBasement/s21-modem) `[2026-12]` - Native modem stack for the Galaxy S21 Ultra on postmarketOS: boots the Shannon modem, runs VoLTE (IMS) itself and exposes the modem through ModemManager.
- [NoModem](https://github.com/jonathanmuller/NoModem) `[2026-12]` - LTE on an ESP32-S3 without a modem chip or SIM card: the Wi-Fi radio becomes a software-defined LTE phone with a SoftSIM, IP, UDP and TCP. Includes a receive-only cell scanner. See also [nomodem-relay](https://github.com/alphafox02/nomodem-relay), an Ethernet-to-LTE sensor relay.
- [newmodem](https://github.com/HeroesLament/newmodem) `[2026-12]` - 5G NR UE in `no_std` Rust for the ESP32-S3. It registers and hands over against an OCUDU cell, in simulation and over the air with the chip's own radio.

### 2G

- [OsmocomBB](https://osmocom.org/projects/baseband/wiki) - Open Source implementation of a 2G Mobile Station, including baseband firmware/PHY, L2, L3, etc.  Works with phones using TI Calypso chipset; SDR PHY is work-in-progress
- [FreeCalypso](https://www.freecalypso.org/) - Volunteer project building software derived from leaked source code for the TI calypso project
- [nokia-dct3-emulator](https://github.com/djr-747/nokia-dct3-emulator) `[2026-12]` - Open-source emulator and analysis toolkit for Nokia DCT3 phones (3310, 3410, 5210, 8210 and more). Boots real firmware in the browser (WASM) or a native SDL GUI; bring your own firmware.
- [tw-e1abis-mgw](https://gitea.osmocom.org/themwi/tw-e1abis-mgw) - MGCP-speaking media gateway for E1 Abis, for use with OsmoBSC and E1 BTS. Hosted on **Osmocom Gitea**.

### Diagnostics, Monitor mode

- [SCAT](https://github.com/fgsect/scat) `[2026-10]` - this application parses diagnostic messages of Qualcomm and Samsung baseband through USB, and generates a stream of GSMTAP packet containing cellular control plane messages.
- [QCSuper](https://github.com/P1sec/QCSuper) `[2026-12]` - QCSuper is a tool communicating with Qualcomm-based phones and modems, allowing to capture raw 2G/3G/4G radio frames, among other things.
- [SnoopSnitch](https://github.com/srlabs/snoopsnitch) `[2022-05]` - Android app that collects and analyzes mobile radio data to detect fake base stations, user tracking, and OTA updates via the DIAG protocol on a rooted phone. From SRLabs.
- [Diag-parser](https://github.com/moiji-mobile/diag-parser) `[2017-11]` - Parse the Qualcomm DIAG format and convert 2G, 3G and 4G radio messages to Osmocom GSMTAP for analysis in wireshark and other utilities.
- [LTE_monitor_c2xx](https://github.com/P1sec/LTE_monitor_c2xx) `[2014-11]` - The purpose of LTE_monitor_c2xx is to provide a LTE message debugging solution for Samsung C2xx-based chipsets.
- [XGoldmon](https://github.com/2b-as/xgoldmon) `[2013-12]` - xgoldmon is a small tool to convert the messages output by the USB logging mode of phones with Intel/Infineon XGold baseband processor.
- [Modmobmap](https://github.com/PentHertz/Modmobmap) `[2025-12]` - Map 2G/3G/4G and more cellular networks in real live with a simple smart phone, pretty much like osmocomBB monitoring feature.
- [LTE-CellScanner](https://github.com/Evrytania/LTE-Cell-Scanner) `[2019-02]` - This is a collection of tools to locate and track LTE basestation cells using very low performance RF front ends.
- [LTE-CellScanner-SDR-X](https://github.com/JiaoXianjun/LTE-Cell-Scanner) `[2024-01]` - An OpenCL accelerated TDD/FDD LTE Scanner (from rtlsdr/hackRF/bladeRF A/D samples to PDSCH output and RRC SIB messages decoded).
- [LTESniffer](https://github.com/SysSec-KAIST/LTESniffer) `[2024-10]` - An Open-source LTE Downlink/Uplink Eavesdropper
- [FALCON](https://github.com/falkenber9/falcon) `[2023-10]` - FALCON - Fast Analysis of LTE Control channels.
- [osmo-qcdiag](https://osmocom.org/projects/osmo-qcdiag/wiki) - Osmocom project for decoding Qualcomm DIAG messages. Use @hoernchen/gsmtap@ branch to feed 2G/3G/4G/SIM messages from DIAG into wireshark ia GSMTAP.
- [mbn-mcfg-tools](https://github.com/sbaresearch/mbn-mcfg-tools) `[2024-07]` - Tools for parsing, extracting, and packing Qualcomm MBN MCFG (Modem Configuration) files. From the mobile-atlas team at SBA Research.
- [TowerCollector](https://github.com/zamojski/TowerCollector) `[2026-10]` - Android contributor app for OpenCellID and BeaconDB. Records GPS-tagged GSM/UMTS/LTE/5G cell observations and uploads them to open cell databases.
- [gsm-parser](https://github.com/srlabs/gsm-parser) `[2021-11]` - SRLabs GSM/UMTS parser used by the SnoopSnitch backend for analyzing baseband logs and signaling.
- [CellularInfo](https://github.com/DevelopCubeLab/CellularInfo) `[2026-12]` - iOS TrollStore app exposing detailed cellular radio information.
- [libqmi](https://github.com/linux-mobile-broadband/libqmi) `[2026-11]` - The freedesktop.org WWAN modem stack (GitHub mirrors): QMI library, [libmbim](https://github.com/linux-mobile-broadband/libmbim) (MBIM library), [libqrtr-glib](https://github.com/linux-mobile-broadband/libqrtr-glib) (QRTR bus library) and the [ModemManager](https://github.com/linux-mobile-broadband/ModemManager) daemon.
- [WiresharkQMIDissector](https://github.com/dnlplm/WiresharkQMIDissector) `[2025-10]` - Wireshark dissector for the QMI protocol used by Qualcomm-based modems.
- [luci-app-3ginfo-lite](https://github.com/4IceG/luci-app-3ginfo-lite) `[2026-10]` - OpenWrt LuCI status page for 3G/LTE/5G modems: band, signal and serving-cell details. Companions from the same author: [luci-app-modemband](https://github.com/4IceG/luci-app-modemband) `[2026-05]` (LTE/5G band locking UI) and [luci-app-modemdata](https://github.com/4IceG/luci-app-modemdata) `[2026-07]` (modem data visualization).
- [RM520N-GL](https://github.com/4IceG/RM520N-GL) `[2026-12]` - Community resource hub for the Quectel RM520N-GL 5G module: firmware, AT commands and OpenWrt integration notes.
- [EC25Toolbox](https://github.com/skyrocketingHong/EC25Toolbox) `[2026-12]` - macOS menu bar toolbox for Quectel EC25 and reconfigured DJI Cellular Dongle LTE modems: SMS, eSIM/eUICC via lpac, VoWiFi/IMS toggles.
- [CellDock](https://github.com/celldock/celldock-for-mac) `[2026-11]` - macOS menu bar app for the QDC507 USB cellular module: data, SMS, calls with recording, eSIM profiles and per-module SOCKS5 proxies. Source available, non-commercial license.
- [VoCat](https://github.com/MengMengCode/VoCat) `[2026-12]` - Web control panel and engineering toolkit for Quectel EC20/EC25-class cellular modems, in Go.
- [edl](https://github.com/bkerler/edl) `[2026-11]` - Qualcomm Firehose, Sahara, Streaming and Diag tools for EDL mode: flash, dump and diagnose Qualcomm modems and phones.
- [Modem-extras](https://github.com/4IceG/Modem-extras) `[2026-06]` - Compiled OpenWrt packages for cellular modem tools: sms-tool, 3ginfo, qfirehose and more.
- [luci-app-qfirehose](https://github.com/4IceG/luci-app-qfirehose) `[2026-05]` - LuCI web interface for QFirehose to flash Qualcomm modem firmware from OpenWrt.
- ⚠️ [~~QC-Native-Diag~~](https://github.com/alisakkaf/QC-Native-Diag) `[2026-09]` - Standalone Qualcomm DIAG tool written in C++, no vendor DLLs required.
- [qttyforge](https://github.com/iamromulan/qttyforge) `[2026-06]` - Daemon for the application processor of Qualcomm modems that exposes AT and Diag/DM tty ports.
- [NuModem](https://github.com/Nuxtack-tw/NuModem) `[2026-10]` - Single-file web tool using the Web Serial API to send and test AT commands on Quectel EG800K-class 4G modems.
- [qcom-efs-browser](https://github.com/catxeon/qcom-efs-browser) `[2026-11]` - Android app to browse, backup and edit a Qualcomm modem's EFS filesystem over DIAG.
- [bandctl](https://github.com/raz123/bandctl) `[2026-08]` - KernelSU module for LTE and 5G NR band locking and modem diagnostics on Qualcomm basebands.
- [QcnTool.Cli](https://github.com/Xiaobocai08/QcnTool.Cli) `[2026-02]` - CLI tool to read and write Qualcomm NV/QCN data and query DIAG interfaces.
- [fastbeam](https://codeberg.org/FastBeam/fastbeam) `[2026-08]` - Open broadband RF measurement module (1 MHz–10 GHz) for capturing microsecond pulse emissions of 5G networks. Hosted on **Codeberg**.
- [mediatek-lte-baseband-re](https://github.com/cyrozap/mediatek-lte-baseband-re) `[2026-09]` - Notes and utilities for reverse engineering the MediaTek LTE baseband and its Coresonic DSP. Pair with [ghidra-mtk-loader](https://github.com/nccgroup/ghidra-mtk-loader) (Ghidra loader for MediaTek md1img modem firmware images).
- [sedbgmux](https://gitea.osmocom.org/fixeria/sedbgmux) - DebugMux client for Sony Ericsson phones and modems. Hosted on **Osmocom Gitea**.
- [DiagNG](https://github.com/P1sec/DiagNG) `[2026-12]` - Successor of QCSuper from P1 Security. Captures 2G/3G/4G/5G air interface traces through the Qualcomm diagnostic interface.
- [Network Survey](https://github.com/christianrowlands/android-network-survey) `[2026-12]` - Android app that surveys cellular, Wi-Fi, Bluetooth and GNSS networks and logs to GeoPackage, CSV or MQTT.
- [WirelessSignalMeter](https://github.com/niceboat0/WirelessSignalMeter) `[2026-12]` - Android LTE/5G NR signal measurement with Qualcomm DIAG signalling, QMDL recording and a cell map. Based on Network Survey.
- [BaseTrace](https://github.com/seemoo-lab/BaseTrace) `[2026-05]` - Framework to research the interface between the iPhone application processor and its baseband. From SEEMOO Lab.
- [quectel-rgmii-toolkit](https://github.com/iamromulan/quectel-rgmii-toolkit) `[2026-12]` - Toolkit for the application processor of Quectel RM5xx 5G modules: AT command access, web UI and package management.
- [sprd-vcom-driver](https://github.com/mohyfahim/sprd-vcom-driver) `[2026-08]` - Linux USB serial driver for UNISOC/SPRD LTE dongles (1782:000c) that gives AT command access.
- [modem](https://github.com/warthog618/modem) `[2026-06]` - Go driver for AT-based modems, with GSM SMS send and receive support.
- [ransack](https://github.com/alphafox02/ransack) `[2026-08]` - Passive multi-RAT cellular survey platform (GSM, LTE, 5G NR, NB-IoT, Qualcomm modem) into one SQLite database, with a REST API.
- [aristoteles](https://github.com/seemoo-lab/aristoteles) `[2026-09]` - Wireshark dissector for the Apple Remote Invocation (ARI) protocol between Intel basebands and the iOS CommCenter.
- [quectel-5g-tools](https://github.com/vjt/quectel-5g-tools) `[2026-12]` - Parser and monitor for cell information from Quectel 5G modems.
- [QcomBaseband](https://github.com/UniXNU/QcomBaseband) `[2026-12]` - Qualcomm baseband bridge and SC7180 IPA data path for XNU.
- [bunnylock](https://github.com/btsearch/bunnylock) `[2026-12]` - Android app for LTE and 5G band, RAT and cell locking without root, through Shizuku.
- [GhostMode](https://github.com/Foxlape/GhostMode) `[2026-12]` - Android app that makes the phone unreachable for incoming calls while LTE and 5G data keep working. Uses Shizuku or root.
- [netmonster-core](https://github.com/mroczis/netmonster-core) `[2026-11]` - Android library over the Telephony SDK that validates RIL cell data and backports NR and signal fields to older releases.
- [SignalScope](https://github.com/lwh0630/SignalScope) `[2026-11]` - Android inspector for SIM, LTE, 5G, Wi-Fi and GNSS data: serving-cell details and latency tests.
- [5G-Proxy-Pro](https://github.com/tokyoxpa3/5G-Proxy-Pro) `[2026-12]` - Android app that locks the phone to the cellular network and shares it as a SOCKS5 proxy.
- [HaxaWave](https://github.com/HaxaWave/haxawave) `[2026-11]` - Runs custom code on a Qualcomm phone modem's Hexagon DSP; first application turns a Qualcomm MSM8916 handset into a receive-only SDR up to 14.8 MS/s.
- [qcom-rfcard-efs-override](https://github.com/jason5545/qcom-rfcard-efs-override) `[2026-12]` - Adds LTE carrier-aggregation combos on recent Qualcomm modems by overriding the RF card files in the modem EFS.

## Radio Access Network

### O-RAN / RIC

- [O-RAN Software and seed code](https://o-ran-sc.org) - The O-RAN Software Community (SC) is a collaboration between the O-RAN Alliance and Linux Foundation with the mission to support the creation of software for the Radio Access Network (RAN). Introduction to O-RAN in a [LF video](https://www.youtube.com/watch?v=iJyb0pCWDKo). RIC platform (Gerrit mirrors): [ric-plt-e2](https://github.com/o-ran-sc/ric-plt-e2), [ric-plt-e2mgr](https://github.com/o-ran-sc/ric-plt-e2mgr), [ric-plt-ric-dep](https://github.com/o-ran-sc/ric-plt-ric-dep), [ric-plt-appmgr](https://github.com/o-ran-sc/ric-plt-appmgr), [ric-plt-xapp-frame](https://github.com/o-ran-sc/ric-plt-xapp-frame) ([py](https://github.com/o-ran-sc/ric-plt-xapp-frame-py), [cpp](https://github.com/o-ran-sc/ric-plt-xapp-frame-cpp)). xApps: [hw-python](https://github.com/o-ran-sc/ric-app-hw-python), [ts](https://github.com/o-ran-sc/ric-app-ts), [kpimon-go](https://github.com/o-ran-sc/ric-app-kpimon-go), [ad](https://github.com/o-ran-sc/ric-app-ad), [qp](https://github.com/o-ran-sc/ric-app-qp).
- [srsRAN O-RAN SC RIC](https://github.com/srsran/oran-sc-ric) `[2025-10]` - Simplified O-RAN SC RIC deployment with improved usability and xApp examples, from the srsRAN team.
- [FlexRIC](https://gitlab.eurecom.fr/mosaic5g/flexric) `[2026-11]` - O-RAN Alliance compliant Near-RT RIC and E2 Agent with xApp SDK in C/C++ and Python. Sub-200µs latency. Part of MOSAIC5G/OAI. Hosted on **GitLab (Eurecom)**.
- [ProtO-RU](https://github.com/NUS-CIR/ProtO-RU) `[2026-11]` - Software implementation of an O-RAN split-7.2 compatible Radio Unit using SDRs. From NUS.
- [SORU](https://github.com/siderix/soru) `[2026-12]` - Open-source 5G O-RAN Split 7.2x Category A Radio Unit for AMD RFSoC boards (ZCU208, ZCU216, RFSoC 4x2), supporting runtime-configurable 20/40/100 MHz TDD carriers over 25 GbE Open Fronthaul with M-, UC-, and S-plane implementations.
- [xDevSM](https://github.com/wineslab/xDevSM) `[2026-11]` - Open-source framework for O-RAN E2 service models that simplifies xApp development for OSC Near-RT RIC. Supports KPM V3. From WiNES Lab / Northeastern University.
- [Colosseum Near-RT RIC](https://github.com/wineslab/colosseum-near-rt-ric) `[2025-12]` - Minimal O-RAN SC Near-RT RIC adapted for the Colosseum wireless network emulator. Supports concurrent multi-base-station and multi-xApp connections. From WiNES Lab.
- [xFAPI](https://github.com/coranlabs/xFAPI) `[2026-07]` - Facilitating interoperability in Open RAN via xFAPI interface. From CoRAN Labs.
- [O-RAN SC O-DU L2](https://github.com/o-ran-sc/o-du-l2) `[2026-10]` - O-RAN Software Community Distributed Unit Layer 2 implementation. Reference O-DU high with F1/E2 interfaces.
- [SCOPE](https://github.com/wineslab/colosseum-scope) `[2025-12]` - Open and Softwarized Prototyping Platform for NextG Systems on the Colosseum wireless network emulator. From WiNES Lab (ACM MobiSys).
- [ORANSlice](https://github.com/wineslab/ORANSlice) `[2025-12]` - Open-source 5G network slicing platform for O-RAN with xApp-based slice management. From WiNES Lab (ACM MobiCom'24).
- [dApp Framework](https://github.com/wineslab/dApp-framework) `[2026-07]` - Framework for distributed Apps (dApps) for O-RAN beyond the xApp/rApp model. From WiNES Lab.
- [dApp Library](https://github.com/wineslab/dApp-library) `[2026-12]` - Library counterpart to dApp-framework providing building blocks for writing dApps that run inside the O-RAN DU/CU. From WiNES Lab.
- [OSC RIC xApp Template](https://github.com/5GSEC/OSC-RIC-xApp-Template) `[2024-09]` - Python xApp development template for the O-RAN SC Near-RT RIC with SDL/RMR/E2 scaffolding. Useful starting point for new xApp authors.
- [OAI O1 Adapter](https://gitlab.eurecom.fr/oai/o1-adapter) `[2026-06]` - O-RAN O1/NETCONF adapter for OpenAirInterface gNB enabling integration with O-RAN SMOs. Hosted on **GitLab (Eurecom)**.
- [ai-ran-dgx-spark](https://github.com/rcbarke/ai-ran-dgx-spark) `[2025-12]` - Deployment automation for NVIDIA Aerial AI-RAN on the DGX Spark platform. Useful for getting Aerial running on GPU AI-RAN testbeds.
- [python-sample-app](https://github.com/ericsson-iap/python-sample-app) `[2026-09]` - Python Sample App for SMO Systems like Ericsson Intelligent Automation Platform. We aim to be ORAN aligned. Use this ...
- [AdapShare-An-RL-Based-Dynamic-Spectrum-Sharing-Solution-for-O-RAN](https://github.com/usnistgov/AdapShare-An-RL-Based-Dynamic-Spectrum-Sharing-Solution-for-O-RAN)
- [ns-o-ran-grafana](https://github.com/wineslab/ns-o-ran-grafana)
- [oran-ntn](https://github.com/Muhammaduazir69/oran-ntn) `[2026-12]` - ns-3 Space O-RAN module: E2 and A1 control loops for non-terrestrial networks with on-board, gateway and cloud RIC placements, xApps and RL hooks.
- [oran-sim-ce](https://github.com/Keysight/oran-sim-ce) `[2026-12]` - Cloud-edition O-RAN simulator for E2 and O1 network function interfaces. From Keysight.
- [FlexRIC-SQLite-database](https://github.com/rediramli/FlexRIC-SQLite-database) `[2025-10]` - Integration of FlexRIC with SQLite to record real-time E2 KPM metric indications for ML xApps.
- [BubbleRAN xApp SDK](https://github.com/bubbleran/xapp_sdk) `[2026-12]` - xApp SDK and samples for the BubbleRAN near-RT RIC.
- Additional o-ran-sc sub-projects: [o-du-phy](https://github.com/o-ran-sc/o-du-phy), [nonrtric](https://github.com/o-ran-sc/nonrtric), [it-dep](https://github.com/o-ran-sc/it-dep), [ric-app-hw-go](https://github.com/o-ran-sc/ric-app-hw-go), [aiml-fw-aimlfw-dep](https://github.com/o-ran-sc/aiml-fw-aimlfw-dep), [oam](https://github.com/o-ran-sc/oam), [ric-app-hw](https://github.com/o-ran-sc/ric-app-hw), [aiml-fw-awmf-tm](https://github.com/o-ran-sc/aiml-fw-awmf-tm), [nonrtric-plt-a1policymanagementservice](https://github.com/o-ran-sc/nonrtric-plt-a1policymanagementservice), [nonrtric-plt-rappmanager](https://github.com/o-ran-sc/nonrtric-plt-rappmanager), [nonrtric-plt-ranpm](https://github.com/o-ran-sc/nonrtric-plt-ranpm), [nonrtric-plt-sme](https://github.com/o-ran-sc/nonrtric-plt-sme), [smo-o2](https://github.com/o-ran-sc/smo-o2), [pti-o2](https://github.com/o-ran-sc/pti-o2), [ric-plt-nodeb-rnib](https://github.com/o-ran-sc/ric-plt-nodeb-rnib), [aiml-fw-awmf-modelmgmtservice](https://github.com/o-ran-sc/aiml-fw-awmf-modelmgmtservice), [sim-e2-interface-data](https://github.com/o-ran-sc/sim-e2-interface-data), [it-test](https://github.com/o-ran-sc/it-test)
- [5G-LENA O-RAN Interface (LORI)](https://gitlab.com/cttc-lena/lori) `[2026-12]` - ns-3 module from CTTC integrating the 5G-LENA NR simulator with an O-RAN Near-RT RIC over the E2 interface with KPM and RC service models. Hosted on **GitLab**.

### 5G

- ⚠️ [srsRAN_Project](https://github.com/srsran/srsRAN_Project) `[2026-06]` - A complete ORAN-native 5G RAN solution. _Archived Feb 2026; successor is [OCUDU](https://ocudu.org/), a Linux Foundation project for open-source AI-RAN._
- [OAI NR](https://gitlab.eurecom.fr/oai/openairinterface5g/wikis/5g-nr-development-and-releases) `[2026-12]` - 5GNR related branch of the OAI code. You can follow the [weekly updates](https://trello.com/c/XBVaaHIO/26-5g-nr) to stay up to date.
- [Duranta (OpenAirInterface5G)](https://github.com/duranta-project/openairinterface5g) `[2026-12]` - New home of the OpenAirInterface RAN + UE reference stack under LF Networking. The `openairinterface` GitHub org is now a read-only mirror pointing here.
- [UERANSIM](https://github.com/aligungr/UERANSIM) `[2026-12]` - UERANSIM is the state-of-the-art 5G UE and RAN (gNodeB) simulator. The project can be used for testing 5G Core Network and studying 5G System.
- ⚠️ [Software gNB for free5GC](https://github.com/Srajdax/gnb) `[2020-11]` - The gNB function was built on the model of the other free5GC CN functions using all the pattern and helper class defined by the free5GC team.
- [5G-tools.com](https://5g-tools.com/) - 5G-tools.com is devoted to modern standards of wireless communications, such as 5G, 4G, etc. Main mission of site to give engineers the useful software tools to create a wireless network
- [NR PRB Interference Visualizer](https://github.com/tsebai/nr-prb-interference-visualizer) `[2026-12]` - Browser-only, vendor-neutral TypeScript tool for turning CSV and XLSX NR PRB interference counters into heatmaps and per-PRB statistics. Supports wide and long formats, multiple cells, dynamic PRB ranges, and local exports.
- ⚠️ [corescope](https://github.com/srsran/corescope) `[2021-12]` - CoreScope combines gNodeB and UE components without any radio transmission.
- [my5G-RANTester](https://github.com/my5G/my5G-RANTester) `[2024-04]` - my5G-RANTester is a gNB/UE simulator for testing 3GPP standards and stressing a 5G core.
- [free5GRAN](https://github.com/IMTSDRLab/free5GRAN) `[2021-10]` - free5GRAN is an open-source 5G RAN stack. The current version includes a receiver which decodes MIB & SIB1 data. It also acts as a cell scanner. free5GRAN works in SA mode. From Telecom Paris 5G laboratory - Institut Polytechnique de Paris.
- [pfm](https://github.com/arv-sajeev/pfm) `[2021-11]` - Implemented a prototype of gNB-CU-UP a network element of 5G Radio Network. Using DPDK, a set of data-plane processing libraries and NIC drivers for high speed packet processing applications.
- [PacketRusher](https://github.com/HewlettPackard/PacketRusher) `[2026-10]` - High performance 5G UE/gNB Simulator and CP/UP load tester. PacketRusher is an open-source tool dedicated to the performance testing and automatic validation of 5G Core Networks using simulated UE (user equipment) and gNodeB (5G base station). From Valentin D'Emmanuele - France.
- [py3gpp](https://github.com/catkira/py3gpp) `[2026-07]` - A Python package for 5G-NR simulations.
- [Sama simulator](https://github.com/cfragoas/Sama_simulator) `[2025-10]` - Python-based simulator for 5G Radio Access Networks.
- [HandoverLab](https://github.com/mjs19971997/handoverlab) `[2026-12]` - Python system-level simulator for 5G/6G handover research (A3, CHO, DAPS, LTM, NTN) with a bridge to ns-3 / 5G-LENA.
- [SwapRAN](https://github.com/NUS-CIR/SwapRAN) `[2025-11]` - Artifact for the ACM MobiCom'25 paper "How to Update Your 5G vRAN". From NUS-CIR.
- [RFSwift](https://github.com/PentHertz/RF-Swift) `[2026-12]` -  powerful multi-platform RF toolbox that deploys specialized radio tools in seconds on Linux, Windows, and macOS. Provdes telecom_4G_5GNSA_* family of telecoms tools.
- [NVIDIA Aerial](https://github.com/NVIDIA/aerial-cuda-accelerated-ran) `[2026-12]` - SDK for building commercial-grade, AI-native, 3GPP and O-RAN compliant 5G/6G gNB software on NVIDIA GPU-accelerated platforms.
- [NVIDIA Aerial Framework](https://github.com/NVIDIA/aerial-framework) `[2025-12]` - Python toolchain for generating GPU-accelerated 5G/6G pipelines. MLIR-TensorRT compilation and real-time runtime. Companion to Aerial SDK.
- [alsoran](https://github.com/nplrkn/alsoran) `[2025-06]` - 5G gNodeB Centralized Unit (gNB-CU) written in Rust. From the author of qcore.
- [Iron5G](https://github.com/miolini/iron5g) `[2026-12]` - 5G NR UE, gNodeB and 5G core in `no_std` Rust (with `alloc`), for simulation and embedded targets.
- [gnbsim (SD-Core)](https://github.com/omec-project/gnbsim) `[2026-12]` - gNB and UE simulator for testing 5G core networks, from the SD-Core/OMEC project.
- [free-ran-ue](https://github.com/free-ran-ue/free-ran-ue) `[2026-12]` - Next-generation open-source 5G RAN/UE simulator for free5GC with web frontend, multi-UE and ULCL support. Written in Go.
- [NIST O-RAN Testbed Automation](https://github.com/usnistgov/O-RAN-Testbed-Automation) `[2026-12]` - Turn-key automation for deploying 5G O-RAN testbeds. Supports Open5GS, OAI, free5GC, srsRAN, multiple UPFs and xApps. From NIST.
- [ns-O-RAN-flexric](https://github.com/Orange-OpenSource/ns-O-RAN-flexric) `[2026-12]` - RAN simulator with E2 termination compliant with FlexRIC. Supports E2AP v1.01, KPM v3, RC v1.01. From Orange.
- [ns3-oran](https://github.com/usnistgov/ns3-oran) `[2026-12]` - ns-3 module for modeling O-RAN-like behavior with Near-RT RIC, E2 reporting, and ML model support. From NIST.
- [sim-ns3-o-ran-e2](https://github.com/o-ran-sc/sim-ns3-o-ran-e2) `[2026-10]` - ns-3 module with O-RAN-compliant E2 interface support. From O-RAN SC.
- [NextMN-UE-Lite](https://github.com/nextmn/UE-Lite) `[2026-12]` - Experimental 5G UE simulator from the NextMN project. Companion to [gNB-Lite](https://github.com/nextmn/gNB-Lite) and [CP-Lite](https://github.com/nextmn/CP-Lite).
- [Sionna Research Kit](https://github.com/NVlabs/sionna-rk) `[2026-12]` - GPU-accelerated research platform for AI-RAN from NVIDIA. Extends Sionna for AI-native radio access network research.
- [xDevSM xApps Examples](https://github.com/wineslab/xDevSM-xapps-examples) `[2026-11]` - Reference xApps built on the xDevSM framework for OSC Near-RT RIC. Companion to xDevSM. From WiNES Lab.
- [dApp-openairinterface5g](https://github.com/wineslab/dApp-openairinterface5g) `[2026-07]` - Custom OpenAirInterface 5G fork with the E3 Agent integrated for distributed Apps (dApps). From WiNES Lab.
- [srsRAN-docker (ONF)](https://github.com/opennetworkinglab/srsRAN-docker) `[2026-12]` - Docker build for srsRAN, packaged by Open Networking Foundation for Aether/SD-Core deployments.
- [o-du-phy-rel-f](https://github.com/NUS-CIR/o-du-phy-rel-f) `[2026-02]` - Mirror of O-DU PHY F-release with OAI patches, easing review of OAI changes to xRAN. From NUS-CIR.


- [srsGUI](https://github.com/srsran/srsGUI) `[2024-08]` - A graphics library for software radio.
- [BTS_Research](https://github.com/cn0xroot/BTS_Research) `[2025-05]` - 基于 SDR 开源方案& 商业授权方案 实现 2-5G 安全研究的一些资源整合.
- [srsRAN_4G_docs](https://github.com/srsran/srsRAN_4G_docs) `[2025-02]` - Documentation for srsRAN_4G from Software Radio Systems (SRS).
- [rt-mbms-modem](https://github.com/5G-MAG/rt-mbms-modem) `[2026-11]` - This repository holds an MBMS Modem, which main task is to convert a 5G BC input signal (received either as live I/Q raw data from the SDR or as prerecorded SDR sample file) to multicast IP packets on the output.
- [colosseum-scope-e2](https://github.com/wineslab/colosseum-scope-e2) `[2025-12]` - O-RAN E2 termination for SCOPE framework.
- [ran-tester-ue](https://github.com/oran-testing/ran-tester-ue) `[2026-11]` - Open source RAN UE centric security testing software.
- [srsRAN_Project_Low_Latency](https://github.com/aygong/srsRAN_Project_Low_Latency) `[2025-09]` - Code for the paper "Towards URLLC with Open-Source 5G Software".
- [o-ran-e2sim](https://github.com/wineslab/o-ran-e2sim) `[2026-10]` - O-RAN E2 termination simulator from WiNES Lab.
- [srsRAN_docs](https://github.com/srsran/srsRAN_docs) `[2023-08]` - Landing page for srsRAN Project and srsRAN 4G documentation.
- [OAI-colosseum-ric-integration](https://github.com/wineslab/OAI-colosseum-ric-integration) `[2023-03]` - OpenAirInterface integration with the Colosseum O-RAN testbed RIC. From WiNES Lab.
- [ns3-ntn-toolkit](https://github.com/Muhammaduazir69/ns3-ntn-toolkit) `[2026-12]` - End-to-end ns-3.43 simulator for 6G non-terrestrial networks. Five integrated modules: 3GPP Rel-17 TTE-aware Conditional Handover, O-RAN Near-RT + Space RIC with 13 xApps, sub-THz/THz physics (HITRAN, UM-MIMO, RIS, ISAC), ns3-ai fork with federated learning, NTN traffic — over SNS3, mmWave-NR, 3GPP TR 38.811. LEO/MEO/GEO.
- [srsRAN_Project_jbpf](https://github.com/xfoukas/srsRAN_Project_jbpf) `[2026-01]` - srsRAN Project fork with eBPF-based observability hooks (jbpf) for low-overhead RAN telemetry.
- [explora](https://github.com/wineslab/explora) `[2023-11]` - Code for the paper EXPLORA: AI/ML EXPLainability for the Open RAN Claudio Fiandrino, Leonardo Bonati, Salvatore d'Oro, Michele Polese, Tommaso Melodia, Joerg Widmer CoNEXT ’23, December 5–8, 2023, Paris, France DOI: 10.1145/3629141.
- [hybrid-gnss-5g-testbed](https://github.com/karim4353/hybrid-gnss-5g-testbed) `[2025-10]` - Starter testbed for hybrid GNSS–5G positioning in degraded environments (urban/indoor/tunnel). Python fallback (notebooks, simulator, algorithms, UI), optional MATLAB pseudocode, SDR integration guides, CI and example datasets. MIT.
- [xapp-oai](https://github.com/wineslab/xapp-oai) `[2025-05]` - xApp targeting OpenAirInterface 5G integration for the O-RAN Near-RT RIC. From WiNES Lab.
- ⚠️ [ue-nib-library](https://github.com/nokia/ue-nib-library) `[2021-07]` - A library that works together with Nokia’s UEEC xApp.
- [DRL-for-ORAN-Resource-Allocation](https://github.com/Rashadows/DRL-for-ORAN-Resource-Allocation) `[2026-02]` - Performance evaluation of several DRL algorithms in a discrete action-space for resource allocation in Open RAN.
- [OFDM_SDR_System](https://github.com/ctegdf/OFDM_SDR_System) `[2025-12]` - A Python implementation of an OFDM communication system from scratch. Visualize the physics of 5G/WiFi.
- [Q-RAN](https://github.com/coranlabs/Q-RAN) `[2025-10]` - Q-RAN: Quantum Secure O-RAN.
- ⚠️ [OAI-Slicing-Intel](https://github.com/wineslab/OAI-Slicing-Intel) `[2024-03]` - RAN Slicing Code Based on OpenAirInterface 5G.
- [srs-5g-dashboard](https://github.com/shariquetelco/srs-5g-dashboard) `[2026-01]` - Real-time monitoring dashboard for srsRAN 5G gNB - IABG mbH.
- [srsRAN](https://gitea.osmocom.org/fixeria/srsRAN) - Open source SDR 4G/5G software suite with extNAS/RRCTL support (forked from https://github.com/srsran/srsRAN). Hosted on **Osmocom Gitea**.
- [rt-mbs-examples](https://github.com/5G-MAG/rt-mbs-examples) `[2026-12]` - 5G-MAG reference tools and examples for 5G Multicast Broadcast Services (MBS).
- [5G-MAG Media Streaming & Broadcast](https://github.com/5G-MAG) `[2026-10]` - 5G-MAG Reference Tools for 5G Media Streaming and 5G Broadcast/MBMS: [5GMS Application Function](https://github.com/5G-MAG/rt-5gms-application-function) `[2026-06]`, [5GMS Application Server](https://github.com/5G-MAG/rt-5gms-application-server) `[2026-02]`, [libflute (FLUTE)](https://github.com/5G-MAG/rt-libflute) `[2026-04]`, [MBMS transmitter](https://github.com/5G-MAG/rt-mbms-tx) `[2025-10]`, [MBMS middleware](https://github.com/5G-MAG/rt-mbms-mw) `[2025-10]`.
- [NR-Scope](https://github.com/PrincetonUniversity/NR-Scope) `[2026-09]` - 5G Standalone cellular network telemetry tool for network measurement. From Princeton.
- [DECT-NR-Plus-SDR](https://github.com/maximpenner/DECT-NR-Plus-SDR) `[2026-02]` - Software-defined radio implementation of DECT NR+ (ETSI TS 103 636, IMT-2020). Companion [link-level simulation](https://github.com/maximpenner/DECT-NR-Plus-Link-Level-Simulation). See also [DECT-NR--Open-Stack](https://github.com/Opener-Initiative/DECT-NR--Open-Stack) and [dect_open_stack_ms](https://github.com/Opener-Initiative/dect_open_stack_ms) from the Opener Initiative.
- [DECT NR+ on a Zynq-7020 SDR](https://github.com/HenVanGogh/DECT-NR--Open-Stack) `[2026-12]` - DECT NR+ base station and client on a low-cost Zynq-7020 + AD9363 board, interoperable with Nordic nRF9151 modems. FPGA timing and receive chain on top of DECT-NR-Plus-SDR. [Write-up](https://t4as.org/me/projects/dect-nr-plus-sdr/).
- [Thor](https://github.com/NUS-CIR/Thor) `[2026-10]` - Per-UE baseband routing in vRAN (ACM MobiCom 2026 artifact).
- [opener](https://github.com/Opener-Initiative/opener) `[2026-12]` - Open reference implementation of the DECT-2020 NR (DECT NR+) protocol stack.
- [dect-nr-samples](https://github.com/lauri-piikivi/dect-nr-samples) `[2026-04]` - DECT NR+ (DECT-2020) sniffer application for Nordic nRF91 devices.
- [alfie_firmware](https://github.com/evanstoddard/alfie_firmware) `[2026-03]` - SMS over DECT NR+ for licence-free mesh messaging.
- [hophop](https://github.com/ariel-os/hophop) `[2026-12]` - DECT-2020 NR+ experiments in Rust, from the Ariel OS project.
- [DECT-NR-Wireshark-dissector](https://github.com/Aalto5G/DECT-NR-Wireshark-dissector) `[2026-05]` - Wireshark dissector for DECT NR+ MAC packets, from Aalto University.
- [Simu5G](https://github.com/Unipisa/Simu5G) `[2026-12]` - 5G NR and LTE/LTE-A user-plane simulation model for OMNeT++ and INET. From the University of Pisa.
- [WiLabV2Xsim](https://github.com/V2Xgithub/WiLabV2Xsim) `[2026-12]` - System-level simulator of V2X networks: IEEE 802.11p and 5G NR sidelink Mode 2.
- [5G-NR-Active-Sensing](https://github.com/MajidKhodakarami/5G-NR-Active-Sensing1) `[2026-12]` - 5G NR gNodeB-based integrated sensing and communication (ISAC) prototype using OpenAirInterface and USRP B210 in band n78, from SnT / University of Luxembourg.
### 4G

- [OAI eNB/ gNB](https://gitlab.eurecom.fr/oai/openairinterface5g/wikis/home) `[2026-12]` - Open Air Interface RAN 4G eNB / 5G NR gNB to use on SDR-based radios.
- [srsLTE](https://github.com/srsran/srsRAN_4G) `[2026-12]` - srsLTE eNB 4G to use on SDR-based radios.
- ⚠️ [LTE-ciphercheck](https://github.com/mrlnc/LTE-ciphercheck) `[2022-09]` - srsLTE derivative to check for cipher configuration of an LTE network - test across the 256 possibilities using an SDR radio.
- ⚠️ [OpenLTE](https://sourceforge.net/projects/openlte/) - OpenLTE is an open source implementation of the 3GPP LTE specifications from Ben Wojtowicz. GNU Radio applications for LTE downlink/uplink with RTL-SDR, HackRF, USRP. Hosted on **SourceForge**. _Last updated 2021._
- ⚠️ [Cisco 4G nFAPI](https://github.com/cisco/open-nFAPI) `[2018-08]` - Open-nFAPI is implementation of the Small Cell Forum's network functional API or nFAPI for short. nFAPI defines a network protocol that is used to connect a Physical Network Function (PNF) running LTE Layer 1 to a Virtual Network Function (VNF) running LTE layer 2 and above.
- [eNB s1 emulator](https://github.com/fasferraz/eNB) `[2026-01]` - This is an eNB emulator application done in python3 to interact with MME (S1AP) and SGW (S1-U). This application can be used to perform and simulate several EMM and ESM procedures, including user plane traffic. This application was tested with real MMEs (lab environment).
- [radisys_lte_enb_for_qualcomm_fsm9955](https://github.com/laf0rge/radisys_lte_enb_for_qualcomm_fsm9955) `[2021-06]` - Radisys Open Source code for a LTE eNB on Qualcomm FSM9955
- [ChipCell](https://github.com/whstudio123/ChipCell) `[2026-12]` - LTE base station on a single ESP32-S31: it authenticates a test SIM and serves a web page to a phone. For shielded labs only.

### 3G

- [OpenUMTS](https://github.com/RangeNetworks/OpenBTS-UMTS) `[2024-07]` - 3G NodeB
- [openbts-UMTS](https://github.com/PentHertz/OpenBTS-UMTS) `[2026-07]` - updated dependency and code to run OpenBTS-UMTS in 2023. Docker image available [here](https://hub.docker.com/r/penthertz/openbts-umts)
- [OsmoHNodeB](https://osmocom.org/projects/osmo-hnodeb) - Open Source implementation of the upper layers (RANAP/RUA/HNBAP/GTP/RTP) of a hNodeB.  Not usable standalone, requires lower-layer (RRC/RLC/MAC/PHY).
- [1xBTS](https://github.com/chrismoos/1xbts) `[2026-12]` - Experimental CDMA2000 1x and EV-DO network in Rust: BTS, BSC, HRPD AN, MSC, HLR, SMSC, packet data and SDR radio backends.

### 2G

- ⚠️ [OpenBTS](http://openbts.org) - 2G BTS with SDR-based radios. _Project discontinued; consider OsmoBTS for 2G needs._ See also [PentHertz/OpenBTS](https://github.com/PentHertz/OpenBTS) `[2026-10]` updated fork for Ubuntu 22/24 with latest UHD drivers.
- [YateBTS](https://wiki.yatebts.com/index.php/Main_Page) - 2G BTS with SDR-based radios.
- [OsmoTRX](https://osmocom.org/projects/osmotrx) - fork of OpenBTS tranceiver to use on SDR-based radios.
- [OsmoBTS](https://osmocom.org/projects/osmobts) - Open Source GSM BTS (Base Transceiver Station) with A-bis/IP interface.
- [OsmoPCU](https://osmocom.org/projects/osmopcu/wiki/OsmoPCU) - Open source GPRS PCU (Packet Control Unit) with Gb/IP interface. Supports OsmoBTS as well as Ericsson RBS2000/RBS6000.
- [OsmoBSC](https://osmocom.org/projects/osmobsc/wiki) - Open Source BSC (Base Station Controller) with Abis/E1 and Abis/IP support. Works with OsmoBTS, nanoBTS and various Nokia, Ericsson and Siemens BTS models.
- [osmo-trx](https://gitea.osmocom.org/cellular-infrastructure/osmo-trx) - Osmocom GSM/GPRS/EGPRS transceiver, originally forked from OpenBTS transceiver. For building SDR based GSM BTS with osmo-bts-trx. Hosted on **Osmocom Gitea**.
- [osmoweb](https://github.com/wavelet-lab/osmoweb) `[2026-07]` - TypeScript library that brings Osmocom's mobile communication stacks to the web browser.
- [osmo-trx-pluto-fw](https://github.com/Manawyrm/osmo-trx-pluto-fw) `[2026-06]` - Modified PlutoSDR firmware that runs osmo-trx on the Pluto itself.
- Additional cellular-infrastructure sub-projects: [meta-telephony](https://gitea.osmocom.org/cellular-infrastructure/meta-telephony), [libasn1c](https://gitea.osmocom.org/cellular-infrastructure/libasn1c), [mncc-python](https://gitea.osmocom.org/cellular-infrastructure/mncc-python), [training-materials](https://gitea.osmocom.org/cellular-infrastructure/training-materials), [asn1_docextract](https://gitea.osmocom.org/cellular-infrastructure/asn1_docextract)
- Additional osmocom sub-projects: [3grr](https://gitea.osmocom.org/osmocom/3grr), [docker-playground](https://gitea.osmocom.org/osmocom/docker-playground), [libosmo-sigtran](https://gitea.osmocom.org/osmocom/libosmo-sigtran), [libosmocore](https://gitea.osmocom.org/osmocom/libosmocore), [pyhss](https://gitea.osmocom.org/osmocom/pyhss), +1 more
- [136-bts](https://github.com/chrismoos/136-bts) `[2026-12]` - IS-136 (D-AMPS TDMA) cellular base station.

### TETRA, DMR, P25 & Paging

- [TetraEar](https://github.com/syrex1013/TetraEar) `[2026-02]` - TETRA decoder for RTL-SDR with voice decoding, encryption support, and real-time spectrum analyzer.
- [op25-radio-stream](https://github.com/MostlyBuilds/op25-radio-stream) `[2026-05]` - OP25-based P25 radio decoder for RTL-SDR that runs in Docker and streams audio as an always-on RTSP/HLS feed through MediaMTX.
- [osmo-tetra](https://gitea.osmocom.org/tetra/osmo-tetra) - TETRA PHY/MAC layer implementation in C/Python. Supports receiving and decoding TETRA signals with SDR hardware (USRP, HackRF). Hosted on **Osmocom Gitea**.


- [Pocket25](https://github.com/SarahRoseLives/Pocket25) `[2026-12]` - Pocket25 - The Mobile P25 Radio Decoder.
- [dsd-neo](https://github.com/arancormonk/dsd-neo) `[2026-12]` - A modern, modular, and performance enhanced C/C++ decoder for digital voice. DMR, P25, NXDN, YSF, and more.
- [NyxScope](https://github.com/ICBizLabs/NyxScope) `[2026-10]` - Multi-protocol SDR receiver for Windows bundling open-source decoders (P25 Phase 1+2, DMR, NXDN and more) behind one UI.
- [Mobile-Trunked-Radio-Decoder](https://github.com/chrismuntean/Mobile-Trunked-Radio-Decoder) `[2026-03]` - Hardware stuff for mobile P25 phase 1 & 2 trunked radio decoder.
- [rtl_p25](https://github.com/rhodey/rtl_p25) `[2025-07]` - Command-line P25 decoder with liquid-dsp.
- [OpenScanner](https://github.com/briannippert/OpenScanner) `[2026-12]` - RTL-SDR web interface with P25 decoding.
- [OpenWebRX-Tetra-Plugin](https://github.com/mbbrzoza/OpenWebRX-Tetra-Plugin) `[2026-12]` - TETRA decoder module for OpenWebRX+ enabling reception and decoding of TETRA (Terrestrial Trunked Radio) digital radio signals in a web browser.
- [TetraDMO-Receiver](https://github.com/ctn008/TetraDMO-Receiver) `[2025-08]` - Fork from tetra-kit decoder to include option to decode DMO tetra signal from file.
- [florianpose/tetra-location-display](https://gitlab.com/florianpose/tetra-location-display) `[2026-02]` - PyQt5 Application for displaying vehicle positions received via Tetra PEI. Hosted on **GitLab**.
- [osmo-tetra-bb](https://gitea.osmocom.org/tetra/osmo-tetra-bb) - Custom DMO firmware for Motorola MTH300/Dolphin d700 TETRA handsets. Hosted on **Osmocom Gitea**.
- [trunk-recorder](https://github.com/TrunkRecorder/trunk-recorder) `[2026-12]` - Records calls from trunked radio systems (P25 & SmartNet) using SDR.
- [MMDVM_HS](https://github.com/juribeparada/MMDVM_HS) `[2026-12]` - MMDVM hotspot firmware for ZUMspot/MMDVM_HS boards (DMR, D-Star, etc.).
- [tetra-bluestation](https://github.com/MidnightBlueLabs/tetra-bluestation) `[2026-12]` - Implementation of large parts of the TETRA stack, from the TETRA:BURST team.
- [sdrpp-tetra-demodulator](https://github.com/cropinghigh/sdrpp-tetra-demodulator) `[2026-06]` - TETRA demodulator plugin for SDR++.
- [tetra-rtlsdr](https://github.com/alphafox02/tetra-rtlsdr) `[2026-02]` - RTL-SDR front-end for TETRA/telive, replacing GnuRadio with a single command.
- [flowstation](https://github.com/razvanzeces/flowstation) `[2026-07]` - TETRA base station in software, runs on Raspberry Pi.
- [turbine](https://github.com/norasector/turbine) `[2026-02]` - SDR software for capturing trunked radio systems.
- [GopherTrunk](https://github.com/MattCheramie/GopherTrunk) `[2026-12]` - Pure-Go, cross-platform RTL-SDR trunked-radio scanner and audio toolkit.
- [node-dmr-lib](https://github.com/rick51231/node-dmr-lib) `[2026-01]` - Motorola MotoTRBO DMR protocol research library.
- [p25-survey](https://github.com/blantonl/p25-survey) `[2026-11]` - Scan a frequency range for P25 control channels and log system metadata.
- [op25 (boatbod)](https://github.com/boatbod/op25) `[2026-12]` - Actively-maintained fork of Osmocom OP25; the canonical P25 (phase 1 & 2) decoder for SDR.
- ⚠️ [~~OpenDMR~~](https://github.com/MW0MWZ/OpenDMR) `[2025-12]` - Open-source DMR AMBE codec for encoding/decoding DMR voice to/from PCM.
- [xombe](https://github.com/x0rro/xombe) `[2026-11]` - C99 AMBE 2400 and AMBE+2 codec library for D-STAR and DMR: decoders, encoder, transcoders and FEC. Pico 2 firmware: [xombe-stick](https://github.com/x0rro/xombe-stick).
- [tr-stack](https://github.com/trunk-reporter/tr-stack) `[2026-09]` - Full P25 transcription stack: trunk-recorder + tr-engine + tr-dashboard integrated.
- [blip25-vocoder](https://github.com/OpenBLIP25/blip25-vocoder) `[2026-12]` - P25 voice codec in Rust: full-rate (Phase 1) and half-rate (Phase 2) encode/decode and wire formats. Note: the IMBE/AMBE algorithms are patent-encumbered; see the repo's PATENT_NOTICE.
- [LakeShark](https://github.com/SAMS0N1TE/LakeShark) `[2026-12]` - Handheld ESP32-P4 SDR scanner: P25, ADS-B, NBFM and POCSAG over RTL-SDR, with a custom LVGL LCD shell.
- [UniPager](https://github.com/rwth-afu/UniPager) `[2026-04]` - Universal POCSAG transmitter controller written in Rust.
- [DAPNETGateway](https://github.com/g4klx/DAPNETGateway) `[2026-12]` - Gateway to the DAPNET POCSAG amateur paging network.
- [mmng-ui](https://github.com/lingfish/mmng-ui) `[2026-09]` - Textual TUI for multimon-ng: decode POCSAG and FLEX pager messages from SDR in the terminal.
- [flipper-pager](https://github.com/xMasterX/flipper-pager) `[2026-03]` - Flipper Zero POCSAG pager receiver plugin.
- [SdrSharpPocsagPlugin](https://github.com/Dustify/SdrSharpPocsagPlugin) `[2026-06]` - POCSAG decoder plugin for SDR#.
- [pocsagRX](https://github.com/ErikDorstel/pocsagRX) `[2026-08]` - SX1278 and ESP32 based POCSAG receiver.
- [openpager](https://github.com/ktauchathuranga/openpager) `[2026-02]` - Arduino library for a POCSAG pager transceiver.
- [libbch_pocsag](https://github.com/philpem/libbch_pocsag) `[2026-05]` - BCH(31,21) plus parity error-correction library for POCSAG encoding and decoding.
- [PocketPager](https://github.com/SarahRoseLives/PocketPager) `[2026-06]` - Flutter Android pager decoder using an RTL-SDR over USB OTG and multimon-ng (POCSAG/FLEX).
- [PokeSAG](https://github.com/JoppyFurr/PokeSAG) `[2026-05]` - Web interface for viewing SDR-captured POCSAG pages.
- [PagerMonitor](https://github.com/Dj3ky/PagerMonitor) `[2026-11]` - Real-time POCSAG and FLEX pager monitoring from RF to the browser.
- [pocsag-golang](https://github.com/sqpp/pocsag-golang) `[2026-07]` - POCSAG paging protocol encoder and decoder library in Go.
- [pocsag-decode](https://github.com/gpx0214/pocsag-decode) `[2025-10]` - POCSAG 1200 bps audio decoder with 2-bit error correction for SDR audio captures.
- [meshtastic2pocsag](https://github.com/xMasterX/meshtastic2pocsag) `[2025-11]` - Python bridge forwarding Meshtastic LoRa messages to rpitx for POCSAG pager broadcast.
- [VHF-UHF-DMR-SDR-Monitoring-Station](https://github.com/sankarlmao/VHF-UHF-DMR-SDR-Monitoring-Station) `[2025-10]` - SDR monitoring station for scanning and decoding VHF/UHF DMR digital mobile radio channels.
- [dmrtc](https://codeberg.org/qradiolink/dmrtc) - DMR Tier III trunked radio controller for MMDVM repeaters. Hosted on **Codeberg**.
- [MMDVM-Multi](https://codeberg.org/qradiolink/MMDVM-Multi) - Multi-channel MMDVM modem for LimeSDR, PlutoSDR and SXceiver. Tracks upstream G4KLX code. Hosted on **Codeberg**.
- [telive](https://github.com/sq5bpf/telive) `[2026-01]` - TETRA live monitor: decodes and displays TETRA traffic from an SDR with osmo-tetra. Experimental successor: [telive-2](https://github.com/sq5bpf/telive-2). Codec helper: [install-tetra-codec](https://github.com/sq5bpf/install-tetra-codec).
- [osmo-tetra-sq5bpf-2](https://github.com/su4am/osmo-tetra-sq5bpf-2) `[2026-12]` - Fork of osmo-tetra-sq5bpf with TEA1 cipher research support (CVE-2022-24402) and telive-2 integration.
- [sdrpp-tetra-schwartz](https://github.com/UnImAtrIXzEr0/sdrpp-tetra-schwartz) `[2026-12]` - TETRA receiver and measurement plugin for SDR++ and SDR++Brown, for amateur radio use.
- [TETRA_etee](https://github.com/MidnightBlueLabs/TETRA_etee) `[2025-08]` - Previously secret TETRA end-to-end encryption primitives and protocols, published by Midnight Blue. Docs: [tetra-bluestation-docs](https://github.com/MidnightBlueLabs/tetra-bluestation-docs).
- [tetra-codec](https://github.com/outerplane/tetra-codec) `[2025-12]` - TETRA speech codec (ACELP) implementation.
- [tetra-pei](https://github.com/ftl/tetra-pei) `[2026-12]` - Go library to control a TETRA radio terminal through its Peripheral Equipment Interface (PEI). CLI: [tetra-cli](https://github.com/ftl/tetra-cli).
- [PDW](https://github.com/Discriminator/PDW) `[2026-04]` - PDW paging decoder for POCSAG, FLEX, ACARS and more (Windows).
- [qdmr](https://github.com/hmatuschek/qdmr) `[2026-09]` - GUI application and CLI for configuring and programming DMR radios (Radioddity, Anytone, OpenGD77, TyT) on Linux and macOS.
- [DMRGateway](https://github.com/g4klx/DMRGateway) `[2026-12]` - Multi-network DMR gateway for the MMDVM, by G4KLX.
- [DMRHub](https://github.com/USA-RedDragon/DMRHub) `[2026-12]` - DMR network server with web frontend, authentication, private and group calls, and a parrot. Go.
- [HBlink4](https://github.com/n0mjs710/HBlink4) `[2026-12]` - Next-generation MMDVM/DMR HomeBrew protocol server from N0MJS.
- [sdrtrunk](https://github.com/DSheirer/sdrtrunk) `[2026-12]` - Cross-platform Java application to decode, monitor, record and stream trunked radio protocols (P25, DMR, NXDN, LTR, MPT-1327) with SDR.
- [XeraX SDR](https://github.com/ElXavi07/XeraX-SDR) `[2026-09]` - Android SDR receiver and scanner with DMR, NXDN and P25 voice decoding.
- [proxdmr](https://github.com/owlze/proxdmr) `[2026-12]` - Client-server DMR terminal for amateur radio networks: BrandMeister, TGIF, FreeDMR, DMR+ and XLX.
- [OpenITC](https://github.com/SarahRoseLives/OpenITC) `[2026-10]` - RTL-SDR receiver and decoder for the 220 MHz ITC Positive Train Control radio system.
- [MMDVM](https://github.com/g4klx/MMDVM) `[2026-12]` - Firmware of the Multi-Mode Digital Voice Modem (D-Star, DMR, YSF, P25, NXDN, POCSAG). Gateways: [P25Clients](https://github.com/g4klx/P25Clients), [NXDNClients](https://github.com/g4klx/NXDNClients).
- [dvmhost](https://github.com/DVMProject/dvmhost) `[2026-12]` - MMDVM-based Digital Voice Modem host software for DMR, P25 and NXDN, with trunking and network FNE support.
- [brew-server](https://github.com/ysamouhos/brew-server) `[2026-12]` - Experimental Brew core in Rust that links two or more tetra-bluestation or Flowstation TETRA base stations.
- [OpenPOCSAG](https://github.com/SarahRoseLives/OpenPOCSAG) `[2026-07]` - HackRF POCSAG pager transmitter with APRS and DAPNET support.
- [ESPager](https://github.com/exploitagency/ESPager) `[2026-10]` - ESP32-C3 replacement for the radio module of a Motorola Advisor pager. It bit-bangs GSC or POCSAG pages to the decoder.
- [MMDVM-Host](https://github.com/g4klx/MMDVM-Host) `[2026-12]` - Host program for the MMDVM modem. Runs D-Star, DMR, YSF, P25, NXDN, POCSAG and FM repeaters and hotspots.
- [OpenRTX](https://github.com/OpenRTX/OpenRTX) `[2026-12]` - Open-source firmware for handheld radios such as the TYT MD-380 and MD-UV380, with FM and M17 digital voice.
- [mbelib-neo](https://github.com/arancormonk/mbelib-neo) `[2026-12]` - IMBE, AMBE and AMBE+2 vocoder library with TETRA ACELP decoding, for P25, DMR, NXDN, D-STAR, YSF and TETRA.
- [DVReflectors](https://github.com/nostar/DVReflectors) `[2026-03]` - NXDN, P25 and YSF reflector software.
- [tetra-mess](https://github.com/ftl/tetra-mess) `[2026-12]` - Measures signal strength and quality of TETRA networks.
- [DMRtastic](https://github.com/ndoo/DMRtastic) `[2026-10]` - Open-source Zephyr firmware for the TYT MD-UV390 PLUS DMR radio.
- [RadioFoundry](https://github.com/RadioFoundry/RadioFoundry) `[2026-12]` - MIT firmware for DMR radios with one codebase for many models: Tier II DMR, FM, dual watch, text and location. Gateway: [RadioFoundryGateway](https://github.com/RadioFoundry/RadioFoundryGateway).
- [OpenMCX](https://github.com/openMCX/openmcx-server) `[2026-12]` - 3GPP Release 19 mission-critical services (MCPTT, MCData, MCVideo) for IP networks, the LTE/5G successor to TETRA. Client: [openmcx-client](https://github.com/openMCX/openmcx-client).
- [Open25-DM32](https://github.com/tylerwatt12/Open25-DM32) `[2026-11]` - Open firmware research for P25 Phase 1 voice on the Baofeng DM-32UV.
- [Open25-DM32 multimode](https://github.com/donttellmeimcute/DM32-nxdn-p25) `[2026-12]` - Multimode firmware (FM, DMR, P25, NXDN, YSF) for the Baofeng DM-32UV, based on Open25. Web codeplug editor and flasher: [dm32-web-cps-flasher](https://github.com/donttellmeimcute/dm32-web-cps-flasher).
- [open25-fne](https://github.com/tylerwatt12/open25-fne) `[2026-11]` - P25 Phase 1 fixed network equipment (FNE) infrastructure from the Open25 project.
- [DeADP](https://github.com/SarahRoseLives/DeADP) `[2026-11]` - C++ decoder for known-key Motorola ADP (P25 ALGID 0xAA) voice recordings to PCM.
- [TrboTAK](https://github.com/Cloud-RF/Trbotak-plugin) `[2026-10]` - ATAK plugin that polls Motorola DMR radios for GPS positions over LRRP and shows them as TAK units.
- [DecLAB](https://github.com/CasualArclamp/DecLAB) `[2026-12]` - SDR receiver in Rust for DMR, NXDN, P25, TETRA, pagers, DAB+ and DVB-T/T2. RTL-SDR, Airspy, HackRF.
- [TrunkDeck](https://github.com/rcummings14/TrunkDeck) `[2026-12]` - P25 trunked radio scanner for Windows and Linux. Decodes, records and streams to Broadcastify, OpenMHz and Rdio Scanner.
- [P32Firmware](https://github.com/SarahRoseLives/P32) `[2026-11]` - MIT-licensed experimental firmware for the Baofeng DM-32UV handheld: P25 Phase 1 conventional and trunked voice and control-channel monitoring.
- [deltamm firmware](https://github.com/deltamm-org/firmware) `[2026-12]` - Open firmware for DMR and FM handheld radios, written from scratch in C++20.
- [SiteSim](https://github.com/SarahRoseLives/SiteSim) `[2026-11]` - P25 Phase 1 site simulator: transmits the downlink control channel and receives the uplink ISP path, to test subscriber radios against a small site model.
- [RadioWorks](https://github.com/w2wfp/radioworks) `[2026-12]` - Open firmware for the Baofeng DM-32UV with DMR, P25, NXDN and FM, plus its own programming software. Related: [DM32-M6OER](https://github.com/vipersq/DM32-M6OER) (DM-32UV firmware with C4FM and an ATAK radio modem).
- [AT-D878-Open-Firmware](https://github.com/fatihatci42/AT-D878-Open-Firmware) `[2026-12]` - Modular open firmware, desktop CPS and flasher for AnyTone AT-D878 DMR radios, with an ARM Cortex-M4 emulator.
- [SimpleScanner](https://github.com/kingsqueak/SimpleScanner) `[2026-12]` - Communications scanner for SDRplay receivers: AM, FM, P25, DMR, NXDN, D-STAR and System Fusion, with RadioReference import.
- [mbevocoder](https://github.com/srcejon/mbevocoder) `[2026-11]` - AMBE, AMBE+2 and IMBE vocoder library with decoders, encoders and a transcoder for D-STAR, DMR, P25, NXDN and YSF.
- [PagerView](https://github.com/YYC-CDN/PagerView) `[2026-12]` - FLEX and POCSAG pager decoder for Windows with direct RTL-SDR support and PDW-style message filtering.
- [RadioFoundry CPS](https://github.com/insideTheFlux/radiofoundry-cps) `[2026-12]` - Native Rust codeplug editor (Windows, Linux, macOS) for RadioFoundry radios (DM-32UV first), editing FM, DMR Tier II/III, P25, NXDN and APRS channels.
- [QRadioLink](https://codeberg.org/qradiolink/qradiolink) - GNU Radio-based Linux SDR transceiver and radio-over-IP application supporting ADALM-Pluto, LimeSDR, USRP, BladeRF and RTL-SDR. Hosted on **Codeberg**.
- [OpenD74](https://github.com/cspencer49519/OpenD74) `[2026-12]` - Firmware modifications that add DMR, YSF, NXDN, M17 and POCSAG to the Kenwood TH-D74. Companion: [ReflectorLink](https://github.com/cspencer49519/ReflectorLink) (macOS MMDVM host for the TH-D74/D75).
- [Open705](https://github.com/va3bpf/Open705) `[2026-12]` - Open-source firmware for the Icom IC-705 that adds D-STAR, DMR, YSF, P25, NXDN and M17. Runs from the SD card and keeps the stock firmware.

### Analog / 1G

- [osmocom-analog](https://gitea.osmocom.org/cellular-infrastructure/osmocom-analog) - Analog cellular network implementations: A-Netz, B-Netz, C-Netz, NMT, AMPS, TACS, and more. Hosted on **Osmocom Gitea**.
- [osmocom-analog-libraries](https://gitea.osmocom.org/cellular-infrastructure/osmocom-analog-libraries) - Various libraries developed in the context of osmocom-analog; mostly related to SDR and analog modulation/DSP/DTMF/telephony, audio processing etc. Hosted on **Osmocom Gitea**.

### PHY

See also: [SDR on ESP32](#sdr-on-esp32), [AI for Physical Layer & RF](#ai-for-physical-layer--rf).

- [osmo-adsb-gen](https://gitea.osmocom.org/sdr/osmo-adsb-gen) - Osmcoom ADS-B test signal generator. Hosted on **Osmocom Gitea**.
- [libosmo-dsp](https://gitea.osmocom.org/sdr/libosmo-dsp) - A library with SDR DSP primitives. Hosted on **Osmocom Gitea**.
- [sdrangelove](https://gitea.osmocom.org/sdr/sdrangelove) - SDR GUI supporting various input hardware. Hosted on **Osmocom Gitea**.
- [libmirisdr](https://gitea.osmocom.org/sdr/libmirisdr) - Software for the Mirics MSi2500 + MSi001 SDR platform. Hosted on **Osmocom Gitea**.
- [gr-osmoSDR](https://osmocom.org/projects/gr-osmosdr) - Unified gnuradio input/output block for a variety of SDR devices, including FUNcube Dongle, OsmoSDR, RTL-SDR, MSi2500, SDRplay, SDR-IQ, AirSpy, rad10, HackRF, bladeRF, USSRP/UHD, UMtrx, RedPitaya, FreeSRP.
- [gr-gsm](https://github.com/ptrkrysik/gr-gsm) `[2026-11]` - GNU Radio blocks and tools for receiving GSM transmissions.
- [USRP B210](https://www.ettus.com/all-products/UB210-KIT/) - SDR Radio kit compatible with most of the SDR-based software modem implementations.
- [LimeSDR](https://limemicro.com/products/boards/limesdr/) - Affordable full-duplex SDR board, popular for srsRAN and OAI experimentation.
- [BladeRF](https://www.nuand.com/) - USB 3.0 SDR platform compatible with open source cellular stacks.
- [libresdr-fw-timestamps](https://github.com/pumatrax/libresdr-fw-timestamps) `[2025-11]` - LibreSDR firmware builds with timestamp support, enabling LTE/srsRAN use on this low-cost PlutoSDR derivative.
- [Kalibrate](https://github.com/steve-m/kalibrate-rtl) `[2023-08]` - Kalibrate, or kal, can scan for GSM base stations in a given frequency band and can use those GSM base stations to calculate the local oscillator frequency offset.
- [rtl-sdr](https://github.com/osmocom/rtl-sdr) `[2026-08]` - Library for turning a RTL2832-based DVB dongle into a Software Defined Receiver. Foundational for low-cost SDR-based cellular signal reception.
- ⚠️ [open5G_phy](https://github.com/catkira/open5G_phy) `[2025-04]` - A resource-efficient, customizable, synthesizable 5G NR lower PHY written in Verilog for FPGA targets.
- [neural_rx](https://github.com/NVlabs/neural_rx) `[2026-11]` - Real-time inference of 5G NR multi-user MIMO neural receivers from NVIDIA Research.
- [SoftNB](https://github.com/beginnerzjz/SoftNB) `[2025-09]` - SDR-based NB-IoT PHY signal processing.
- [zynq_timestamping](https://github.com/srsran/zynq_timestamping) `[2023-01]` - Open source Zynq FPGA timestamping for precise SDR timing in 5G RAN deployments. From SRS.
- [CyberEther](https://github.com/PentHertz/CyberEther) `[2026-03]` - High-performance GPU-accelerated signal processing and visualization framework. Runs anywhere. From PentHertz.
- [osmo-fl2k](https://gitea.osmocom.org/sdr/osmo-fl2k) - Turns USB 3.0 VGA adapters (FL2000-based) into low-cost SDR transmitters. Hosted on **Osmocom Gitea**.
- [gr-fosphor](https://gitea.osmocom.org/sdr/gr-fosphor) - GNU Radio spectrum visualization block with GPU-accelerated real-time waterfall display. Hosted on **Osmocom Gitea**.
- [GeoLibCov](https://github.com/Orange-OpenSource/GeoLibCov) `[2026-02]` - Geographic library for cell coverage modelling and topography generation. From Orange.
- [DragonOS](https://sourceforge.net/projects/dragonos-focal/) - Debian/Ubuntu-based Linux distro with 30+ pre-installed SDR tools (GNU Radio, gr-gsm, GQRX, etc.) for RF analysis, spectrum monitoring and telecom security. Hosted on **SourceForge**.
- [Gqrx SDR](https://www.gqrx.dk/) - Open source SDR receiver powered by GNU Radio, supporting RTL-SDR, HackRF, LimeSDR, USRP and more. [SourceForge](https://sourceforge.net/projects/gqrx/).
- [ML5G-PS-005](https://github.com/usnistgov/ML5G-PS-005) `[2023-05]` - Digital-twin-enabled 6G: Depth Map Estimation in mmWave systems
- [gr-soapy](https://gitlab.com/librespacefoundation/gr-soapy) `[2025-07]` - A GNURadio wrapper for the SoapySDR library Hosted on **GitLab**.
- [aml-jens](https://github.com/telekom/aml-jens) `[2025-10]` - JENS - a tool to simulate L4S marking of a Baseband Unit
- ⚠️ [gr-msod-sensor](https://github.com/usnistgov/gr-msod-sensor) `[2017-04]` - Gnuradio based Sensor for RF measurements that works with the Measured Spectrum Occupancy Database
- [sigint](https://github.com/petermartis/sigint) `[2026-03]` - Autonomous radio scanner & decoder for Raspberry Pi with RTL-SDR. Supports TETRA, DMR, P25, NXDN, dPMR, FM, AM.
- ⚠️ [rtlsdr-tv-whitespace-monitor](https://github.com/usnistgov/rtlsdr-tv-whitespace-monitor) `[2016-04]` - A TV whitespace monitor that uses RTL SDR.
- [ns3-mmwave-hbf](https://codeberg.org/gomezcuba/ns3-mmwave-hbf) - Hybrid Beamforming in 5G mmWave Networks: a Full-stack Perspective forked from https://github.com/mychele/ns3-mmwave-hbf Hosted on **Codeberg**.
- [rfsoc_ofdm](https://github.com/strath-sdr/rfsoc_ofdm) `[2026-10]` - PYNQ example of an OFDM transmitter and receiver on AMD RFSoC.
- [dtmb-sdr](https://github.com/ningzichun/dtmb-sdr) `[2026-10]` - DTMB (GB 20600-2006) software receiver for SDR devices and raw IQ files in C++20 and Python.
- [sdr-ofdm-ip-protocol](https://github.com/DSR3164/sdr-ofdm-ip-protocol) `[2026-12]` - SDR-based IP tunneling protocol implementing OFDM modulation for point-to-point wireless networking.
- [UHD](https://github.com/EttusResearch/uhd) `[2026-12]` - USRP Hardware Driver: host driver and API for all Ettus/NI USRP SDRs. FPGA sources: [EttusResearch/fpga](https://github.com/EttusResearch/fpga).
- [LimeSuiteNG](https://github.com/myriadrf/LimeSuiteNG) `[2026-12]` - Next-generation driver and tools for LimeSDR boards from MyriadRF. Hardware designs: [LimeSDR-USB](https://github.com/myriadrf/LimeSDR-USB), [LimeSDR-Mini-v2](https://github.com/myriadrf/LimeSDR-Mini-v2), [LimeSDR-XTRX](https://github.com/myriadrf/LimeSDR-XTRX). Legacy driver: [LimeSuite](https://github.com/myriadrf/LimeSuite).
- [SDRangel](https://github.com/f4exb/sdrangel) `[2026-12]` - SDR Rx/Tx software for Airspy, BladeRF, HackRF, LimeSDR, PlutoSDR, RTL-SDR, USRP and more, with DMR, dPMR, and other digital voice demodulators.
- [GNU Radio](https://github.com/gnuradio/gnuradio) `[2026-12]` - Free software radio ecosystem with signal processing blocks for SDR. Base of many gr-* projects in this list. Next generation: [gnuradio4](https://github.com/gnuradio/gnuradio4).
- [GNU Radio 4.0](https://github.com/fair-acc/gnuradio4) `[2026-12]` - Next-generation GNU Radio flowgraph runtime in modern C++, developed with FAIR/GSI.
- [gr-limesdr](https://github.com/myriadrf/gr-limesdr) `[2026-01]` - GNU Radio source and sink blocks for LimeSDR boards.
- [SDRhound](https://github.com/wrait8/SDRhound) `[2026-12]` - Android RTL-SDR receiver with on-device demodulation: wideband radio, ADS-B, GSM control-channel analysis and satellite images.
- [HackRF](https://github.com/greatscottgadgets/hackrf) `[2026-12]` - Open hardware SDR platform (1 MHz to 6 GHz) with host software and firmware. From Great Scott Gadgets.
- [FutureSDR](https://github.com/FutureSDR/FutureSDR) `[2026-10]` - Async SDR runtime in Rust for heterogeneous architectures, with CPU, GPU, FPGA and WebAssembly targets.
- [IQEngine](https://github.com/IQEngine/IQEngine) `[2026-07]` - Web-based SDR toolkit to analyze, process and share RF recordings in SigMF format.
- [LiteX-M2SDR](https://github.com/enjoy-digital/litex_m2sdr) `[2026-12]` - Open gateware and software for an M.2 SDR board based on LiteX and the AD9361.
- [5g-nr-pusch](https://github.com/gc1905/5g-nr-pusch) `[2025-11]` - MATLAB transmitter and receiver chain of the 5G NR PUSCH as defined by 3GPP.
- [OpenISAC](https://github.com/zhouzhiwen2000/OpenISAC) `[2026-12]` - Open platform for real-time OFDM integrated sensing and communication (ISAC) experiments on SDR.
- [python_5gtoolbox](https://github.com/hahaliu2001/python_5gtoolbox) `[2026-08]` - 3GPP-compliant 5G NR physical layer library in Python, with high-PHY and low-PHY implementations.
- [AFDM-USRP-Demos](https://github.com/eric-hs-rou/AFDM-USRP-Demos) `[2026-08]` - Over-the-air USRP implementation of AFDM (affine frequency division multiplexing), a 6G waveform candidate.
- [SDR++](https://github.com/AlexandreRouma/SDRPlusPlus) `[2026-12]` - Cross-platform SDR receiver for RTL-SDR, HackRF, Airspy, LimeSDR, USRP and more, with a plugin system.
- [OnAir](https://github.com/adswill/OnAir) `[2026-12]` - SDR receiver for macOS, Windows and Linux: digital TV (DVB-T/T2, ATSC, ISDB-T, DTMB), DAB and HF digital modes.
- [openwrt-one-sdr](https://github.com/alphafox02/openwrt-one-sdr) `[2026-10]` - Wideband IQ capture on the OpenWrt One Wi-Fi radio (MediaTek MT7981): 40 MSps 14-bit VITA 49 over 2.5 GbE.
- [inspectrum](https://github.com/miek/inspectrum) `[2025-12]` - Offline radio signal analyser for recorded IQ files. Helps to find symbol rates and decode bits.
- [SigDigger](https://github.com/BatchDrake/SigDigger) `[2026-02]` - Qt digital signal analyzer for SDR captures, built on the Suscan and Sigutils libraries.
- [Maia SDR](https://github.com/maia-sdr/maia-sdr) `[2026-12]` - Open-source FPGA SDR firmware for the ADALM-Pluto with a web spectrum and waterfall UI.
- [AFF3CT](https://github.com/aff3ct/aff3ct) `[2026-12]` - Fast FEC simulator and library (LDPC, polar, turbo codes) for SDR and digital communications.
- [5G-NR-LDPC-CPP](https://github.com/just1nGH/5G-NR-LDPC-CPP) `[2025-11]` - C++ implementation of 5G NR LDPC encoding and decoding.
- Additional sdr sub-projects: [gr-osmosdr](https://gitea.osmocom.org/sdr/gr-osmosdr), [gr-iqbal](https://gitea.osmocom.org/sdr/gr-iqbal), [gr-gsm](https://gitea.osmocom.org/sdr/gr-gsm), [airprobe](https://gitea.osmocom.org/sdr/airprobe), [ais-tx](https://gitea.osmocom.org/sdr/ais-tx), [libusrp](https://gitea.osmocom.org/sdr/libusrp)
- [D325f-SDR](https://github.com/loganzarov-alt/D325f-SDR) `[2026-11]` - Experimental SDR that uses the cellular modem of an LG D325 phone for IQ capture.
- [PySpecSDR](https://github.com/xqtr/PySpecSDR) `[2026-05]` - Text-mode Python SDR spectrum analyzer and signal processor.
- [retrogram-plutosdr](https://github.com/r4d10n/retrogram-plutosdr) `[2025-10]` - Wideband spectrum analyzer for PlutoSDR in the terminal, with ASCII art.
- [5g-ldpc](https://github.com/xiaoshaoning/5g-ldpc) `[2026-08]` - 5G NR LDPC encoder and decoder.
- [SoapySDR](https://github.com/pothosware/SoapySDR) `[2026-12]` - Vendor and platform neutral SDR support library: one C/C++/Python API for USRP, LimeSDR, HackRF, RTL-SDR and other devices through driver modules.
- [SDRmm](https://github.com/Newspicel/sdrmm) `[2026-12]` - Modular client-server SDR to listen, decode and record: patch radios, channels and displays, and run the server next to the antenna.
- [LR2021-SDR](https://github.com/SAMS0N1TE/lr2021-sdr) `[2026-12]` - Raw I/Q capture on the Semtech LR2021: a LoRa chip that tunes from 100 MHz to 2.74 GHz and streams I/Q at up to 800 kSa/s over USB or Wi-Fi.
- [FEC](https://github.com/dshekhalev/FEC) `[2026-10]` - FEC codec IP core library (BCH, Reed-Solomon, LDPC, Turbo) in SystemVerilog.
- [vamp-mimo-gpu](https://github.com/SaloQT/vamp-mimo-gpu) `[2026-12]` - Cross-vendor zero-CUDA 5G NR GPU PHY engine in Rust and WGSL (Vulkan, Metal, DX12) with 3GPP TS 38.212 BG1/BG2 Layered QC-LDPC, Soft-Output MIMO (Slot-VAMP, Cholesky-EP, MMSE), DMRS Wiener-LMMSE channel estimation, C ABI, Sionna 2.2 wrappers, and a GNU Radio block.
- [ZeSDR](https://github.com/ZeSDR/ZeSDR) `[2026-12]` - Replacement firmware (boot loader, Linux, radio server) for the PlutoSky R2 and AntSDR E200 (Zynq-7020 + AD9361) that streams samples over gigabit Ethernet. Gateware: [ZeSDR-gateware](https://github.com/ZeSDR/ZeSDR-gateware) (Migen/LiteX).


### SDR on ESP32

Projects that use the ESP32 Wi-Fi radio as an SDR, or that run an external SDR from an ESP32. For LTE and 5G on the same radio, see NoModem and newmodem in [User Equipment](#user-equipment) and ChipCell in [Radio Access Network](#radio-access-network).

- [ESP-SDR](https://github.com/ESPARGOS/esp-sdr) `[2026-11]` - Raw I/Q capture from the undocumented ESP32 radio makes the chip a low-duty-cycle SDR. Web UI: [esp-web-sdr](https://github.com/ESPARGOS/esp-web-sdr); Zephyr port: [esp-sdr-zephyr](https://github.com/cyber-murmel/esp-sdr-zephyr); SoapySDR driver: [SoapyESPSDR](https://github.com/ESPARGOS/SoapyESPSDR); SpyServer and rtl_tcp bridge: [esp-sdr-bridge](https://github.com/z2labs/esp-sdr-bridge).
- [eSpDR](https://github.com/h0m3us3r/eSpDR) `[2026-10]` - Streams raw I/Q from an ESP32-S3 radio to a Linux host at 80 Msps, through an FPGA board and USB 3.
- [s31-sdr](https://github.com/alphafox02/s31-sdr) `[2026-10]` - SDR firmware for the ESP32-S31 that streams 10-bit I/Q as VITA-49 over Gigabit Ethernet. SoapySDR driver: [SoapyVITA49](https://github.com/alphafox02/SoapyVITA49).
- [ESPsoup firmware](https://github.com/pit711/espsoup-firmware) `[2026-10]` - Receive-only ESP-SDR fork for the ESP32-C5 (2.4 and 5 GHz) with continuous I/Q capture and on-chip demodulation.
- [esp32-iq-tx](https://github.com/whstudio123/esp32-iq-tx) `[2026-10]` - Transmits arbitrary I/Q samples from SRAM on the ESP32-S3 and ESP32-S31. Includes QPSK and 16QAM OFDM waveforms, and spectrum and constellation tools for the ANTSDR E310.
- [esp32-sdr-trx](https://github.com/jochenhammes/esp32-sdr-trx) `[2026-10]` - Single-board ESP32-S3 transceiver: rtl_tcp receiver, and FM, SSB and RTTY transmitter for the 13 cm amateur band. Stand-alone version with front panel: [ESP32-RTX-SA](https://github.com/barisdinc/ESP32-RTX-SA).
- [ESP32-DATV](https://github.com/SP8ESA/ESP32-DATV) `[2026-10]` - DVB-S and DVB-S2 amateur TV transmitter for the 13 cm band on a bare ESP32-C3. Fork that works without a PC: [ESP32-DATV-SA](https://github.com/barisdinc/ESP32-DATV-SA).
- [ESP32-C5 DATV Beacon](https://github.com/Photoluis/ESP32-C5_13-6CM_pdx-datv-beacon) `[2026-11]` - Dual-band DVB-S2 DATV beacon (13 cm and 6 cm) on an ESP32-C5 using the Wi-Fi transmitter as an I/Q modulator.
- [widscan58](https://github.com/CapnBry/widscan58) `[2026-12]` - ESP-SDR scanner for FPV video transmitter channels.
- [esp-rtl-sdr](https://github.com/hardcoreerik/esp-rtl-sdr) `[2026-12]` - ESP-IDF USB host driver for RTL2832U receivers on the ESP32-P4.
- [OrcSDR](https://github.com/hardcoreerik/OrcSDR) `[2026-12]` - Portable touchscreen SDR for the M5Stack Tab5 with RTL-SDR dongles: spectrum, waterfall, FM/AM, shortwave and ADS-B.

## Core Network

### 5G

- [Open5GS](https://open5gs.org) `[2025-12]` - 5G, R14 4G EPC core with independent MME, HSS, SGW, PGW, PCRF, UPF, SMF, NRF functions. Follow-up of NextEPC. [github](https://github.com/open5gs)
- [mmt-studio-5g6g](https://github.com/Makemytechnology/mmt-studio-5g6g) `[2026-10]` - Open-source 5G SA core (MMT Studio Core) built on Open5GS, for private 5G lab and testbed deployments.
- [OAI 5GCN](https://gitlab.eurecom.fr/oai/cn5g) - OAI(Open Air Interface) was initially developed by EURECOM, provides a 3GPP-Compliant 5G SA Core Network.
- ⚠️ [travelping-vpp](https://github.com/travelping/vpp) `[2021-01]` - UPF plugins implements a GTP-U user plane based on 3GPP TS 23.214 and 3GPP TS 29.244 Release 15, adding UPF as a plugin to VPP.
- ⚠️ [IITB 5G SBA PoC](https://github.com/iithnewslab/SBA-gRPC-5G) `[2019-08]` - Prototyping and Load Balancing the Service Based Architecture of 5G Core using NFV - [research paper from IITB](https://github.com/iithnewslab/SBA-gRPC-5G/blob/master/Presentation_Netsoft19_gRPC_5G.pdf)
- [Free5GC](https://www.free5gc.org/) `[2026-12]` - The free5GC is an open-source project for 5th generation (5G) mobile core network hosted by [CS Lab](https://cslab.cs.nycu.edu.tw/). Written in Golang. Per-NF repos: [AMF](https://github.com/free5gc/amf), [SMF](https://github.com/free5gc/smf), [AUSF](https://github.com/free5gc/ausf), [UDM](https://github.com/free5gc/udm), [UDR](https://github.com/free5gc/udr), [PCF](https://github.com/free5gc/pcf), [NRF](https://github.com/free5gc/nrf), [NSSF](https://github.com/free5gc/nssf), [NEF](https://github.com/free5gc/nef), [CHF](https://github.com/free5gc/chf), [N3IWF](https://github.com/free5gc/n3iwf), [TNGF](https://github.com/free5gc/tngf), [TNGFUE](https://github.com/free5gc/tngfue). Protocols: [NGAP](https://github.com/free5gc/ngap), [NAS](https://github.com/free5gc/nas), [PFCP](https://github.com/free5gc/pfcp), [SCTP](https://github.com/free5gc/sctp), [aper (PER)](https://github.com/free5gc/aper), [TLV](https://github.com/free5gc/tlv). Tooling: [openapi](https://github.com/free5gc/openapi), [util](https://github.com/free5gc/util), [webconsole](https://github.com/free5gc/webconsole), [go-gtp5gnl](https://github.com/free5gc/go-gtp5gnl).
- [5GC Swagger APIS](https://github.com/jdegre/5GC_APIs) `[2024-06]` - RESTful APIs of main Network Functions in the 3GPP 5G Core Network. R16.
- [5G GTP kernel driver](https://github.com/free5gc/gtp5g) `[2026-12]` - gtp5g is a customized Linux kernel module 5G GTP-U to handle packet by PFCP IEs such as PDR and FAR. Per 3GPP TS 29.281 and 3GPP TS 29.244.
- [UPF (OMEC)](https://github.com/omec-project/upf) `[2026-12]` - 4G/5G Mobile Core User Plane from the OMEC/SD-Core project. Successor to upf-epc.
- [OpenUPF](https://github.com/5GOpenUPF/openupf) `[2021-05]` - A 3GPP R16 compliant open source 5G core UPF (User Plane Function).
- [Katana Slice Manager](https://github.com/core-ncsrd/katana) `[2026-07]` - Katana Slice Manager is a central software component responsible for controlling all the devices comprising the network, providing an interface for creating, modifying, monitoring and deleting slices.
- [my5G-core](https://github.com/my5G/my5G-core) `[2021-01]` - Currently, my5G-core is a fork of the free5GC project, with some extensions to facilitate the deployment.
- [III-5GC-Free-Trial](https://github.com/III-5GC/III-5GC-Free-Trial) `[2021-05]` - The basic III-5GC is a free trial for lab research, prototype product testing and simple 5G end-to-end demonstration.
- [upf-bpf](https://github.com/navarrothiago/upf-bpf) `[2024-09]` - An open source C++ library powered by eBPF/XDP for user plane in mobile core network (5G/LTE).
- [5G_CN](https://github.com/wnlUc3m/5G_CN) `[2019-08]` - This is a basic implementation of a 5G Core Network supporting 4G LTE control signalling.
- [upf-xdp](https://github.com/801room/upf-xdp) `[2021-01]` -  it shows the possibility of using xdp to implement 5g upf.
- [SD-Core](https://opennetworking.org/sd-core/) - A 4G/5G core based on [OMEC](https://www.opennetworking.org/omec/) for 4G and a fork of [Free5GC](https://www.free5gc.org/) for 5G, with a P4-based UPF. Per-NF repos: [AMF](https://github.com/omec-project/amf), [SMF](https://github.com/omec-project/smf), [AUSF](https://github.com/omec-project/ausf), [NRF](https://github.com/omec-project/nrf), [PCF](https://github.com/omec-project/pcf), [UDM](https://github.com/omec-project/udm), [UDR](https://github.com/omec-project/udr), [N3IWF](https://github.com/omec-project/n3iwf), [NGAP](https://github.com/omec-project/ngap), [NAS](https://github.com/omec-project/nas), [SIMAPP](https://github.com/omec-project/simapp), [webconsole](https://github.com/omec-project/webconsole).
- [Magma](https://github.com/magma/magma) `[2026-07]` - Rearchitected core network with access gateway (MME+P/SGW), federation gateway for auth (S6a) and billing (Gx, Gy). Initiated by FB on a the OAI EPC code base.
- ⚠️ [5GCoreNetSDK](https://github.com/5GCoreNet/5GCoreNetSDK) `[2023-06]` - 5GCoreNetSDK is a fully-featured Golang SDK for developing inside 5GC (Release-18).
- [eupf](https://github.com/edgecomllc/eupf) `[2026-11]` - Open Source UPF built on eBPF.
- [UPG-VPP](https://github.com/travelping/upg-vpp) `[2026-04]` - High-performance User Plane Gateway (UPG) based on FD.io VPP from Travelping.
- [qcore](https://github.com/nplrkn/qcore) `[2026-03]` - The world's most lightweight 5G Core (probably)
- [NEF_emulator](https://github.com/medianetlab/NEF_emulator) `[2025-02]` - Configurable emulated environment for providing 3GPP Network Exposure Function (NEF) APIs. Enables testing of network applications against 5GC exposure capabilities.
- [Ella Core](https://github.com/ellanetworks/core) `[2026-12]` - Lightweight 5G core for private networks. Single binary with embedded DB, web UI, REST API, and OpenTelemetry. Written in Go.
- [Ella IMS](https://github.com/ellanetworks/ims) `[2026-12]` - Beta IMS for private 4G and 5G networks in one application: voice and video calls, SIP trunks, IMS-AKA over Cx and IPsec. From Ella Networks.
- [Ella SMSC](https://github.com/ellanetworks/smsc) `[2026-12]` - Beta SMS service centre for private 4G and 5G networks: SMS over NAS on SGd, SMS over IP, and store and forward. From Ella Networks.
- [Ella MOCN](https://github.com/ellanetworks/mocn) `[2026-12]` - Alpha multi-operator core network gateway that shares one 4G and 5G radio network between operators. From Ella Networks.
- [UnifyAir Core](https://github.com/unifyair/unifyair-core) `[2026-12]` - 5G Core Network Functions (AMF, UPF, SMF) implementation in Rust, based on 3GPP Release 17.
- [HEXAeBPF](https://github.com/coranlabs/HEXAeBPF) `[2025-10]` - eBPF-defined interoperable 5G Core (eDC).
- [NextMN-UPF](https://github.com/nextmn/UPF) `[2026-12]` - Experimental user-space 5G UPF in Go. Interoperable with free5GC and UERANSIM.
- [claudia-5gc](https://github.com/francurieses/claudia-5gc) `[2026-12]` - From-scratch 5G Core Standalone (3GPP Rel-17): NRF, AMF, SMF, UPF, PCF, UDM.
- [opensource-5g-core](https://github.com/UmakantKulkarni/opensource-5g-core) `[2026-08]` - Helm charts and Dockerfiles to deploy open-source 5G core network components.
- [go-upf](https://github.com/free5gc/go-upf) `[2026-12]` - Go-based UPF implementation for free5GC.
- [SigScale CHF](https://github.com/sigscale/chf) `[2026-07]` - 3GPP 5GC Charging Function (CHF) in Erlang. Part of the SigScale telecom stack.
- [QORE](https://github.com/coranlabs/QORE) `[2025-11]` - Quantum Secure Core: Beyond 5G Core integrated with Post-Quantum Cryptography and QRNG. From CoRAN Labs.
- ⚠️ [SEPP](https://github.com/ellanetworks/sepp) `[2025-08]` - Open source 5G Security Edge Protection Proxy. From Ella Networks.
- [free5gc n3iwue](https://github.com/free5gc/n3iwue) `[2026-10]` - N3IWF UE simulator for non-3GPP access testing. From the free5GC project.
- [upf_p4_poc](https://github.com/801room/upf_p4_poc) `[2020-10]` - Proof of concept for 5G UPF based on P4 programmable data plane. From the upf-xdp author.
- [NWDAF](https://github.com/net-ty/mnc_NWDAF) `[2024-01]` - Network Data Analytics Function (NWDAF) implementation in Go.
- [OAI CN5G NWDAF](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-nwdaf) `[2026-08]` - OpenAirInterface NWDAF with AnLF and MTLF separation per 3GPP Release 17. Hosted on **GitLab (Eurecom)**.
- [closed-loop-nwdaf](https://github.com/fatemeshafiee/closed-loop-nwdaf) `[2026-08]` - NWDAF integrated with OAI and Open5GS for closed-loop security automation. ML model provisioning via MLflow.
- [open5gs-nwdaf](https://github.com/cem8kaya/open5gs-nwdaf) `[2026-08]` - Open-source NWDAF implementation for Open5GS, compliant with 3GPP TS 23.288.
- [OAI CN5G LMF](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-lmf) `[2026-11]` - OpenAirInterface Location Management Function for 5G positioning (UL-TDoA). Hosted on **GitLab (Eurecom)**.
- [nokia 5G Network Emulator](https://github.com/nokia/5g-network-emulator) `[2026-11]` - 5G network emulator from Nokia.
- [SD-Core Helm Charts](https://github.com/omec-project/sdcore-helm-charts) `[2026-12]` - Official Helm charts for packaging and deploying the SD-Core 5G core (Aether/OMEC).
- [UE-non3GPP](https://github.com/LABORA-INF-UFG/UE-non3GPP) `[2025-02]` - Open-source User Equipment for non-3GPP access via N3IWF. Useful for testing 5G core untrusted/trusted Wi-Fi access flows.
- [opncell](https://github.com/opncell/opncell) `[2026-12]` - OPNsense plugin that adds private 5G/LTE network capability out-of-the-box by integrating Open5GS with the OPNsense firewall.
- [OAI CN5G AMF](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-amf) `[2026-12]` - OpenAirInterface 5G Access and Mobility Management Function (AMF). Active C++ implementation, Apache 2.0. Hosted on **GitLab (Eurecom)**. Companion NFs: [SMF](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-smf), [UPF](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-upf), [NRF](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-nrf), [AUSF](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-ausf), [UDM](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-udm), [UDR](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-udr), [PCF](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-pcf), [NSSF](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-nssf), [NEF](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-nef).
- [5gdeploy](https://github.com/usnistgov/5gdeploy) `[2026-05]` - 5G core deployment helper for spinning up multi-NF 5GC topologies with various open-source cores (Open5GS, free5GC, OAI). From NIST.
- [Rapid5GS](https://rapid5gs.com) `[2026-10]` - One-command installer that takes a bare Debian box to a working Open5GS EPC/5GC, with systemd services and a live throughput monitor. From Alabama Lightwave, a working WISP. [github](https://github.com/joshualambert/rapid5gs)
- [openpacketcore-sdk](https://github.com/openpacketcore/openpacketcore-sdk) `[2026-12]` - Rust SDK for building cloud-native 5G packet core network functions: runtime chassis and 3GPP protocol codecs (GTP and others).
- ⚠️ [BESS (UPF)](https://github.com/omec-project/bess) `[2026-08]` - Berkeley Extensible Software Switch fork used to develop the OMEC/SD-Core 5G UPF (User Plane Function).
- [Nephio free5GC operators](https://github.com/nephio-project/free5gc) `[2026-02]` - Nephio operators and packages for deploying free5GC on Kubernetes via the Nephio framework.


- [docker_open5gs_volte_sms_config](https://github.com/s5uishida/docker_open5gs_volte_sms_config) `[2023-12]` - VoLTE and SMS Configuration for docker_open5gs.
- [simple_measurement_of_upf_performance](https://github.com/s5uishida/simple_measurement_of_upf_performance) `[2025-01]` - Simple Measurement of UPF Performance.
- [simple_measurement_of_upf_performance_6](https://github.com/s5uishida/simple_measurement_of_upf_performance_6) `[2026-01]` - Simple Measurement of UPF Performance 6.
- [simple_measurement_of_upf_performance_9](https://github.com/s5uishida/simple_measurement_of_upf_performance_9) `[2026-01]` - Simple Measurement of UPF Performance 9.
- [Open5gs_Config](https://github.com/herlesupreeth/Open5gs_Config) `[2021-05]` - Open5gs Configuration files for IMS/VoLTE.
- [docker-open5gs-basic-config](https://codeberg.org/boxedtoast/docker-open5gs-basic-config) - Stripped down LTE only open5gs docker configs. Hosted on **Codeberg**.
- [upf-benchmark](https://gitea.osmocom.org/cellular-infrastructure/upf-benchmark) - Tools and configs to set up UPF benchmarking. Hosted on **Osmocom Gitea**.
- [note_5g_suci_profile_ab](https://github.com/s5uishida/note_5g_suci_profile_ab) `[2026-09]` - A Note for 5G SUCI Profile A/B Scheme
- [nextgcore](https://github.com/NextgCoreLab/nextgcore) `[2026-12]` - Open-source NextG 5G core (EPC) implementation.
- [rt-5gc-service-consumers](https://github.com/5G-MAG/rt-5gc-service-consumers) `[2026-12]` - 5G-MAG reusable service-consumer libraries for interacting with 5GC network functions over the service-based interface.
- [telecom-platform](https://github.com/nutcas3/telecom-platform) `[2026-05]` - Full-stack sovereign private 5G/LTE platform covering core network integration, subscriber management, charging and developer APIs (Go/Rust/eBPF).
- [NextMN-SRv6](https://github.com/nextmn/SRv6) `[2026-12]` - Experimental SRv6 MUP Endpoint Behaviors implementation (RFC 9433) for mobile user plane. From NextMN.
- [zebra-rs](https://github.com/zebra-rs/zebra-rs) `[2026-12]` - BGP, OSPF, and IS-IS routing stack with SRv6, SR-MPLS, L3VPN, and EVPN extensions, written from scratch in Rust. zebra-rs implements BGP Mobile User Plane (BGP-MUP, SAFI 85) as specified in [draft-ietf-bess-mup-safi](https://datatracker.ietf.org/doc/draft-ietf-bess-mup-safi/). `SMF --<PFCP/N4>--> zebra-rs MUP-C --<BGP MUP(SAFI 85)>--> SRv6 PEs`. [zebra-rs docs - BGP Mobile User Plane (MUP) and the MUP Controller](https://zebra.rs/docs.html#ch-02-35-bgp-mup) for details.
- [pei-nwdaf](https://github.com/ATNoG/pei-nwdaf) `[2026-11]` - Open-source 3GPP Network Data Analytics Function (NWDAF) turning 5G core signaling into operational metrics.
- [IOS-MCN](https://github.com/ios-mcn/ios-mcn-releases) `[2026-06]` - Indian Open Source for Mobile Communication Networks: releases of an integrated open-source 5G stack.
- [phine.af](https://github.com/phinetech/phine.af) `[2026-12]` - 5G core Application Function (AF) in C++ with dynamic QoS configuration.
- [Serverless5GC](https://github.com/haidinhtuan/serverless5gc) `[2026-06]` - Function-per-procedure 5G core on OpenFaaS: 31 serverless functions across 12 NFs.
- Additional omec-project sub-projects: [nssf](https://github.com/omec-project/nssf)

### 4G

- ⚠️ [NextEPC](https://nextepc.org) - R13 4G EPC core with independent MME, HSS, SGW, PGW, PCRF functions. [github](https://github.com/nextepc/) _Superseded by Open5GS._
- ⚠️ [C3PO](https://github.com/omec-project/c3po) `[2022-03]` - HSS, CDF, CTF, PCRF around Cassandra DB, and backed by hardware security through SGX from the [OMEC](https://www.opennetworking.org/omec/).
- ⚠️ [NGIC-RTC](https://github.com/omec-project/ngic-rtc) `[2021-05]` - Control User Plane Separated (CUPS) architecture 3GPP TS23501 based implementation of EPC Service and Packet Gateway functions (SGW, PGW) from the [OMEC](https://www.opennetworking.org/omec/).
- ⚠️ [OpenMME](https://github.com/omec-project/openmme) `[2020-10]` - OpenMME is a grounds up implementation of the Mobility Management Entity EPC S1 front end to the Cell Tower (eNB) from the [OMEC](https://www.opennetworking.org/omec/).
- [srsEPC](https://github.com/srslte/srslte) `[2026-12]` - light-weight LTE core network implementation with MME, HSS and S/P-GW.
- [corenet](https://github.com/mitshell/corenet) `[2024-03]` - Minimal 3G and LTE / EPC core network using Pycrate library.
- [erGW](https://github.com/travelping/ergw) `[2022-03]` - This is a 3GPP GGSN and PDN-GW implemented in Erlang.
- [vEPC IITB](https://github.com/networkedsystemsIITB/NFV_LTE_EPC) `[2018-06]` - vEPC is a simple virtualized form of Long Term Evolution Evolved Packet Core (LTE EPC) from IITB india.
- [pyHSS](https://github.com/pyhss/pyhss) `[2026-11]` - PyHSS is a simple Home Subscriber Server (HSS) used by LTE (4G) Evolved Packet Core (EPC) networks, written in Python. 3GPP network elements like the MME and PCRF communicate with the HSS via the DIAMETER protocol, with some extensions defined by 3GPP.
- [coreswitch](https://github.com/coreswitch/coreswitch) `[2019-09]` - coreswitch is an open soruce project for EPC (Evolved Packet Core) of LTE and 5G infrastructure. Right now we are implementing MME (Mobility Management Entity).
- [SGs](https://github.com/fasferraz/SGs) `[2023-10]` - This is a MSS SGs SCTP Server written in python3 that can be used with a MME to test some SGs features, like IMSI Attach, Location Update, SMS (Sending/Receiving/Alerting) or Paging (for SMS or CS-Fallback).
- [dra-guard](https://github.com/acassen/dra-guard) `[2026-08]` - DRA-Guard is a SCTP proxy offering access to Diameter payload.
- [gtp-guard](https://github.com/acassen/gtp-guard) `[2026-12]` - The main goal of this project is to provide robust and secure extensions to GTP protocol (GPRS Tunneling Protocol).
- [osmo-s1gw](https://gitea.osmocom.org/erlang/osmo-s1gw) - S1AP gateway/proxy in Erlang for 4G LTE. Bridges eNB-facing and CN-facing IP networks. Hosted on **Osmocom Gitea**.
- [osmo-upf](https://gitea.osmocom.org/cellular-infrastructure/osmo-upf) - Osmocom UPF (User Plane Function) in C with PFCP session management. Hosted on **Osmocom Gitea**.
- [LibNbiot](https://github.com/telekom/LibNbiot) `[2023-04]` - Non-blocking MQTT-SN Library for NB-IoT
- [LTECoverageTool](https://github.com/usnistgov/LTECoverageTool) `[2020-05]` - The LTE Coverage Tool application and SDK enable first responders and public safety personnel to survey and evaluate ...
- [OAI-5G](https://github.com/herlesupreeth/OAI-5G) `[2016-11]` - EmPOWER Agent integration with OpenAirInterface stack
- ⚠️ [5G-NR-LTE-Sidelink-Capacity-Estimator](https://github.com/usnistgov/5G-NR-LTE-Sidelink-Capacity-Estimator) `[2022-10]` - This tool computes the expected link capacity in data rate (Mbit/s) for sidelink considering 5G New Radio (NR) and Lo...
- [edrx](https://github.com/fasferraz/edrx) `[2021-06]` - NB-IoT paging in extendedDRX
- [Sidelink-5G-OAI-dashboard](https://github.com/shariquetelco/Sidelink-5G-OAI-dashboard) `[2026-01]` - Real-time tactical monitoring dashboard for OpenAirInterface 5G Sidelink Mode 2 D2D communications
- [qppsim](https://github.com/usnistgov/qppsim) `[2019-03]` - A Tool for Rapid Prototyping of LTE QoS, Priority and Pre-emption
- [OAI-Colosseum](https://github.com/wineslab/OAI-Colosseum) `[2025-11]` - OpenAirInterface configs and tools
- [C-V2XInteroperabilityAnalyzer](https://github.com/usnistgov/C-V2XInteroperabilityAnalyzer) `[2025-04]` - Cellular Vehicle-to-Everything (C-V2X) Interoperability Analyzer based on SAE and IEEE 1609.x standards
- [nr-prose-ns3-module](https://github.com/usnistgov/nr-prose-ns3-module) `[2024-10]` - ns-3 module for 5G NR ProSe
- [Ukama](https://github.com/ukama/ukama) `[2026-12]` - Open-source cellular network stack for community operators: cloud-native core, node software and management console.
- [sparta-hss-foss](https://github.com/sipgate/sparta-hss-foss) `[2026-12]` - Base implementation of an HSS for a 4G mobile network, from sipgate.
- [VectorCore HSS](https://github.com/vectorcore-mobile/vectorcore-hss) `[2026-12]` - HSS, PCRF, EIR, HLR, UDM, UDR and PCF for 2G/3G, LTE, 5GC and IMS.
- [VectorCore MME](https://github.com/vectorcore-mobile/vectorcore-mme) `[2026-12]` - LTE Mobility Management Entity (MME) in Go.
- [VectorCore SGW](https://github.com/vectorcore-mobile/vectorcore-sgw) `[2026-12]` - LTE Serving Gateway (SGW) in Go with an eBPF dataplane.
- [VectorCore SMF/UPF](https://github.com/vectorcore-mobile/vectorcore-UPF) `[2026-11]` - Converged SMF/UPF in Go, also acting as PGW-C/PGW-U for 4G.

### 3G

- [OsmoHNBGW](https://osmocom.org/projects/osmohnbgw) - An Open Source implenentation of a HNB-GW (HomeNodeB-Gateway), implementing the Iuh, IuCS and IuPS interfaces. It aggregates the Iuh links from femtocells (hNodeBs) and presents them as regular IuCS and IuPS towards MSC and SGSN.

### 2G + 3G

- [OsmoMSC](https://osmocom.org/projects/osmomsc/wiki) - Open Source implementation of a MSC (Mobile Switching Centre). It provides a 3GPP AoIP interface towards BSCs like OsmoBSC as well as 3GPP IuCS towards RNCs or HNB-GWs like OsmoHNBGW as well as GSUP towards OsmoHLR.
- [OsmoHLR](https://osmocom.org/projects/osmo-hlr/wiki/OsmoHLR) - Open Source implementation of a HLR (Home
  Location Register).  It provides a GSUP protocol interface to OsmoMSC and OsmoSGSN.
- [OsmoSGSN](https://osmocom.org/projects/osmosgsn/wiki/OsmoSGSN) - Open Source implementation of a SGSN (Serving GPRS Support Node).  It provides a Gb/IP interface towards PCUs, an IuCS interface towards RNC/HNBGW, a GSUP interface to OsmoHLR and the GTP based Gp interface to the GGSN.
- [OsmoGGSN](https://osmocom.org/projects/openggsn/wiki) - Open Source implementation of a GGSN (Gateway GPRS Support Node).  It provides a Gp interface towards the SGSN and a Gi interface toward the external IP network.
- [OsmoMGW](https://osmocom.org/projects/osmo-mgw/wiki) - Open Source implementation of a MGW (Media GateWay).  It is used by OsmoBSC, OsmoMSC as well as OsmoHNBGW to provide RTP user plane routing/multiplexing. Supports LCLS and IuFP.
- [OsmoSTP](https://osmocom.org/projects/osmo-stp/wiki) - Open Source implementation of a STP (Signal Transfer Point).  It is used to route SS7 traffic between other software (like MSC, BSC, ...) via M3UA, SUA and SCCPlite.
- [OsmoCBC](https://gitea.osmocom.org/cellular-infrastructure/osmo-cbc) - Cell Broadcast Centre in C. Distributes cell broadcast and emergency alert messages via CBSP protocol, with REST API. Hosted on **Osmocom Gitea**.
- [OsmoSMLC](https://gitea.osmocom.org/cellular-infrastructure/osmo-smlc) - Serving Mobile Location Centre for cellular network location services. Hosted on **Osmocom Gitea**.
- [osmo-sip-connector](https://gitea.osmocom.org/cellular-infrastructure/osmo-sip-connector) - MNCC-to-SIP bridge for OsmoMSC VoIP interfacing. Hosted on **Osmocom Gitea**.


- [osmo-ci](https://gitea.osmocom.org/osmocom/osmo-ci) - Osmocom Continuous Integration. Hosted on **Osmocom Gitea**.
- [libosmo-abis](https://gitea.osmocom.org/osmocom/libosmo-abis) - Osmocom library for A-bis (E1/IP) interface. Hosted on **Osmocom Gitea**.
- [libosmo-netif](https://gitea.osmocom.org/osmocom/libosmo-netif) - Osmocom library for network/socket abstraction and osmux audio multiplex. Hosted on **Osmocom Gitea**.
- [libosmo-gprs](https://gitea.osmocom.org/osmocom/libosmo-gprs) - Osmocom GPRS protocol stack libraries. Hosted on **Osmocom Gitea**.
- [gapk](https://gitea.osmocom.org/osmocom/gapk) - GSM Audio Pocket Knife: transcoding between GSM voice codec formats. Hosted on **Osmocom Gitea**.
- [pyosmocom](https://gitea.osmocom.org/osmocom/pyosmocom) - Python osmocom core libraries for scripting and automation. Hosted on **Osmocom Gitea**.
- [osmo-dev](https://gitea.osmocom.org/osmocom/osmo-dev) - Osmocom Top-level Makefile and dev tools. Hosted on **Osmocom Gitea**.
- [osmo-rfds](https://gitea.osmocom.org/sdr/osmo-rfds) - RF delay simulator using ADALM-PLUTO. Hosted on **Osmocom Gitea**.
- [osmo-tacdb](https://gitea.osmocom.org/osmocom/osmo-tacdb) - TAC DB + Android app to collect them. Hosted on **Osmocom Gitea**.
- [osmo-codegen](https://gitea.osmocom.org/osmocom/osmo-codegen) - WIP Code Generator for GSM 04.08 encoder/decoder. Hosted on **Osmocom Gitea**.
- [ergw-pgw](https://github.com/travelping/ergw-pgw) `[2018-02]` - PGW GGSN Docker Container.
- [osmo-bsc-nat](https://gitea.osmocom.org/cellular-infrastructure/osmo-bsc-nat) - Osmocom BSC NAT: Aggregate multiple BSCs (A interfaces) in one BSC/A-interface. Hosted on **Osmocom Gitea**.
- [osmo-msc](https://gitea.osmocom.org/cellular-infrastructure/osmo-msc) - Osmocom Mobile Switching Centre. Hosted on **Osmocom Gitea**.
- [hera-tc-mgw](https://gitea.osmocom.org/themwi/hera-tc-mgw) - Front MGW component for the Hera MSC architecture from ThemWi. Hosted on **Osmocom Gitea**.
- [hera-msc-be](https://gitea.osmocom.org/themwi/hera-msc-be) - Hera MSC back end, connects to the ThemWi-modified OsmoMSC MNCC interface. Hosted on **Osmocom Gitea**.
- [osmo-sgsn](https://gitea.osmocom.org/cellular-infrastructure/osmo-sgsn) - Osmocom Serving GPRS Support Node for 2G(GPRS) and 3G(UMTS). Hosted on **Osmocom Gitea**.
- [osmo-ggsn](https://gitea.osmocom.org/cellular-infrastructure/osmo-ggsn) - Osmocom Gateway GPRS Support Node (GGSN), successor of OpenGGSN. Hosted on **Osmocom Gitea**.
- [osmo-gsm-tester](https://gitea.osmocom.org/cellular-infrastructure/osmo-gsm-tester) - Osmocom GSM Tester, jenkins integrated GSM hardware testing. Hosted on **Osmocom Gitea**.
- [osmo-gsm-manuals](https://gitea.osmocom.org/cellular-infrastructure/osmo-gsm-manuals) - Official Osmocom User Manuals (shared / common parts and build scripts). Hosted on **Osmocom Gitea**.
- [osmo-hnbgw](https://gitea.osmocom.org/cellular-infrastructure/osmo-hnbgw) - Osmocom Home NodeB Gateway, for attaching femtocells to the 3G CN (OsmoMSC, OsmoSGSN). Hosted on **Osmocom Gitea**.
- [osmo-hlr](https://gitea.osmocom.org/cellular-infrastructure/osmo-hlr) - Osmocom HLR for GSUP protocol towards OsmoSGSN and OsmoMSC. Hosted on **Osmocom Gitea**.
- [osmo-gbproxy](https://gitea.osmocom.org/cellular-infrastructure/osmo-gbproxy) - Omocom GPRS Gb interface aggregation/conversion proxy (between PCU/BSS and SGSN). Hosted on **Osmocom Gitea**.
- [osmo-iuh](https://gitea.osmocom.org/cellular-infrastructure/osmo-iuh) - Osmocom code for the Iuh interface (HNBAP, RUA, RANAP). Hosted on **Osmocom Gitea**.
- [osmo-el2tpd](https://gitea.osmocom.org/cellular-infrastructure/osmo-el2tpd) - Osmocom L2TP daemon compatible with Ericsson L2TP dialect (SIU). Hosted on **Osmocom Gitea**.
- [osmo-python-tests](https://gitea.osmocom.org/cellular-infrastructure/osmo-python-tests) - Hosted on **Osmocom Gitea**.
- [osmo-hnodeb](https://gitea.osmocom.org/cellular-infrastructure/osmo-hnodeb) - (upper layers of) HomeNodeB. Hosted on **Osmocom Gitea**.
- [osmo-bts-amp](https://gitea.osmocom.org/cellular-infrastructure/osmo-bts-amp) - BTS side amplifier (PA+LNA+Duplexer). Hosted on **Osmocom Gitea**.
- [osmo-rbs](https://gitea.osmocom.org/cellular-infrastructure/osmo-rbs) - Tools for experimentation with Ericsson RBS. Hosted on **Osmocom Gitea**.
- [osmo-abi-check](https://gitea.osmocom.org/cellular-infrastructure/osmo-abi-check) - Osmocom ABI Check. Hosted on **Osmocom Gitea**.
- [osmo_gsup](https://gitea.osmocom.org/erlang/osmo_gsup) - Erlang implementation of GSUP codec. Hosted on **Osmocom Gitea**.
- [mgw_nat](https://gitea.osmocom.org/erlang/mgw_nat) - Erlang MGW NAT/MASQ implementation. Hosted on **Osmocom Gitea**.
### OSS/BSS

- [Sigscale OCS](https://github.com/sigscale/ocs) `[2026-12]` - SigScale OCS includes a 3GPP AAA server function for authentication, authorization and accounting (AAA) of subscribers using DIAMETER or RADIUS protocols.
- [Bodastage CE](https://gitlab.com/bts-ce/bts-ce) `[2019-05]` - Boda Telecom Suite - Community Edition (BTS-CE) is an open source vendor-agnostic telecommunication network management platform. Hosted on **GitLab**.
- [CGRateS](https://github.com/cgrates/cgrates) `[2026-12]` - Real-time Charging System for Telecom & ISP environments. Cloud-ready micro-services with CDR mediation, LCR, fraud detection and multi-tenant support.
- [BillRun](https://github.com/BillRun/system) `[2026-12]` - Open source Telecom BSS: CDR mediation, real-time OCS, rating/charging (prepaid, postpaid, roaming, wholesale), and fraud detection.
- [SigScale CGF](https://github.com/sigscale/cgf) `[2025-08]` - 3GPP Charging Gateway Function (CGF) in Erlang. Part of the SigScale telecom stack.
- [SigScale HSS](https://github.com/sigscale/hss) `[2023-12]` - 3GPP Home Subscriber Server (HSS) in Erlang. Part of the SigScale telecom stack.
- [Kuwaiba](https://sourceforge.net/projects/kuwaiba/) - Enterprise-grade open source network inventory and CMDB for telecom. Supports 5G, GPON, SDH, MPLS topologies. Hosted on **SourceForge**.
- [Nokia OSSMediator](https://github.com/nokia/OSSMediator) `[2026-12]` - OSS Mediator for telecom network management. From Nokia.
- [free5gc cdrFileParser](https://github.com/free5gc/cdrFileParser) `[2025-05]` - TS 32.297 CDR file decoder CLI. From the free5GC project.
- [CDRTool](https://github.com/AGProjects/cdrtool) `[2026-05]` - CDR mediation and rating engine for Call Detail Records. From AG Projects.
- [OpenCDRRate](https://sourceforge.net/p/opencdrrate/home/Home/) - Scalable CDR rating, taxation and invoicing system for telecom/VoIP. Hosted on **SourceForge**.
- [jBilling](https://sourceforge.net/projects/jbilling/) - Open source enterprise billing system in Java with CDR mediation module for telecom. Hosted on **SourceForge**.


- [hepsub-voipmonitor](https://github.com/sipcapture/hepsub-voipmonitor) `[2026-10]` - HEP Pub-Sub Client for OSS Voipmonitor Sniffer.
- [rate-o-mat](https://github.com/sipwise/rate-o-mat) `[2026-11]` - Rating daemon for the NGCP.
- [open5gs-nms](https://github.com/paulmataruso/open5gs-nms) `[2026-12]` - Web-based network management UI for Open5GS.
- [ONAP](https://github.com/onap/oom) `[2026-12]` - Open Network Automation Platform from the Linux Foundation (Gerrit mirrors). OOM deploys ONAP on Kubernetes. Components: [so](https://github.com/onap/so) (service orchestrator), [sdc](https://github.com/onap/sdc) (service design).
- [TM Forum Open APIs](https://github.com/tmforum-apis/TMF620_ProductCatalog) `[2026-08]` - TM Forum Open API specifications under Apache 2.0, here the TMF620 Product Catalog API. Also: [TMF641 Service Order](https://github.com/tmforum-apis/TMF641_ServiceOrder), [JSON schemas](https://github.com/tmforum-rand/schemas).
- [ODA Canvas](https://github.com/tmforum-oda/oda-canvas) `[2026-12]` - TM Forum reference implementation of the Open Digital Architecture canvas. Runs ODA components on Kubernetes.
- [SigScale RIM](https://github.com/sigscale/rim) `[2024-06]` - Resource inventory management for service assurance (FM/PM), with TM Forum APIs.
- [CGrateS_UI](https://github.com/Omnitouch/CGrateS_UI) `[2026-11]` - React UI for CGRateS. From Omnitouch.
- [FreeRADIUS](https://github.com/FreeRADIUS/freeradius-server) `[2026-12]` - Multi-protocol AAA policy server. The most used open-source RADIUS server at ISPs and operators.
- [daloRADIUS](https://github.com/lirantal/daloradius) `[2026-12]` - RADIUS web management application for hotspots and ISP deployments, with user management, accounting and billing.
- [ToughRADIUS](https://github.com/talkincode/toughradius) `[2026-12]` - RADIUS server in Go for ISPs, enterprise networks and carriers.
- [RADIUSdesk](https://github.com/RADIUSdesk/rdcore) `[2026-10]` - Management system for FreeRADIUS, OpenWrt devices and mesh networks.
- [Ubilling](https://github.com/nightflyza/Ubilling) `[2026-12]` - Billing system for Internet service providers, with subscriber, equipment and payment management.
- [Freeside](https://github.com/freeside/Freeside) `[2024-07]` - Billing, trouble ticketing, network monitoring and provisioning for ISPs, WISPs and VoIP providers.
- [OpenWISP Controller](https://github.com/openwisp/openwisp-controller) `[2026-12]` - Network and Wi-Fi controller: provisioning, configuration management and firmware updates for OpenWrt devices.
- [OpenNMS](https://github.com/OpenNMS/opennms) `[2026-12]` - Network management platform with fault, performance and flow monitoring at carrier scale.
- [LibreNMS](https://github.com/librenms/librenms) `[2026-12]` - Community-based network monitoring system with SNMP auto-discovery and alerting.
- [FlowKit](https://github.com/Flowminder/FlowKit) `[2026-09]` - CDR analytics toolkit from Flowminder. Produces mobility and population indicators from operator data.
- [OpenLI](https://github.com/OpenLI-NZ/openli) `[2026-12]` - ETSI-compliant lawful intercept software for IP and VoIP traffic.
- [x2x3PduDissector](https://github.com/hyavari/x2x3PduDissector) `[2026-12]` - Wireshark Lua dissector for the X2/X3 lawful interception PDU format (ETSI TS 103 221-2).
- [radius-rs](https://github.com/moznion/radius-rs) `[2026-07]` - Async RADIUS server and client library for Rust.
- ⚠️ [keycloak-radius-plugin](https://github.com/vzakharchenko/keycloak-radius-plugin) `[2026-11]` - Runs a RADIUS server inside Keycloak SSO.
- [aaa4j-radius](https://github.com/aaa4j/aaa4j-radius) `[2026-08]` - Java library to build RADIUS clients and servers.
- [ISP-Mikrotik-Billing](https://github.com/CodePagol/ISP-Mikrotik-Billing) `[2026-11]` - ISP billing and network management for MikroTik RouterOS: customers, invoices, PPPoE and Hotspot provisioning.
- [trishul-ram](https://github.com/tosumitdhaka/trishul-ram) `[2026-12]` - Container-native Python daemon that moves and transforms telecom PM, FM and log data across protocols.
- [OpenRDX](https://github.com/ilinaya/OpenRDX) `[2025-11]` - Lightweight, extensible RADIUS server for AAA workflows.
- [openwisp-radius](https://github.com/openwisp/openwisp-radius) `[2026-12]` - Django administration interface and REST API for FreeRADIUS 3: captive portal authentication, WPA Enterprise (802.1X), Hotspot 2.0 / 802.11u and user import.
## Interconnect

### SBC, IMS

- [RTPproxy](https://github.com/sippy/rtpproxy) `[2026-12]` - High-performance RTP stream proxy, works with OpenSIPS, Kamailio, and Sippy B2BUA for VoIP/VoLTE media relay.
- [Freeswitch](https://freeswitch.org/confluence/display/FREESWITCH/Python_SBC) - Popular SIP stack that could be used as Session Border Controller (SBC)
- [IMS Clearwater](http://www.projectclearwater.org) - Clearwater is an open source implementation of IMS (the IP Multimedia Subsystem).
- [go-eventsocket](https://github.com/fiorix/go-eventsocket) `[2024-09]` - FreeSWITCH Event Socket library for the Go programming language.
- [mod_earshot](https://github.com/wiringai/mod_earshot) `[2026-11]` - FreeSWITCH module that streams live call audio to AI voice agents over WebSocket and plays their responses back into the call.
- [Asterisk](https://github.com/asterisk/asterisk) `[2026-12]` - The most widely deployed open-source PBX and telephony engine. SIP, PJSIP, WebRTC, conferencing, and IVR. Tooling: [asterisklint](https://github.com/ossobv/asterisklint) (configuration syntax checker), [IssabelPBX](https://github.com/IssabelFoundation/issabelPBX) (Asterisk configuration GUI from the Issabel project), [asterisk-config-gui](https://github.com/sami-fennich/asterisk-config-gui) (single-file web GUI to view, check and edit chan_pjsip configuration).
- [FreeSWITCH](https://github.com/signalwire/freeswitch) `[2026-12]` - Software-defined telecom stack: SIP softswitch, PBX, conferencing and media server, with the Event Socket for call control.
- [NSBC](https://github.com/nwaycn/nsbc) `[2026-12]` - SIP session border controller, B2BUA, PBX and proxy in one daemon. From Nway.
- [rustpbx](https://github.com/restsend/rustpbx) `[2026-12]` - A PBX written in Rust with SIP, WebRTC and AI voice-agent support.
- [Lampline](https://github.com/C4rohan/Lampline) `[2026-12]` - Self-hosted framework to build AI phone agents: test each change against an AI caller, then connect the agent to SIP.
- [ai-phone](https://github.com/oxnw/ai-phone) `[2026-11]` - SIP phone daemon for Apple Silicon that answers calls with local speech and language models.
- [web-sip-phone](https://github.com/rasonyang/web-sip-phone) `[2026-12]` - Chrome extension that keeps a SIP connection over WebRTC for browser call centres and CRM integrations.
- [dSIPRouter](https://github.com/dOpensource/dsiprouter) `[2026-12]` - Web UI on top of Kamailio for PBX hosting and SIP trunking services.
- [empbx](https://github.com/aks-tel/empbx) `[2026-09]` - Lightweight soft PBX based on baresip and libre.
- [PJSIP](https://github.com/pjsip/pjproject) `[2026-12]` - Free and open-source multimedia communication library implementing SIP, SDP, RTP, STUN, TURN, and ICE. Foundation for many VoIP/IMS clients.
- [Sipral](https://github.com/SIPRAL/sipral) `[2026-12]` - Memory-safe SIP client stack in Rust for softphones, with RTP audio.
- [HOMER](https://github.com/sipcapture/homer) `[2026-12]` - 100% Open-Source SIP/VoIP/RTC packet capture and monitoring platform. Essential for VoLTE/VoWiFi troubleshooting. Ecosystem: [homer-ui](https://github.com/sipcapture/homer-ui), Docker variants ([10](https://github.com/sipcapture/homer-docker), [7](https://github.com/sipcapture/homer7-docker), [5](https://github.com/sipcapture/homer5-docker)), [installer](https://github.com/sipcapture/homer-installer), [config](https://github.com/sipcapture/homer-config), [puppet](https://github.com/sipcapture/homer-puppet), [snmp bridge](https://github.com/sipcapture/homer-snmp), legacy viewers ([homer-view](https://github.com/sipcapture/homer-view), [react](https://github.com/sipcapture/homer-view-react)). HEP in C: [hep-c](https://github.com/sipcapture/hep-c).
- [Routr](https://github.com/fonoster/routr) `[2026-12]` - A programmable, cloud-native SIP server for building modern telephony systems.
- [rsipstack](https://github.com/restsend/rsipstack) `[2026-12]` - SIP stack in Rust for building SIP applications (UA, proxy, B2BUA).
- [ferrosip](https://github.com/RustedBytes/ferrosip) `[2026-12]` - Kamailio-style SIP proxy and registrar in Rust.
- [livekit/sip](https://github.com/livekit/sip) `[2026-12]` - SIP-to-WebRTC bridge for LiveKit, connecting PSTN/SIP trunks to WebRTC rooms.
- [webrtc-sip-gw](https://github.com/florian-h05/webrtc-sip-gw) `[2026-08]` - WebRTC-SIP gateway for AVM Fritz!Box, built on Kamailio and rtpengine.
- [flowcat](https://github.com/AreevAI/flowcat) `[2026-11]` - Self-hosted, native-Rust runtime for real-time voice agents over SIP/WebRTC.
- [VoiceBlender](https://github.com/VoiceBlender/voiceblender) `[2026-12]` - Programmable voice platform with SIP/WebRTC call control, multi-party mixing, recording, TTS/STT, and pluggable AI agents (ElevenLabs, VAPI, Pipecat, Deepgram), driven via REST API, webhooks, and a WebSocket event stream.
- [active-call](https://github.com/miuda-ai/active-call) `[2026-12]` - A SIP/WebRTC voice agent.
- [OpenSIPS](https://opensips.org/) - GPL multi-functional SIP server: proxy, registrar, load balancer, SBC, NAT traversal. Former OpenSER. [SourceForge (legacy)](https://sourceforge.net/projects/opensips/) / [GitHub](https://github.com/OpenSIPS/opensips). Community Edition platforms: [SBC CE](https://github.com/OpenSIPS/opensips-sbc-ce), [SoftSwitch CE](https://github.com/OpenSIPS/opensips-softswitch-ce) ([config](https://github.com/OpenSIPS/opensips-softswitch-ce-config)), [AI Voice Connector CE](https://github.com/OpenSIPS/opensips-ai-voice-connector-ce). Other: [opensips-js](https://github.com/OpenSIPS/opensips-js) (browser SIP), [opensips-ng](https://github.com/OpenSIPS/opensips-ng) (next-gen prototype).
- [P-KISS-SBC](https://github.com/mwolff44/pk-sbc) `[2026-10]` - Simple SIP/RTP session border controller built on Kamailio and RTPEngine.
- [Flexisip](https://github.com/BelledonneCommunications/flexisip) `[2026-12]` - SIP proxy server with push notification gateway, presence and conference servers; powers the linphone.org infrastructure. From Belledonne Communications. Component libraries: [ortp](https://github.com/BelledonneCommunications/ortp) (RTP stack), [belle-sip](https://github.com/BelledonneCommunications/belle-sip) (SIP stack), [bzrtp](https://github.com/BelledonneCommunications/bzrtp) (ZRTP key exchange).
- [MikoPBX](https://github.com/mikopbx/Core) `[2026-12]` - Free open-source PBX built on Asterisk 22 with a web UI, deployable as ISO, Docker, LXC or cloud image.
- [sng_freepbx_debian_install](https://github.com/FreePBX/sng_freepbx_debian_install) `[2025-09]` - Official FreePBX 17 installation script for Debian.
- [FS PBX](https://github.com/nemerald-voip/fspbx) `[2026-12]` - Multi-tenant PBX platform on FreeSWITCH with a modern web UI, fax, device provisioning and REST APIs.
- [gsm-sip-bridge](https://github.com/selvakn/gsm-sip-bridge) `[2026-12]` - GSM-to-SIP voice bridge in Rust routing calls from Quectel cellular modules to a SIP server.
- [OpenIMSs](https://github.com/VoicenterTeam/openimss) `[2023-10]` - Open source environment for real-life development of IMS-based 4G/5G/NR voice/video/data/RCS services. Extends docker_open5gs.
- [FusionPBX](https://www.fusionpbx.com/) - Multi-tenant PBX and voice switch for FreeSWITCH with IVR, call center, provisioning and more. [SourceForge](https://sourceforge.net/directory/pbx/).
- [AiPBX](https://github.com/mahirgul/AiPBX) `[2026-12]` - IP PBX and unified communications web portal for Asterisk 22, with a WebRTC softphone, call center, fax and AI plugins.
- [PhonixPBX](https://github.com/PhonixPBX/PhonixPBX) `[2026-12]` - Appliance PBX firmware on Alpine Linux and Asterisk 22. Successor of AskoziaPBX.
- [android-voice-sip-agent](https://github.com/sparkcyf/android-voice-sip-agent) `[2026-12]` - Turns an unrooted Android 11+ phone into a single-line cellular-to-SIP gateway that registers to your PBX.
- [CellBridge-mac](https://github.com/SheldonJoO/cellbridge-mac) `[2026-09]` - Turns a Mac with an EG25-G or QDC507 4G module into a SIP gateway for VoLTE calls and SMS.
- [DjangoPBX](https://codeberg.org/DjangoPBX/DjangoPBX) `[2026-02]` - Full-featured domain-based multi-tenant PBX driven by Django and FreeSWITCH with REST API, call center, and provisioning. Hosted on **Codeberg**.
- [Sofia-SIP](https://github.com/freeswitch/sofia-sip) `[2026-12]` - Open-source SIP User-Agent library (RFC3261 compliant) maintained by FreeSWITCH. Originally from Nokia Research Center.
- [OpalVOIP](https://sourceforge.net/projects/opalvoip/) - C++ multi-platform VoIP library supporting H.323, SIP, and IAX2. Used by Ekiga softphone. Hosted on **SourceForge**.
- [OpenSIPS IMS CE](https://github.com/OpenSIPS/opensips-ims-ce) `[2026-07]` - IMS CSCF (P-CSCF, I-CSCF, S-CSCF) compliant with 3GPP TS 124 228 for VoLTE. Docker-based, designed to work on top of Open5GS.
- [rtpengine](https://github.com/sipwise/rtpengine) `[2026-12]` - Kernel-assisted high-performance RTP/RTCP media proxy for Kamailio, OpenSIPS and other SIP proxies. Handles transcoding, recording, DTLS-SRTP. From Sipwise.
- [rtpflux](https://github.com/RustedBytes/rtpflux) `[2026-12]` - Media relay for SIP voice and video calls in Rust, controlled over rtpengine's ng protocol: RTP/RTCP, WebRTC (ICE, DTLS-SRTP), SRTP, transcoding and recording.
- [sipgo](https://github.com/emiago/sipgo) `[2026-12]` - SIP library for building fast SIP services in Go. Full RFC3261 stack with transport, transaction and dialog layers.
- [LibreSBC](https://github.com/hnimminh/libresbc) `[2026-10]` - Open source Session Border Controller built on FreeSWITCH. Multi-tenant, clustering, REST API, WebUI.
- [drachtio-server](https://github.com/drachtio/drachtio-server) `[2026-12]` - SIP call processing server controllable via Node.js. Companion [signaling resource framework](https://github.com/drachtio/drachtio-srf) and [FreeSWITCH media resource function](https://github.com/drachtio/drachtio-fsmrf) `[2026-06]`. Used for building telephony apps.
- [Sippy B2BUA](https://github.com/sippy/b2bua) `[2026-12]` - RFC3261-compliant SIP Back-to-Back User Agent in Python. Works with RTPproxy, OpenSIPS, Kamailio. Go port: [go-b2bua](https://github.com/sippy/go-b2bua).
- [Restcomm Media Server](https://github.com/RestComm/media-core) `[2024-01]` - Java media server for real-time communications. SIP-based conferencing, IVR, transcoding and announcements.
- [Kamailio IMS Config](https://github.com/herlesupreeth/Kamailio_IMS_Config) `[2024-06]` - Fixed Kamailio IMS configuration files for basic VoLTE calling. Companion to docker_open5gs.
- [DVRTC](https://github.com/EnableSecurity/DVRTC) `[2026-09]` - Damn Vulnerable Real-Time Communications: intentionally vulnerable VoIP/WebRTC platform for security training (SIP, RTP, TURN). From the SIPVicious team.
- [libsrtp](https://github.com/cisco/libsrtp) `[2026-12]` - Reference open-source SRTP/SRTCP library originally from Cisco, widely used in WebRTC, SIP and IMS media stacks.
- [FHoSS (maintained fork)](https://github.com/herlesupreeth/FHoSS) `[2023-08]` - Maintained fork of OpenIMSCore's FHoSS HSS with bug-fixes and added VoLTE/VoWiFi features.
- [aringo](https://github.com/cgrates/aringo) `[2026-03]` - Asterisk ARI connector in Go, maintained by the CGRateS team. Useful glue for integrating Asterisk with rating/CDR pipelines.
- [beswitched](https://codeberg.org/tychosoft/beswitched) `[2026-04]` - eXosip-based SIP key-system/softswitch by David Sugar (GNU Bayonne author) targeting residential and small-office deployments. C++20, AGPLv3. Hosted on **Codeberg**.
- [Fonoster](https://github.com/fonoster/fonoster) `[2026-12]` - Open-source alternative to Twilio: programmable voice/SMS APIs for building telephony applications. Monorepo for the Fonoster platform.
- [heplify](https://github.com/sipcapture/heplify) `[2026-12]` - Lightweight HEP capture agent for HOMER. Captures SIP/RTCP/RTP and forwards to a HEP collector for VoIP troubleshooting and monitoring.
- [heplify-server](https://github.com/sipcapture/heplify-server) `[2026-12]` - HEP capture server for HOMER. Receives, decodes and stores HEP-encapsulated SIP/RTC traffic. Companion to heplify.
- [hepsim](https://github.com/sipcapture/hepsim) `[2026-12]` - Simulates varying phone calls by sending HEP, for HOMER demos and statistics.
- [captagent](https://github.com/sipcapture/captagent) `[2026-12]` - 100% open-source packet capture agent for HEP/HOMER. C-based, supports SIP, RTCP, RTP, DNS and ISUP capture.
- [homer-app](https://github.com/sipcapture/homer-app) `[2026-12]` - HOMER 7 frontend and API server (Go). Web UI and REST API for the SIP/VoIP/RTC packet capture and monitoring stack.
- [opensips-cli](https://github.com/OpenSIPS/opensips-cli) `[2026-12]` - Official interactive CLI tool for controlling and monitoring OpenSIPS servers.
- [opensips-cp](https://github.com/OpenSIPS/opensips-cp) `[2026-12]` - Official OpenSIPS Web Control Panel for system and user provisioning, MI/statistics inspection and module configuration.
- [SIPssert](https://github.com/OpenSIPS/SIPssert) `[2026-12]` - Testing framework for complex VoIP setups, used to drive conformity tests of OpenSIPS scenarios. Companion repo: [sipssert-opensips-tests](https://github.com/OpenSIPS/sipssert-opensips-tests).
- [docker-opensips](https://github.com/OpenSIPS/docker-opensips) `[2026-09]` - Official Docker image repository for OpenSIPS.
- [opensips-mcp-server](https://github.com/OpenSIPS/opensips-mcp-server) `[2026-04]` - Model Context Protocol (MCP) server exposing OpenSIPS operations to LLM agents. Pair with [opensips-skills](https://github.com/VoicenterTeam/opensips-skills) for Claude Code.
- [opensips-skills](https://github.com/VoicenterTeam/opensips-skills) `[2026-07]` - Claude Code plugin providing two coordinated Agent Skills for working with OpenSIPS. Companion to opensips-mcp-server.
- [diago](https://github.com/emiago/diago) `[2026-12]` - VoIP framework in Go (built on sipgo) for building dialog-oriented telephony applications. Companion CLI: [gophone](https://github.com/emiago/gophone).
- [diagox](https://github.com/emiago/diagox) `[2026-07]` - Simple Ingress/Egress service for SIP/RTP/WebRTC built on diago. Useful as a lightweight SBC-style component.
- [voiptests](https://github.com/sippy/voiptests) `[2026-12]` - Meta-repository wiring up interop tests between latest OpenSIPS, Kamailio, Sippy B2BUA and rtpproxy.
- [libg722](https://github.com/sippy/libg722) `[2026-12]` - Maintained C implementation of the ITU-T G.722 wideband audio codec. Used by sippy/rtpproxy and other VoIP media stacks.
- [SentryPeerHQ](https://github.com/SentryPeer/SentryPeerHQ) `[2026-12]` - Web/SaaS frontend for [SentryPeer](https://github.com/SentryPeer/SentryPeer): VoIP fraud detection and threat intelligence dashboard for SIP networks.


- [paStash](https://github.com/sipcapture/paStash) `[2026-12]` - pastaʃ'ʃ = Spaghetti I/O Event Data Processing, Interpolation, Correlation and beyond :spaghetti:.
- [rtcagent](https://github.com/sipcapture/rtcagent) `[2026-12]` - RTCAgent is an eBPF powered HEP Agent for HOMER/HEPIC.
- [hep-wireshark](https://github.com/sipcapture/hep-wireshark) `[2026-10]` - HOMER HEP Wireshark Dissector.
- [wireshark/wireshark-containers](https://gitlab.com/wireshark/wireshark-containers) `[2026-12]` - Containers that focus on Wireshark. Hosted on **GitLab**.
- [hepagent.rs](https://github.com/sipcapture/hepagent.rs) `[2026-12]` - Next-Gen HEP Capture Agent in Rust.
- [onomondo-live](https://github.com/onomondo/onomondo-live) `[2026-10]` - Capture all traffic sent in and out of a device, from the Onomondo network.
- [hepfix.js](https://github.com/sipcapture/hepfix.js) `[2026-10]` - IPFIX Gateway for HEP & HOMER.
- [anon_pcap](https://github.com/wmnsk/anon_pcap) `[2024-10]` - Mini python script to replace specified value in PCAP(or any binary) file.
- [hepsub-apiban](https://github.com/sipcapture/hepsub-apiban) `[2026-10]` - HOMER/HEPSUB Integration for APIban.org.
- [UPSIPP](https://github.com/sipcapture/upsipp) `[2026-10]` - SIP endpoint monitor and status page powered entirely by GitHub Actions, Issues and Pages, with SIP probes executed by gossipper.
- [hepsub-cgrates](https://github.com/sipcapture/hepsub-cgrates) `[2026-10]` - HOMER HEPSub client example for CGRages.
- [statstrmr](https://github.com/sipcapture/statstrmr) `[2016-03]` - JSON-HEP Statistics Streamer for HOMER 5.x.
- [helm-charts](https://github.com/sipcapture/helm-charts) `[2026-10]` - HOMER helm charts.
- [homer10](https://github.com/fonoster/homer10) `[2025-06]` - Minimal Homer 10 Lab.
- [pcaputils](https://github.com/wmnsk/pcaputils) `[2017-11]` - Utilities to handle PCAP files, written in Go.
- [wireshark](https://gitea.osmocom.org/osmocom/wireshark) - wireshark.org protocol dissector with Osmocom additions. Hosted on **Osmocom Gitea**.
- [osmo-pcap](https://gitea.osmocom.org/osmocom/osmo-pcap) - Tools for distributed pcap recording (osmo-pcap-server, osmo-pcap-client). Hosted on **Osmocom Gitea**.
- [osmo-sysmon](https://gitea.osmocom.org/osmocom/osmo-sysmon) - Osmocom System Monitor. Hosted on **Osmocom Gitea**.
- [wireshark-mate](https://gitea.osmocom.org/osmocom/wireshark-mate) - wireshark MATE configuration for use with GSM/UMTS/LTE protocols. Hosted on **Osmocom Gitea**.
- [osmo-pcap-reiniger](https://gitea.osmocom.org/osmocom/osmo-pcap-reiniger) - tool for anonymization of (telecom) PCAP files. Hosted on **Osmocom Gitea**.

- [ZLMediaKit](https://github.com/ZLMediaKit/ZLMediaKit) `[2026-12]` - WebRTC/RTSP/RTMP/HTTP/HLS/HTTP-FLV/WebSocket-FLV/HTTP-TS/HTTP-fMP4/WebSocket-TS/WebSocket-fMP4/GB28181/SRT/STUN/TURN server and client framework based on C++11.
- [stunner](https://github.com/firefart/stunner) `[2026-12]` - Stunner is a tool to test and exploit STUN, TURN and TURN over TCP servers.
- [coturn](https://github.com/coturn/coturn) `[2026-12]` - Free open-source TURN and STUN server. The de-facto standard for NAT traversal in WebRTC and VoIP deployments.
- [pion/turn](https://github.com/pion/turn) `[2026-12]` - Go library for building TURN clients and servers, from the Pion WebRTC project.
- [pion/stun](https://github.com/pion/stun) `[2026-12]` - Go implementation of STUN (RFC 5389/8489). Companion library to pion/turn.
- [pion/webrtc](https://github.com/pion/webrtc) `[2026-12]` - Pure Go implementation of the WebRTC API. Core protocol libraries: [ice](https://github.com/pion/ice), [rtp](https://github.com/pion/rtp), [rtcp](https://github.com/pion/rtcp), [srtp](https://github.com/pion/srtp), [sctp](https://github.com/pion/sctp), [datachannel](https://github.com/pion/datachannel), [interceptor](https://github.com/pion/interceptor).
- [STUNTMAN](https://github.com/jselbie/stunserver) `[2026-05]` - Open-source STUN server and client implementing RFC 5389 with RFC 5769 test vectors.
- [always-online-stun](https://github.com/pradt2/always-online-stun) `[2026-12]` - Curated list of publicly available STUN servers, validated and refreshed every hour.
- [turn-rs](https://github.com/mycrl/turn-rs) `[2026-12]` - Pure Rust TURN server with high performance and low resource consumption.
- [processone/stun](https://github.com/processone/stun) `[2026-08]` - STUN and TURN library for Erlang/Elixir. Core library powering eturnal.
- [eturnal](https://github.com/processone/eturnal) `[2026-10]` - STUN / TURN standalone server.
- [violet](https://github.com/paullouisageneau/violet) `[2025-06]` - Lightweight STUN/TURN server.
- [restund](https://github.com/baresip/restund) `[2026-07]` - Modular STUN/TURN server from the baresip project.
- [stuncheck](https://github.com/Pepelux/stuncheck) `[2025-12]` - Set of tools to audit and exploit STUN/TURN servers.
- ⚠️ [coturn-chart](https://github.com/small-hack/coturn-chart) `[2026-06]` - Coturn Helm Chart to provide a STUN/TURN Server on Kubernetes.
- [videowhisper-webrtc](https://github.com/videowhisper/videowhisper-webrtc) `[2026-12]` - Free open source WebRTC signaling server: peer to peer WebRTC live streaming, handles multiple channels (streams) and viewers per channel, support for STUN/TURN (tested with Coturn), accounts and resource limitation plans. Includes support for commercial modules with extra features (RTMP/HLS).
- [certman](https://github.com/FreePBX/certman) `[2026-10]` - Module of FreePBX (Certificate Manager) :: Certificate Manager for Asterisk. Used for TLS, DTLS connection (think WebRTC and secure traffic).
- [openfire-pionturn-plugin](https://github.com/igniterealtime/openfire-pionturn-plugin) `[2025-12]` - This plugin provides a TURN/STUN Server for Openfire.
- [pion](https://github.com/pion/pion) `[2026-04]` - A monorepo housing Pion's open-source *in-progress* applications: Ion, a Pion-based SFU, and Tion, a TURN/STUN server, both built as open-source, aiming to be batteries included and production-ready.
- [ansible-role-coturn](https://github.com/wazo-platform/ansible-role-coturn) `[2026-11]` - Setup coturn TURN/STUN server.
- [coturn-secure-config](https://github.com/EnableSecurity/coturn-secure-config) `[2026-09]` - Secure configuration templates for coturn TURN server with Docker test environment.
- ⚠️ [~~docker-eturnal~~](https://github.com/tiredofit/docker-eturnal) `[2025-05]` - Dockerized STUN/TURN server.
- [webrtc-test](https://github.com/RestComm/webrtc-test) `[2018-05]` - Framework for functional and Load Testing of WebRTC.
- [webrtcomm](https://github.com/RestComm/webrtcomm) `[2018-06]` - WebRTCComm is a simple high level JavaScript WebRTC framework for Web Developers to add Real Time Communications and IM Capabilities to any website.
- [olympus](https://github.com/RestComm/olympus) `[2022-11]` - RestComm WebRTC Application.
- [restcomm-web-sdk](https://github.com/RestComm/restcomm-web-sdk) `[2018-12]` - RestComm WebRTC JavaScript SDK.

- [mediamtx](https://github.com/bluenviron/mediamtx) `[2026-12]` - Ready-to-use SRT / WebRTC / RTSP / RTMP / LL-HLS / MPEG-TS / RTP media server and media proxy that allows to read, publish, proxy, record and playback video and audio streams.
- [media-server](https://github.com/ireader/media-server) `[2026-12]` - C library implementing RTSP/RTP/RTMP/HLS/MPEG-TS/DASH/MP4 for building streaming media servers.
- [Jitsi Videobridge](https://github.com/jitsi/jitsi-videobridge) `[2026-12]` - WebRTC-compatible SFU video router powering Jitsi Meet, scaling to hundreds of conferences per server.
- [kraken](https://github.com/MixinNetwork/kraken) `[2026-12]` - High-performance WebRTC audio SFU in pure Go.
- [Live777](https://github.com/binbat/live777) `[2026-12]` - Simple, high-performance edge WebRTC SFU in Rust supporting WHIP/WHEP.
- [ejabberd](https://github.com/processone/ejabberd) `[2026-12]` - Robust, Ubiquitous and Massively Scalable Messaging Platform (XMPP, MQTT, SIP Server).
- [kamailio](https://github.com/kamailio/kamailio) `[2026-12]` - Kamailio - The Open Source SIP Server for large VoIP and real-time communication platforms, focusing on flexibility, security and scalability.
- [jigasi](https://github.com/jitsi/jigasi) `[2026-12]` - Jigasi: a server-side application acting as a gateway to Jitsi Meet conferences. Currently allows regular SIP clients to join meetings and provides transcription capabilities.
- [atm0s-media-server](https://github.com/8xFF/atm0s-media-server) `[2026-12]` - Decentralized, Global-Scale Media Server written in Rust (WebRTC/Whip/Whep/Rtmp/Sip).
- [jsip](https://github.com/usnistgov/jsip) `[2024-07]` - JSIP: Java SIP specification Reference Implementation (moved from java.net).
- [sylkserver](https://github.com/AGProjects/sylkserver) `[2026-12]` - SIP/XMPP/WebRTC Application Server.
- [mediaproxy](https://github.com/AGProjects/mediaproxy) `[2026-12]` - SIP media relay for RTP/RTCP and UDP streams, designed to work with OpenSIPS and Kamailio.
- [python3-sipsimple](https://github.com/AGProjects/python3-sipsimple) `[2026-12]` - SIP SIMPLE SDK in Python: full SIP stack with audio, video, messaging, presence and file transfer. From AG Projects.
- [blink-qt](https://github.com/AGProjects/blink-qt) `[2026-11]` - Blink SIP client for desktop (Qt), built on the SIP SIMPLE SDK. From AG Projects.
- [sylk-webrtc](https://github.com/AGProjects/sylk-webrtc) `[2026-12]` - WebRTC client for SylkServer, supporting audio/video calls and conferencing. From AG Projects. Mobile client: [sylk-mobile](https://github.com/AGProjects/sylk-mobile) `[2026-07]`.
- [OpenXCAP](https://github.com/AGProjects/openxcap) `[2026-07]` - Fully featured XCAP server (RFC 4825) for presence and resource-list management. From AG Projects.
- [MSRPRelay](https://github.com/AGProjects/msrprelay) `[2026-07]` - MSRP relay (RFC 4976) for NAT traversal of MSRP sessions. From AG Projects.
- [custompbx](https://github.com/custompbx/custompbx) `[2026-12]` - API server and Web GUI for FreeSWITCH written in Go and Angular.
- [mod_audio_stream](https://github.com/amigniter/mod_audio_stream) `[2026-12]` - FreeSWITCH module to stream audio to websocket and receive response.
- [SEMS](https://github.com/sipwise/sems) `[2026-12]` - SIP Express Media Server: fast, flexible SIP application/media server for IVR, conferencing, B2BUA scenarios. Maintained by Sipwise.
- [mod_bcg729](https://github.com/xadhoom/mod_bcg729) `[2025-07]` - FreeSWITCH G.729 module using the opensource bcg729 implementation by Belledonne Communications.
- [sipgrep](https://github.com/sipcapture/sipgrep) `[2026-12]` - SIPGREP: Display and Troubleshoot SIP signaling over IP networks in console.
- [kamailioexamples](https://github.com/altanai/kamailioexamples) `[2026-09]` - VoIP architectures and use cases involving Kamailio SIP Server and its modules includes RTPEngine.
- [sipgox](https://github.com/emiago/sipgox) `[2025-01]` - Extra libs for sipgo.
- [kamailio](https://github.com/sipwise/kamailio) `[2026-11]` - Kamailio SIP Proxy with Sipwise patches.
- [call-api](https://github.com/OpenSIPS/call-api) `[2026-09]` - Call API is a front-end layer for managing advanced SIP call flows. It listens for WebSocket connections and talks JSON-RPC 2.0 over them.
- [rtp_cluster](https://github.com/sippy/rtp_cluster) `[2024-05]` - RTP Cluster is a front-end for multiple RTPproxies.
- [mod_whisper](https://github.com/cyrenity/mod_whisper) `[2025-06]` - A FreeSWITCH module to interface to your speech recognition server over websocket.
- [asterisk-consul-module](https://github.com/sboily/asterisk-consul-module) `[2025-12]` - Register Asterisk on consul.
- [esip](https://github.com/processone/esip) `[2026-09]` - ProcessOne SIP server component in Erlang.
- [rtpbreakr](https://github.com/sipcapture/rtpbreakr) `[2022-03]` - RTP Audio Juicer.
- [kamailio-tests](https://github.com/kamailio/kamailio-tests) `[2026-12]` - Test Units For Kamailio SIP Server.
- [mod_openai_asr](https://github.com/aks-tel/mod_openai_asr) `[2026-08]` - Freeswitch Speech-To-Text module.
- [mod_whisper_asr](https://github.com/aks-tel/mod_whisper_asr) `[2025-01]` - FreeSWITCH ASR module using OpenAI Whisper for speech recognition.
- [mod_udptun](https://github.com/aks-tel/mod_udptun) `[2026-07]` - FreeSWITCH helper module for cloning and tunnelling RTP/UDP traffic.
- [mod_xconf](https://github.com/aks-tel/mod_xconf) `[2026-07]` - Simple high-performance conference module for FreeSWITCH.
- [mod_funasr](https://github.com/zhoutuan/mod_funasr) `[2025-06]` - FreeSWITCH ASR module fork from mod_audio_stream， use FunASR online cpu version.
- [siremis](https://github.com/asipto/siremis) `[2026-08]` - SIREMIS - Kamailio SIP Server Records Management Interface System.
- [puppet-asterisk](https://github.com/lelutin/puppet-asterisk) `[2026-12]` - Asterisk puppet module.
- [hepgen.js](https://github.com/sipcapture/hepgen.js) `[2026-10]` - Barebone HEP Generator for SIP-less Devs.
- [MyIP](https://github.com/folkertvanheusden/MyIP) `[2026-11]` - IPv4 / IPv6 stack (with http-, vnc-, sip-, snmp-, mqtt- and ntp server) which runs in userspace on linux, written in c++.
- [go-rtp_cluster](https://github.com/sippy/go-rtp_cluster) `[2025-01]` - GoLang version of the rtp_cluster.
- [sipsettings](https://github.com/FreePBX/sipsettings) `[2026-12]` - Module of FreePBX (Asterisk SIP Settings) :: Use to configure Various Asterisk SIP Settings in the General section of sip.conf. Also includes an auto-configuration tool to determine NAT settings. The module assumes Asterisk version 1.4 or higher. Some settings may not exist in Asterisk 1.2 and will be ignored by Asterisk.
- [mod_openai_tts](https://github.com/aks-tel/mod_openai_tts) `[2026-08]` - Freeswitch Speech-To-Text module.
- [HEPjack.js](https://github.com/sipcapture/HEPjack.js) `[2026-12]` - Elegantly Sniff Forward-Secrecy TLS/SIP to HEP at the source using Frida.
- [freeswitch_module_golang_sample](https://github.com/iuridiniz/freeswitch_module_golang_sample) `[2026-11]` - Sample module for FreeSWITCH using golang.
- [libHappy](https://github.com/folkertvanheusden/libHappy) `[2026-04]` - libHappy is a library with which you can interface an audio source/sink to a SIP server. It should be as easy to use as possible.
- [streamcore-server](https://github.com/streamcoreai/streamcore-server) `[2026-12]` - Open-source realtime voice agent server in Go with WebRTC (WHIP), barge-in, streaming STT/LLM/TTS pipelines, plugin system, multi-language SDKs, SIP telephony, ESP32 support & fully local mode.
- [asterisk-cli](https://github.com/FreePBX/asterisk-cli) `[2026-09]` - Module of FreePBX (Asterisk CLI) :: Provides an interface allowing you to run a command as if it was typed into Asterisk CLI.
- [Asterisk-eSpeak](https://github.com/zaf/Asterisk-eSpeak) `[2026-09]` - Asterisk dialplan application for eSpeak text-to-speech. Companion [Asterisk-Flite](https://github.com/zaf/Asterisk-Flite) provides the same for Flite TTS.
- [ansible-opensips](https://github.com/OpenSIPS/ansible-opensips) `[2026-10]` - Ansible role for installing OpenSIPS.
- [go-rtpengine](https://github.com/SilvaMendes/go-rtpengine) `[2025-10]` - The go-rtpengine project by Samuel da Silva Mendes is a Go-based client library designed to interact with the NGCP RTPengine, a high-performance proxy for RTP streams commonly used in VoIP and SIP environments.
- [docker-opensips-cp-all-tools](https://github.com/OpenSIPS/docker-opensips-cp-all-tools) `[2026-07]` - Docker Compose recipe with all OpenSIPS CP tools.
- [asterisk-ajam](https://github.com/staskobzar/asterisk-ajam) `[2026-04]` - Ruby module for interacting with Asterisk management interface (AMI) through HTTP.
- [mod_quickjs](https://github.com/aks-tel/mod_quickjs) `[2026-11]` - Alternative javascript module for Freeswitch.
- [mod_audio_fork](https://github.com/W1ck3dZA/mod_audio_fork) `[2026-11]` - Freeswitch Module For Streaming Audio Over Websockets.
- [SetAPN](https://github.com/herlesupreeth/SetAPN) `[2026-08]` - App to set Internet and IMS APN and force usage of IPv4 over IPv4v6.
- [mod_google_asr](https://github.com/aks-tel/mod_google_asr) `[2026-08]` - Freeswitch Speech-to-Text module.
- [mod_piper_tts](https://github.com/aks-tel/mod_piper_tts) `[2026-03]` - Freeswitch Text-to-Speech module.
- [mod_google_tts](https://github.com/aks-tel/mod_google_tts) `[2026-08]` - Freeswitch Text-To-Speech module.
- [ejabberd](https://codeberg.org/holger/ejabberd) - XMPP/MQTT/SIP server. Hosted on **Codeberg**.
- [freeswitch-modules-libs](https://github.com/lonelyxmas/freeswitch-modules-libs) `[2025-06]` - dependency modules and libs for easycallcenter365.
- [webrtc_phone](https://github.com/sippy/webrtc_phone) `[2025-05]` - WebRTC -> SIP phone built using Sippy B2BUA and Sippy RTPProxy.
- [elecirc](https://github.com/sippy/elecirc) `[2023-07]` - SIP-Pecker: Bot to Monitor and Report Status and Availability of SIP Endpoints.
- [SentryPeer-FreePBX-Module](https://github.com/SentryPeer/SentryPeer-FreePBX-Module) `[2023-05]` - This module queries the SentryPeer Phone Number API when making outbound calls from your FreePBX system to help prevent VoIP cyberattacks, fraudulent VoIP phone calls (toll fraud) and improve cybersecurity by detecting early stage reconnaissance attempts.
- [kamailio-exec-module-examples](https://github.com/EnableSecurity/kamailio-exec-module-examples) `[2023-01]` - Examples referenced from https://www.rtcsec.com/article/kamailio-exec-module-considered-harmful.
- [sbc-rtpengine-sidecar](https://github.com/jambonz/sbc-rtpengine-sidecar) `[2026-12]` - publishes rtp engine status to sbc sip servers.
- [xphone-rust](https://github.com/x-phone/xphone-rust) `[2026-08]` - Rust library for SIP calling and RTP media — register with a trunk or accept calls as a SIP server. Decoded PCM audio via crossbeam channels.
- [mod_openai_realtime](https://github.com/VoiSmart/mod_openai_realtime) `[2026-12]` - FreeSWITCH module to stream audio to OpenAI real-time API with playback via websocket.
- [python-opensips](https://github.com/OpenSIPS/python-opensips) `[2026-11]` - Python module used to communicate with OpenSIPS.
- [app_tdd](https://github.com/dgorski/app_tdd) `[2025-07]` - TDD Module for Asterisk.
- [Sippy_Recorder](https://github.com/sippy/Sippy_Recorder) `[2025-05]` - Example SIP Recorder Server (RFC 7866) build on top of Sippy Python SIP Stack/UA and RTPProxy.
- [ansible-opensips-cp](https://github.com/OpenSIPS/ansible-opensips-cp) `[2026-09]` - Ansible role for installing OpenSIPS CP.
- [arimanager](https://github.com/FreePBX/arimanager) `[2026-08]` - Module of FreePBX (Asterisk REST Interface Users) :: Asterisk 12 introduces the Asterisk REST Interface (ARI), a set of RESTful API's for building Asterisk based applications. This module provides the ability to add and remove ARI users.
- ⚠️ [~~wsip~~](https://github.com/emiago/wsip) `[2024-03]` - Wiresip is GO SIP library for easy building SIP stateful proxies.
- [sip_test_data](https://github.com/sippy/sip_test_data) `[2014-10]` - Some real-world looking test data and python code to use it.
- [xphone-go](https://github.com/x-phone/xphone-go) `[2026-08]` - Go library for SIP calling and RTP media — register with a trunk or accept calls as a SIP server. Decoded PCM audio via Go channels.
- [AREDN-Phonebook](https://github.com/swissdigitalnet/AREDN-Phonebook) `[2026-09]` - Lightweight SIP server and phonebook distribution for AREDN networks.
- [avr-asterisk](https://github.com/agentvoiceresponse/avr-asterisk) `[2026-01]` - This is a lightweight Asterisk Docker image optimized for VoIP applications. The image is based on Ubuntu 22.04 and includes only essential modules and features.
- [opensips2019_tutorial](https://github.com/sippy/opensips2019_tutorial) `[2019-05]` - Scrips and configuration files related to the "Advanced RTP media handling using OpenSIPS and RTPProxy: distributed media processing, stream injection, call recording & lawful intercept" tutorial.
- [asterisk-phonebook](https://codeberg.org/post-factum/asterisk-phonebook) - Simple and stupid MySQL-based Asterisk phonebook with PHP-based Web-interface. Hosted on **Codeberg**.
- [asterisk-cpp](https://codeberg.org/augcampos/asterisk-cpp) - The free C++ library for Asterisk PBX integration. (asterisk-java port). Hosted on **Codeberg**.
- [doubango](https://gitea.osmocom.org/ims-volte-vowifi/doubango) - Fork of the doubango IMS client library, upstream at https://github.com/DoubangoTelecom/doubango. Hosted on **Osmocom Gitea**.
- [asterisk-soa-demo](https://codeberg.org/OlafRadicke/asterisk-soa-demo) - Hosted on **Codeberg**.
- [docker-asterisk](https://codeberg.org/m00walker32/docker-asterisk) - Implementacion minima de asterisk en docker. Hosted on **Codeberg**.
- [denwasei](https://codeberg.org/tychosoft/denwasei) - Generic SIP utilities, agents, and command line tools in the spirit of telephony. Hosted on **Codeberg**.
- [minirtp](https://codeberg.org/tychosoft/minirtp) - Small pure C rtp packet builder. Hosted on **Codeberg**.
- [freeswitch-rpm-packaging](https://codeberg.org/timando/freeswitch-rpm-packaging) - Hosted on **Codeberg**.
- [familiar](https://codeberg.org/tychosoft/familiar) - A DECT-like tiny phone system using the sip protocol for purely local devices/. Hosted on **Codeberg**.
- [FreePBX17-Podman-Quadlets](https://codeberg.org/Spoljarevic/FreePBX17-Podman-Quadlets) - FreePBX17 deployed rootless via systemd using Podman Quadlets. Hosted on **Codeberg**.
- [djangopbx-install](https://codeberg.org/DjangoPBX/djangopbx-install) - DjangoPBX - Installer for an example PBX system driven by Django and FreeSwitch. Hosted on **Codeberg**.
- [bash-asterisk-room-close](https://codeberg.org/pkgstore/bash-asterisk-room-close) - Hosted on **Codeberg**.
- [ESP32-SIP](https://codeberg.org/RevK/ESP32-SIP) - Simple SIP client. Hosted on **Codeberg**.
- [pbx](https://codeberg.org/eja/pbx) - A powerful and versatile AI-powered PBX for Asterisk, WhatsApp, Telegram, with text and audio support, built on Tibula. Hosted on **Codeberg**.
- [spycraft](https://codeberg.org/tychosoft/spycraft) - SIP call analysis thru packet inspection. Hosted on **Codeberg**.
- [BCh_SIP_wro](https://codeberg.org/Bartek-Tester/BCh_SIP_wro) - Hosted on **Codeberg**.
- [asterisk-config](https://codeberg.org/mpmc/asterisk-config) - Asterisk configuration with a focus on UK usage. Hosted on **Codeberg**.
- [asterisk-rooms](https://codeberg.org/pkgstore/asterisk-rooms) - Hosted on **Codeberg**.
- [asterisk-chan-quectel](https://codeberg.org/mpmc/asterisk-chan-quectel) - Asterisk channel driver for Quectel and SimCOM modules. Hosted on **Codeberg**.
- [freeswitch-container](https://codeberg.org/thefinn93/freeswitch-container) - Hosted on **Codeberg**.
- [feditel-astconf](https://codeberg.org/winter/feditel-astconf) - default asterisk config for a feditel server. Hosted on **Codeberg**.
- [ansible-prototype](https://gitea.osmocom.org/ims-volte-vowifi/ansible-prototype) - Hosted on **Osmocom Gitea**.
- [SWu-IKEv2](https://gitea.osmocom.org/ims-volte-vowifi/SWu-IKEv2) - A IPsec/ikev2 client written in python for VoWifi testing. Upstream: https://github.com/fasferraz/SWu-IKEv2. Hosted on **Osmocom Gitea**.
- [asterisk-conf](https://codeberg.org/ol-telecom/asterisk-conf) - Hosted on **Codeberg**.
- [Restcomm-Connect](https://github.com/RestComm/Restcomm-Connect) `[2023-04]` - The Open Source Cloud Communications Platform.
- [sip-servlets](https://github.com/RestComm/sip-servlets) `[2024-01]` - Leading SIP - IMS - WebRTC Application Server.
- [jain-sip](https://github.com/RestComm/jain-sip) `[2024-01]` - Disclaimer: This repository is a git-svn mirror of the project found at http://java.net/projects/jsip whose original repository is developed collaboratively by the Advanced Networking Technologies Division at the National Institute of Standards and Technology (NIST) - an agency of the United States Department of Commerce and by a community of in...
- [restcomm-android-sdk](https://github.com/RestComm/restcomm-android-sdk) `[2020-02]` - Android Mobile SDK to easily integrate communication features (WebRTC, messaging, presence, voice, video, screensharing) based on RestComm into native Mobile Applications.
- [sipunit](https://github.com/RestComm/sipunit) `[2023-04]` - Contains SipUnit SIP Testing framework.
- [jain-sip.ext](https://github.com/RestComm/jain-sip.ext) `[2024-01]` - JAIN-SIP-Ext provides extensions done by TeleStax, Inc. for some features that are not supported by the main jain sip stack, like DNS Support (RFC3263).
- [jain-sip.ha](https://github.com/RestComm/jain-sip.ha) `[2024-01]` - JAIN-SIP-HA : Provides extensions done by TeleStax for high availability and fault tolerance through replication of various states of the stack. It supports Call Established Failover or Early Dialog Failover.
- [tas](https://github.com/RestComm/tas) `[2018-05]` - VoLTE & VoWifi Telephony Application Server.
- [sip-presence-service](https://github.com/RestComm/sip-presence-service) `[2018-05]` - Mirror of http://code.google.com/p/sip-presence-service/.
- [jain-sip.docs](https://github.com/RestComm/jain-sip.docs) `[2018-05]` - Documentation for https://github.com/RestComm/jain-sip.
- [jain-slee.sip](https://github.com/RestComm/jain-slee.sip) `[2024-01]` - JAIN SLEE SIP Resource Adaptor Repository.
- [ngrep-sip](https://github.com/sipwise/ngrep-sip) `[2026-10]` - capture SIP flow based on ngrep command.
- [kamailio-config-tests](https://github.com/sipwise/kamailio-config-tests) `[2026-12]` - Kamailio configuration tests.
- [osmo-mgw](https://gitea.osmocom.org/cellular-infrastructure/osmo-mgw) - Osmocom Media Gateway (RTP proxy and RTP/E1 gateway). Hosted on **Osmocom Gitea**.
- [eventsocket](https://github.com/fiorix/eventsocket) `[2015-06]` - Twisted protocol for the FreeSWITCH's Event Socket
- [sipbench](https://github.com/novartc/sipbench) `[2026-07]` - High-performance SIP stress testing tool based on eBPF/XDP
- [cipbx](https://github.com/arthur-s/cipbx) `[2025-09]` - cipbx — a minimalistic VoIP call testing tool implementing a simple echo server in Go using diago
- [astmanproxy](https://codeberg.org/augcampos/astmanproxy) - Asterisk Manager Proxy. Hosted on **Codeberg**.
- Additional FreePBX sub-projects: [cdr](https://github.com/FreePBX/cdr), [cxpanel](https://github.com/FreePBX/cxpanel), [paging](https://github.com/FreePBX/paging), [userman](https://github.com/FreePBX/userman), [logfiles](https://github.com/FreePBX/logfiles), [xmpp](https://github.com/FreePBX/xmpp), [manager](https://github.com/FreePBX/manager), [restart](https://github.com/FreePBX/restart), +2 more
- Additional sipcapture sub-projects: [HEP](https://github.com/sipcapture/HEP), [HEPop](https://github.com/sipcapture/HEPop), [awesome-hep](https://github.com/sipcapture/awesome-hep), [hepipe.js](https://github.com/sipcapture/hepipe.js), [hepipe](https://github.com/sipcapture/hepipe), [hep-js](https://github.com/sipcapture/hep-js), [captagent-js](https://github.com/sipcapture/captagent-js), +15 more
- [baresip](https://github.com/baresip/baresip) `[2026-12]` - Modular SIP User-Agent library with audio/video, RTP, and ICE support. Built on [libre](https://github.com/baresip/re).
- [baresip-studio](https://github.com/juha-h/baresip-studio) `[2026-12]` - Android SIP client built on the baresip library.
- [SIP.js](https://github.com/onsip/SIP.js) `[2026-06]` - Simple and powerful JavaScript SIP signaling library for the browser (WebRTC).
- [sipsorcery](https://github.com/sipsorcery-org/sipsorcery) `[2026-12]` - WebRTC, SIP and VoIP library for C# and .NET, designed for real-time communications.
- [sipexer](https://github.com/miconda/sipexer) `[2026-11]` - Modern and flexible SIP/VoIP CLI tool. From the Kamailio author.
- [siproxd](https://github.com/hb9xar/siproxd) `[2026-12]` - SIP proxy/masquerading daemon for NAT traversal, long-running project.
- [secsipidx](https://github.com/asipto/secsipidx) `[2026-11]` - Secure SIP Identity Extensions (IETF STIR/SHAKEN) CLI and REST API tool.
- [siphon](https://github.com/siphon-project/siphon-sip) `[2026-12]` - High-performance SIP proxy, B2BUA, and IMS platform with Python scripting.
- [FSClient](https://github.com/mitchcapper/FSClient) `[2026-03]` - Full Windows softphone built on FreeSWITCH.
- [Linphone](https://github.com/BelledonneCommunications/linphone-desktop) `[2026-12]` - Free SIP/VoIP video softphone from Belledonne Communications. GitHub mirrors of the linphone.org GitLab: [Android](https://github.com/BelledonneCommunications/linphone-android), [iOS](https://github.com/BelledonneCommunications/linphone-iphone).
- [esphome-intercom](https://github.com/n-IA-hane/esphome-intercom) `[2026-12]` - VoIP/SIP stack for ESPHome and Home Assistant: local SIP phones, softphone, and intercom support on ESP32 hardware.
- [freeswitch_exporter](https://github.com/mroject/freeswitch_exporter) `[2026-07]` - Prometheus exporter for FreeSWITCH.
- [kamailio_exporter](https://github.com/florentchauveau/kamailio_exporter) `[2026-12]` - Prometheus exporter for the Kamailio SIP server.
- [mod_telegram](https://github.com/kvishnivetsky/mod_telegram) `[2026-05]` - FreeSWITCH module for integration with the Telegram network.
- [callcontrol](https://github.com/AGProjects/callcontrol) `[2025-06]` - Call Control Application for OpenSIPS. From AG Projects.
- [dart-sip-ua](https://github.com/flutter-webrtc/dart-sip-ua) `[2026-10]` - SIP user-agent stack in Dart for Flutter apps.
- [mjSIP](https://github.com/haumacher/mjSIP) `[2026-08]` - Complete Java-based SIP stack implementation.
- [siphon-rs](https://github.com/thevoiceguy/siphon-rs) `[2026-12]` - RFC 3261 SIP stack in Rust, pre-1.0, tested against live carrier trunks.
- [esphome-voip-stack](https://github.com/n-IA-hane/esphome-voip-stack) `[2026-12]` - ESPHome SIP/SDP/RTP VoIP endpoint component for ESP32 devices.
- [blink-cocoa](https://github.com/AGProjects/blink-cocoa) `[2026-11]` - Blink SIP client for macOS, built on the SIP SIMPLE SDK. From AG Projects.
- [ICTFAX](https://github.com/ictinnovations/ictfax) `[2026-12]` - Open-source fax server for inbound and outbound faxing over T.38 and G.711.
- [GOfax.IP](https://github.com/gonicus/gofaxip) `[2026-11]` - T.38 fax-over-IP backend for HylaFAX using FreeSWITCH.
- [sipx](https://github.com/codewandler/sipx) `[2026-10]` - Sans-IO SIP stack in Rust with transport, user agent, and call management abstractions.
- [sipclients3](https://github.com/AGProjects/sipclients3) `[2026-12]` - Command-line SIP clients based on SIP SIMPLE SDK. From AG Projects.
- [sylk-suite](https://github.com/AGProjects/sylk-suite) `[2026-12]` - Self-hosted SIP and WebRTC multimedia conference server suite. From AG Projects.
- ⚠️ [baresip-node](https://github.com/Siperb/baresip-node) `[2025-10]` - Node.js native addon embedding the Baresip SIP stack for VoIP application development.
- [mod_hamradio](https://github.com/PripyatAutomations/mod_hamradio) `[2026-06]` - FreeSWITCH module interfacing amateur radio transceivers via sound cards and GPIO.
- [ewsd-tools](https://gitea.osmocom.org/jolly/ewsd-tools) - Tools for managing Siemens EWSD switches, including a terminal for the OMT serial port. Hosted on **Osmocom Gitea**.
- [sip-rs](https://codeberg.org/metamuffin/sip-rs) - Rust SIP protocol stack. Hosted on **Codeberg**.
- [openwrt/telephony](https://github.com/openwrt/telephony) `[2026-11]` - OpenWrt telephony packages feed: Asterisk, FreeSWITCH, Kamailio, baresip and related packages for routers.
- [jambonz-feature-server](https://github.com/jambonz/jambonz-feature-server) `[2026-12]` - Core telephony feature server of the jambonz open-source CPaaS platform (SIP, WebRTC, speech APIs). Outbound SBC: [sbc-outbound](https://github.com/jambonz/sbc-outbound).
- [siprec](https://github.com/loreste/siprec) `[2026-11]` - SIPREC Session Recording Server (SRS) in Go, RFC 7865/7866 compliant.
- [siphon-ai](https://github.com/thevoiceguy/siphon-ai) `[2026-11]` - Real-time SIP-to-WebSocket media bridge in Rust that streams live call audio to a WebSocket server.
- [freesbc](https://github.com/rasonyang/freesbc) `[2026-12]` - All-in-one SIP Session Border Controller in pure Go: one static binary, one YAML file.
- [gosip](https://github.com/go-av/gosip) `[2026-02]` - SIP stack in Go.
- [elixip](https://github.com/neutrino38/elixip) `[2026-12]` - Distributed SIP application server written in Elixir.
- [uvgRTP](https://github.com/ultravideo/uvgRTP) `[2026-11]` - Open-source C++ library for RTP/SRTP media delivery, from Tampere University.
- [sipdroid](https://github.com/i-p-tel/sipdroid) `[2026-07]` - Free SIP/VoIP client for Android.
- [lumicall](https://github.com/opentelecoms-org/lumicall) `[2025-08]` - SIP and ENUM dialer for Android with ZRTP/SRTP, SIP over TLS, and ICE/TURN.
- [sip_call](https://github.com/chrta/sip_call) `[2026-04]` - SIP client for ESP32 that initiates a phone call from a doorbell.
- [sipcore-hass-integration](https://github.com/TECH7Fox/sipcore-hass-integration) `[2026-10]` - SIP client inside Home Assistant.
- [cloudsip.app](https://github.com/CONNXTA/cloudsip.app) `[2026-11]` - Standalone browser-based WebRTC SIP softphone with multi-line calls, transfer, and recording.
- [open-telephony-stack](https://github.com/VectorlyApp/open-telephony-stack) `[2026-01]` - DIY Twilio alternative for voice AI telephone applications, built on Asterisk.
- [asterisk-chan-modemmanager](https://github.com/koreapyj/asterisk-chan-modemmanager) `[2026-07]` - Asterisk channel driver for cellular modems via ModemManager.
- [mediasoup](https://github.com/versatica/mediasoup) `[2026-12]` - WebRTC SFU for Node.js and Rust with a C++ media worker.
- [libdatachannel](https://github.com/paullouisageneau/libdatachannel) `[2026-12]` - C/C++ WebRTC network library with data channels, media transport and WebSockets.
- [Telephone](https://github.com/64characters/Telephone) `[2026-10]` - SIP softphone for macOS.
- [tSIP](https://github.com/tomek-o/tSIP) `[2026-12]` - SIP softphone for Windows based on re/baresip, with scripting and plugin support.
- [GOnnect](https://github.com/gonicus/gonnect) `[2026-12]` - Desktop-integrated VoIP client for Linux, based on PJSIP and Qt.
- [MagnusBilling](https://github.com/magnussolution/magnusbilling) `[2026-12]` - VoIP billing system for Asterisk.
- [OV500](https://github.com/openvoips/OV500) `[2026-01]` - Billing, rating and routing software for FreeSWITCH and Kamailio.
- [OpenCallHub](https://github.com/sxwdmjy/OpenCallHub) `[2026-07]` - Call center platform in Java 17 and Spring Boot that integrates FreeSWITCH and Kamailio.
- [kamcli](https://github.com/kamailio/kamcli) `[2026-11]` - Kamailio command line interface control tool, in Python.
- [kamailio-docker](https://github.com/kamailio/kamailio-docker) `[2026-11]` - Official Docker images of the Kamailio project.
- [CyCoreSystems ari](https://github.com/CyCoreSystems/ari) `[2026-12]` - Go library for the Asterisk REST Interface (ARI). Related: [ari-proxy](https://github.com/CyCoreSystems/ari-proxy) (NATS/RabbitMQ bus), [agi](https://github.com/CyCoreSystems/agi).
- [ari4java](https://github.com/ari4java/ari4java) `[2026-08]` - Asterisk ARI bindings for Java.
- [SimGo](https://github.com/myleo1/SimGo) `[2026-09]` - Containerized phone relay with a Quectel EC20 module and Asterisk. Bridges a SIM card to any SIP client for calls and SMS.
- [SIPgram](https://github.com/vasmarfas/SIPgram) `[2026-11]` - Self-hosted SIP to Telegram voice gateway. FreePBX/Asterisk extensions ring as Telegram calls.
- [Falcon](https://github.com/CallerAPI/Falcon) `[2026-12]` - SIP risk engine in Go that runs next to the switch. Verifies STIR/SHAKEN, names the signer and scores each INVITE.
- [osips-ui](https://github.com/gostkov/osips-ui) `[2026-11]` - Web GUI for OpenSIPS.
- [RustSIPPhone](https://github.com/DjTim0n/RustSIPPhone) `[2026-11]` - Desktop SIP softphone in Rust with UDP/TCP/TLS/WS transports, G.711 audio, hold and transfer.
- [sngrep](https://github.com/irontec/sngrep) `[2026-12]` - Terminal (ncurses) tool that shows SIP message flows as call ladders, live or from PCAP files.
- [LiveKit](https://github.com/livekit/livekit) `[2026-12]` - Open-source WebRTC SFU and realtime media server for voice, video and data, with SIP integration for telephony.
- [Janus](https://github.com/meetecho/janus-gateway) `[2026-12]` - General-purpose WebRTC server with plugins for SIP gateway, video room, streaming and recording.
- [Twinkle](https://github.com/LubosD/twinkle) `[2026-11]` - Qt SIP softphone for Linux with presence, instant messaging and ZRTP encryption.
- [JsSIP](https://github.com/versatica/JsSIP) `[2026-12]` - JavaScript SIP library for browsers and Node.js. Uses SIP over WebSocket and WebRTC media.
- [reSIProcate](https://github.com/resiprocate/resiprocate) `[2026-12]` - C++ SIP stack with ICE and TURN. Includes the repro SIP proxy and the reTurn TURN server.
- [SIP3 Captain](https://github.com/sip3io/sip3-captain-ce) `[2026-11]` - SIP, RTP and RTCP capture agent of the SIP3 VoIP monitoring and troubleshooting platform.
- [ICTCore](https://github.com/ictinnovations/ictcore) `[2026-11]` - Unified communications framework with APIs for voice calls, SMS, fax and email, on Asterisk or FreeSWITCH.
- [ICTDialer](https://github.com/ictinnovations/ictdialer) `[2026-12]` - Voice, SMS and fax broadcasting and auto-dialer software, built on FreeSWITCH and ICTCore.
- [StarPy](https://github.com/asterisk/starpy) `[2025-10]` - Python Twisted library for the Asterisk Manager Interface (AMI) and FastAGI.
- [IvozProvider](https://github.com/irontec/ivozprovider) `[2026-12]` - Multitenant VoIP platform for telephony providers, built on Kamailio and Asterisk.
- [Oreka](https://github.com/voiceip/oreka) `[2025-12]` - SIP call recorder for G.711, G.722, G.729, Opus and other codecs.
- [ASTPP](https://github.com/inextrix/ASTPP) `[2026-11]` - Open-source VoIP billing and multi-tenant class 4/class 5 switching solution on FreeSWITCH.
- [GNU Gatekeeper](https://github.com/willamowius/gnugk) `[2026-12]` - H.323 gatekeeper and proxy for VoIP and videoconferencing networks.
- [Asterisk-Java](https://github.com/asterisk-java/asterisk-java) `[2026-12]` - Java library for Asterisk integration through AMI, FastAGI and ARI.
- [greenswitch](https://github.com/EvoluxBR/greenswitch) `[2026-08]` - FreeSWITCH Event Socket (ESL) client for Python with gevent.
- [eslgo](https://github.com/percipia/eslgo) `[2026-10]` - FreeSWITCH Event Socket (ESL) library for Go.
- [sip-exporter](https://github.com/aibudaevv/sip-exporter) `[2026-12]` - eBPF sensor for SIP and correlated RTP/RTCP metrics, exported to Prometheus and Grafana.
- [Parrot Platform](https://github.com/parrot-platform/parrot_platform) `[2026-01]` - Elixir libraries and OTP behaviours to build SIP and RTP services.
- [OpDesk](https://github.com/Ibrahimgamal99/OpDesk) `[2026-12]` - Real-time operator panel for Asterisk PBX systems, similar to FOP2.
- [ESP32-SIP-Voice](https://github.com/GeorgeBregman/ESP32-SIP-Voice) `[2026-06]` - SIP VoIP phone for ESP32 (ESP-IDF) with G.722 HD voice and an LVGL touchscreen GUI.
- [izPBX](https://github.com/ugoviti/izpbx) `[2026-11]` - Cloud-native telephony system with Asterisk and the FreePBX GUI in containers.
- [andrius/asterisk](https://github.com/andrius/asterisk) `[2026-12]` - Small Docker images of the Asterisk PBX.
- [sipXtapi](https://github.com/sipXtapi/sipXtapi) `[2026-12]` - SIP signalling and RTP media library for voice and video services and softphones.
- [go-kamailio-binrpc](https://github.com/florentchauveau/go-kamailio-binrpc) `[2026-07]` - Go implementation of the Kamailio BINRPC protocol to call RPC functions.
- [sipnab](https://github.com/NormB/sipnab) `[2026-12]` - SIP and RTP capture, analysis and security tool in Rust, with libpcap as its only dependency.
- ⚠️ [opensips_exporter](https://github.com/VoIPGRID/opensips_exporter) `[2026-09]` - Prometheus exporter for OpenSIPS statistics.
- [pocket-dial](https://github.com/GlomarGadaffi/pocket-dial) `[2026-11]` - Self-contained SIP PBX on an ESP32-S3: registers phones and dials out through a carrier.
- [tfps](https://github.com/sippulse/tfps) `[2026-12]` - VoIP fraud prevention system.
- [microsippy](https://github.com/sobomax/microsippy) `[2026-12]` - Small and fast SIP (RFC 3261) and RTP (RFC 3550) implementation.
- [chan_sip (maintained)](https://github.com/InterLinked1/chan_sip) `[2026-10]` - Maintained version of the original Asterisk chan_sip SIP channel driver.
- [MacroSIP](https://github.com/HSMM/MacroSIP) `[2026-12]` - MicroSIP-style SIP softphone for macOS on Apple Silicon, built on PJSIP.
- [KubeVoIP](https://github.com/kubevoip/kubevoip) `[2026-10]` - Kubernetes-native SIP and VoIP platform.
- [mod_siprec](https://github.com/voicetel/mod_siprec) `[2026-12]` - SIPREC (RFC 7866) session recording client for FreeSWITCH.
- [RusTalk](https://github.com/halcycon/RusTalk) `[2025-11]` - SIP B2BUA, PBX and MS Teams-compatible SBC in Rust.
- [AstCall](https://github.com/isoazevedo/AstCall) `[2026-11]` - Real-time monitoring panel for Asterisk 20/22: live calls, queues, wallboard and call spy.
- [VstPBX](https://github.com/ankaios76/vstpbx) `[2026-11]` - Web interface for Asterisk PBX: extensions, SIP trunks, routing, voicemail, IVR and a live dashboard.
- [freeswitch-externals](https://github.com/zhouhailin/freeswitch-externals) `[2026-10]` - Java FreeSWITCH ESL client with cluster support and a Spring Boot starter.
- [asterisk-hass-addons](https://github.com/TECH7Fox/asterisk-hass-addons) `[2026-11]` - Asterisk PBX add-on for Home Assistant. Integration: [asterisk-hass-integration](https://github.com/TECH7Fox/asterisk-hass-integration).
- [gsm2sip](https://github.com/pulpoff/gsm2sip) `[2026-12]` - Android app that acts as a GSM-to-SIP gateway.
- [FreeIPCC](https://github.com/lihaiya/freeipcc) `[2026-11]` - Call center and contact center on FreeSWITCH, with ASR, TTS and LLM voice agents.
- [astv](https://github.com/alliancesko/astv) `[2026-11]` - Terminal monitor for Asterisk AMI: live channels, SIP/PJSIP/IAX2 peers and events.
- [ai-call-center](https://github.com/dongjb741280/ai-call-center) `[2026-12]` - Open-source call center on FreeSWITCH, Spring Boot and Vue 3: inbound and outbound calls, outbound campaigns, ACD skill-group routing, IVR, WebRTC agent seats and recording.
- [inLive SFU](https://github.com/inlivedev/sfu) `[2026-10]` - WebRTC Selective Forwarding Unit library in Go.
- [roomr](https://github.com/fonoster/roomr) `[2026-12]` - Media edge for voice AI from Fonoster: takes calls in, mixes audio in rooms and streams it to an application.
- [ruf](https://github.com/mardu-systems/ruf) `[2026-12]` - Compact SIP softphone for macOS and Windows in Rust: multiple accounts, hold, transfers and local call history. Preview.
- [RusTone](https://github.com/itsyourap/RusTone) `[2026-11]` - SIP softphone for Windows, Linux and macOS in Rust with egui on top of pjproject: voice and video calls, messaging, presence and contacts.
- [rvoip](https://github.com/eisenzopf/rvoip) `[2026-12]` - Rust SIP/VoIP stack: SIP, WebRTC, SRTP and AI voice agents behind one API.
- [sip-to-ai](https://github.com/aicc2025/sip-to-ai) `[2026-12]` - Connects SIP calls to realtime AI voice agents (OpenAI Realtime, Deepgram, Gemini Live, xAI).
- [gobelisk](https://github.com/pilab-cloud/gobelisk) `[2026-12]` - PBX server in Go with its own SIP stack, IVR and dialplan.
- [dialdeck](https://github.com/mzac/dialdeck) `[2026-12]` - Browser SIP phone with per-user SIP accounts and a built-in WebRTC-to-SIP gateway, in one Docker container.
- [Q-PBX](https://github.com/qfiber/q-pbx) `[2026-12]` - API-first, multi-tenant PBX: an Elixir/Phoenix control plane on FreeSWITCH and Kamailio, with fax, webhooks and a REST API.
- [caracola](https://github.com/netkubes/caracola) `[2026-12]` - SIP stack for Elixir (UA, registrar, proxy, B2BUA), a rewrite of NkSIP.
- [openDECTcell](https://github.com/openDECTcell/opendectcell) `[2026-12]` - Open DECT base station for FRITZ!Box routers on OpenWrt: registers DECT handsets and bridges them to a SIP account.
- [corasip](https://github.com/anfecoraca/corasip) `[2026-11]` - SIP softphone for Linux built on Qt 6 and PJSIP, with TLS and SRTP.
- [NovaDialer](https://github.com/noizemind/NovaDialer) `[2026-12]` - Android dialer that places calls over the SIM (GSM/VoLTE) or a SIP VoIP account.
- [SipLink](https://github.com/tom231efa/siplink-android) `[2026-12]` - Android SIP softphone for IP PBX deployments with a self-hosted Go management platform for central provisioning.
- [easyims](https://github.com/cyyself/easyims) `[2026-12]` - IMS, ePDG, SMSC and SIM authentication server in one program, to test VoLTE and VoWiFi with eSIM-capable phones. Companion: [easyepdg-dns](https://github.com/cyyself/easyepdg-dns) (DNS server that points phones at your ePDG).
- [Telrio](https://github.com/xinvexo/telrio) `[2026-12]` - Self-hosted VoWiFi/VoLTE voice, SMS and SGP.22 eSIM platform in Rust, with iOS, Android and macOS clients.
- [sipper](https://github.com/HashNuke/sipper) `[2026-12]` - SIP signaling library in Elixir for voice applications.
- [TeleSIP](https://github.com/xrh0905/TeleSIP) `[2026-12]` - Native Android SIP phone that uses the system call UI, with post-dial DTMF and voicemail.
- [VectorCore IMS](https://github.com/vectorcore-mobile/vectorcore-IMS) `[2026-12]` - IMS core in Go (P/I/S/E-CSCF, IBCF, BGCF, LRF) for VoLTE, VoNR and VoWiFi, with Rx policy control and IPsec.
- [Super VoIP SIP Tester](https://github.com/ellisgl/super-voip-sip-tester) `[2026-12]` - Desktop SIP/PBX tester that runs several softphones (UDP, TCP, TLS, WS, WSS) and checks two-way audio with tone beacons.
- [PortableVoicemail](https://github.com/Feuerhamster/PortableVoicemail) `[2026-12]` - Answering machine that registers as a SIP client, in one Docker container with a web interface.
- [sip-client (PHP)](https://github.com/OmarHossamEldin/sip-client) `[2026-12]` - SIP phone library for PHP: register, call, answer, hold, transfer, DTMF and messages.
### SS7

- [Restcomm SS7](https://github.com/restcomm/jss7) `[2024-06]` - Open Source Java SS7 stack that allows Java apps to communicate with legacy SS7 communications equipment.
- [Restcomm USSD Gateway](https://github.com/RestComm/ussdgateway) `[2024-01]` - Open source USSD Gateway based on Restcomm jSS7 stack. MAP-based USSD services over SS7/SIGTRAN.
- [SigFW](https://github.com/P1sec/SigFW) `[2024-10]` - Open Source Signaling Firewall for SS7, Diameter filtering, antispoof and antisniff.
- [yate](https://github.com/yatevoip/yate) `[2026-11]` - Open Source Telephony engine with support of MTP2/MTP3 over TDM, M2PA, M2UA, M3UA, SCCP, TCAP
- [libtcap](https://github.com/sipwise/libtcap) `[2026-12]` - C library for extracting fields from Sigtran TCAP/INAP messages. From Sipwise.
- [libss7](https://github.com/asterisk/libss7) `[2026-08]` - SS7 library (MTP2, MTP3 and ISUP) used by Asterisk and DAHDI for SS7 links on E1/T1 cards.
- [ulibgsmmap](https://github.com/andreasfink/ulibgsmmap) `[2026-10]` - SS7 GSM MAP library based on ulib. Related: [ulibtcap](https://github.com/andreasfink/ulibtcap), [ulibsms](https://github.com/andreasfink/ulibsms).

### SMPP / SMS Gateways

- [go-smpp](https://github.com/fiorix/go-smpp) `[2026-11]` - This is an implementation of SMPP 3.4 for Go, based on the original smpp34 from Kevin Patel.
- [Selenium SMPPSim](http://www.seleniumsoftware.com/downloads.html) - (software disappeared) - possible mirror [here](https://github.com/haifzhan/SMPPSim).
- [smppgui](https://github.com/ukarim/smppgui) `[2026-04]` - SMPP gui client
- [Kannel](https://www.kannel.org/) - Compact and powerful open source WAP and SMS gateway, used globally for SMS delivery at scale. [SourceForge](https://sourceforge.net/projects/kannelrelease/).
- [Jasmin SMS Gateway](https://github.com/jookies/jasmin) `[2026-04]` - Open source SMS gateway in Python/Twisted with SMPP and HTTP APIs, message routing/filtering, and real-time billing. Web management UI: [jasmin-web-panel](https://github.com/101t/jasmin-web-panel).
- [Kamex](https://github.com/vaska94/Kamex) `[2026-12]` - Modernized fork of Kannel with WAP removed. 16,000+ msg/sec, SMPP 3.3/3.4/5.0, EMI/UCP, HTTP, Prometheus metrics, Kubernetes health checks.


- [sms-api-server](https://github.com/fiorix/sms-api-server) `[2026-04]` - HTTP API to send SMS via SMPP.
- [go-smpp](https://github.com/CursedHardware/go-smpp) `[2022-12]` - A complete implementation of SMPP v5 protocol, written in golang.
- [sms_smsc](https://github.com/P1sec/sms_smsc) `[2014-07]` - Android application which allows sending SMS, with a specific SMSC without changing system defaults.
- [smscgateway](https://github.com/RestComm/smscgateway) `[2024-01]` - RestComm SMS Gateway (SMSC) to send/receive SMS from/to Operators Network (GSM).
- [smpp-extensions](https://github.com/RestComm/smpp-extensions) `[2024-01]` - Extensions for configuration, management and monitoring of the Restcomm Cloudhopper SMPP Stack.
- [osmo_smsc](https://gitea.osmocom.org/erlang/osmo_smsc) - [WIP] Osmocom SMSC implementation in Erlang. Hosted on **Osmocom Gitea**.
- [libsmpp34](https://gitea.osmocom.org/cellular-infrastructure/libsmpp34) - Osmocom fork of Open SMPP 3.4 Library. Hosted on **Osmocom Gitea**.
- [rsms](https://github.com/symphos/rsms) `[2026-06]` - Rust four-protocol SMS gateway (CMPP/SMGP/SMPP/SGIP) with long-message splitting and sliding-window flow control.
- [smppsink](https://github.com/PowerMeMobile/smppsink) `[2026-05]` - SMPP gateway simulator from the Power Alley Gateway suite.
- [smpp-relay-service](https://github.com/rixtrayker/smpp-relay-service) `[2026-02]` - Lightweight SMPP gateway for SMS routing and delivery tracking.
- [android-sms-gateway](https://github.com/capcom6/android-sms-gateway) `[2026-12]` - Turn an Android phone into an SMS gateway with a REST API for sending and receiving messages. Companion [standalone server](https://github.com/android-sms-gateway/server) and client libraries ([Go](https://github.com/android-sms-gateway/client-go), [Python](https://github.com/android-sms-gateway/client-py), [TS](https://github.com/android-sms-gateway/client-ts), [PHP](https://github.com/android-sms-gateway/client-php)).
- [playSMS](https://github.com/playsms/playsms) `[2026-07]` - Web interface for SMS gateways and bulk SMS services, in PHP. Long-running project.
- [traccar-sms-gateway](https://github.com/traccar/traccar-sms-gateway) `[2026-08]` - Android SMS gateway app from the Traccar GPS tracking project.
- [android_income_sms_gateway_webhook](https://github.com/bogkonstantin/android_income_sms_gateway_webhook) `[2026-06]` - Simple Android app forwarding incoming SMS to a URL webhook.
- [sms-gammu-gateway](https://github.com/pajikos/sms-gammu-gateway) `[2026-06]` - REST API gateway for sending and receiving SMS through gammu-supported GSM modems.
- [gomsggw](https://github.com/sagostin/gomsggw) `[2026-12]` - Multi-protocol messaging gateway bridging SMPP/MM4 with REST APIs and webhooks.
- [luci-app-sms-tool](https://github.com/4IceG/luci-app-sms-tool) `[2025-10]` - OpenWrt LuCI interface for SMS / USSD / AT commands on cellular modems. Successors: [JS version](https://github.com/4IceG/luci-app-sms-tool-js) `[2026-07]`, [ModemManager variant](https://github.com/4IceG/luci-app-sms-manager) `[2026-07]`.
- [luci-app-5gmodem](https://github.com/fildunsky/luci-app-5gmodem) `[2026-12]` - OpenWrt LuCI app for 5G modems: signal/band management, TTL fixing, SMS inbox and USSD/AT console.
- [sms-gateway (mattboston)](https://github.com/mattboston/sms-gateway) `[2026-10]` - Self-hosted SMS gateway in Go with WebUI and REST API for USB GSM modems.
- [sms2mqtt](https://github.com/Domochip/sms2mqtt) `[2025-11]` - Send and receive SMS through MQTT using a USB GSM dongle via gammu.
- [sms-server](https://github.com/morgverd/sms-server) `[2026-02]` - Self-hosted SMS gateway for Raspberry Pi and GSM modems with HTTP/WebSocket APIs, encrypted message storage and delivery tracking.
- [Sendium](https://github.com/cytechmobile/sendium) `[2026-12]` - Open-source SMS gateway in Java.
- [goip](https://github.com/styryl/goip) `[2026-07]` - Server and client for GoIP GSM VoIP gateways for sending and receiving SMS.
- [goipd](https://github.com/RustedBytes/goipd) `[2026-07]` - Rust service for managing Hybertone/Dbltek GOIP1/4/8/16 GSM gateways.
- [Vendel](https://github.com/JimScope/vendel) `[2026-12]` - Open-source SMS gateway for your own devices. Companion [Android app](https://github.com/JimScope/vendel-android).
- [smskit](https://github.com/smskit/smskit) `[2026-05]` - Self-hosted SMS gateway using an Android phone as relay, with PHP flat-file backend, web dashboard and REST API.
- ⚠️ [~~simbox~~](https://github.com/telon-org/simbox) `[2026-09]` - Software GSM gateway for SIP voice termination and SMS built on Asterisk and Huawei USB modems.
- [OpenGSMGateway](https://github.com/demogorgonz/OpenGSMGateway) `[2026-08]` - Self-hosted SMS and call gateway.
- [LTE-SMS-Gateway](https://github.com/JasonYANG170/LTE-SMS-Gateway) `[2026-10]` - Multi-link LTE/SMS aggregation gateway with SMS forwarding and 4G link bonding (Chinese).
- ⚠️ [RelaySMS Gateway Server](https://github.com/smswithoutborders/RelaySMS-Gateway-Server) `[2026-08]` - Gateway server from the RelaySMS (SMSWithoutBorders) project for exchanging messages over SMS without an internet connection. Companion [Publisher](https://github.com/smswithoutborders/RelaySMS-Publisher).
- [NasAnySim](https://github.com/mccding/NasAnySim) `[2026-08]` - Self-hosted cellular gateway for a NAS: Quectel 4G module plus SIM as a private phone and SMS service.
- [usb-modem-sms](https://github.com/Godles-lab/usb-modem-sms) `[2026-10]` - Android app that drives a Quectel LTE USB modem over USB OTG with AT commands for SMS.
- [CMPP SMS-Gateway](https://github.com/chenglutao/SMS-Gateway) `[2025-12]` - China Mobile CMPP 2.0 SMS gateway protocol implementation and simulator.
- [textbee](https://github.com/textbee/textbee) `[2026-12]` - Open-source SMS gateway turning Android phones into an SMS sending service via REST API and webhooks.
- [CellBridge](https://github.com/mccding/CellBridge) `[2026-09]` - Turns a QDC507 4G module and SIM card into a personal cellular gateway. Forwards calls and SMS to an iPhone over Tailscale.
- [TTGO_TCall](https://github.com/mhamidjamil/TTGO_TCall) `[2026-12]` - Firmware turning a LilyGO TTGO T-Call ESP32 SIM800L board into a two-way SMS and voice gateway with REST API.
- [sms-gateway](https://github.com/Fizcko/sms-gateway) `[2026-10]` - REST API gateway for sending and receiving SMS via Gammu on GSM modems.
- [Android-SMS-Gateway-MQTT](https://github.com/ibnux/Android-SMS-Gateway-MQTT) `[2026-01]` - Android SMS gateway driven over MQTT.
- [smscsim](https://github.com/ukarim/smscsim) `[2026-11]` - SMPP SMSC simulator. Same author as smppgui.
- [at-modem-gateway](https://codeberg.org/antifuchs/at-modem-gateway) - HTTP API compatible with sms-gammu-gateway for sending and receiving SMS through an AT modem. Hosted on **Codeberg**.
- [jSMPP](https://github.com/opentelecoms-org/jsmpp) `[2026-06]` - SMPP 3.3, 3.4 and 5.0 implementation in Java.
- [gosmpp](https://github.com/linxGnu/gosmpp) `[2026-07]` - SMPP 3.4 client library for Go.
- [SMPPEX](https://github.com/funbox/smppex) `[2026-04]` - SMPP 3.4 protocol and framework implementation in Elixir.
- [JamaaSMPP](https://github.com/AdhamAwadhi/JamaaSMPP) `[2026-08]` - .NET implementation of an SMPP client library.
- [SMSgate](https://github.com/pentagridsec/smsgate) `[2026-12]` - Python server to send and receive SMS with multiple GSM modems and SIM cards. From Pentagrid.
- [jasmin_smsc_gui](https://github.com/Eudorajab1/jasmin_smsc_gui) `[2026-11]` - Web GUI for the Jasmin SMS gateway.
- [kirakosyan/smsgate](https://github.com/kirakosyan/smsgate) `[2026-12]` - SMPP client and server for SMS.
- [Rusmpp](https://github.com/Rusmpp/Rusmpp) `[2026-11]` - Rust implementation of the SMPP v5 protocol.
- [VectorCore SMSC](https://github.com/vectorcore-mobile/vectorcore-smsc) `[2026-11]` - SMSC and IP-SM-GW with IMS SIP, SMPP, SIP SIMPLE and SMS over SGd/S6c.
- [smpp34 (Rust)](https://github.com/Real-Time-Telecom-B-V/smpp34) `[2026-12]` - Pure Rust SMPP 3.4 codec with async client and server.
- [smpp-core](https://github.com/bassrehab/smpp-core) `[2026-07]` - Clean-room Java 21 SMPP implementation, a replacement for Cloudhopper.
- [gsm2http](https://github.com/gsm2http/gsm2http) `[2026-12]` - Self-hosted SMS and call-control gateway for USB cellular modems: REST API in, webhooks out. Alpha.
- [Android-SMS-Gateway (ibnux)](https://github.com/ibnux/Android-SMS-Gateway) `[2026-07]` - Turn an Android phone into an SMS gateway driven by Firebase push.
- [sms_forwarding](https://github.com/arickxuan/sms_forwarding) `[2026-06]` - Low-cost SMS forwarder for cellular modules over AT commands, with web configuration and multiple push channels.
- [sms_forwarding (chenxuuu)](https://github.com/chenxuuu/sms_forwarding) `[2026-12]` - Low-cost hardware SMS forwarder (ML307 4G module + ESP32-C3) with eSIM management, pushes SMS to mail and chat apps.
- [VoIpUSSD](https://github.com/romellfudi/VoIpUSSD) `[2025-12]` - Android library that runs USSD sessions and reads their replies, with dual-SIM support.
- [python-smpplib](https://github.com/python-smpplib/python-smpplib) `[2026-11]` - SMPP client library for Python.
- [Gammu](https://github.com/gammu/gammu) `[2026-12]` - All Mobile Management Utilities: library and CLI to read and send SMS, and to manage contacts and phonebook data on phones and GSM modems.
- [RaspiSMS](https://github.com/RaspbianFrance/raspisms) `[2026-11]` - Self-hosted SMS management and sending system, first made for Raspberry Pi with a GSM modem (French).
- [Free-OTP-Gateway](https://github.com/sk-mallick/Free-OTP-Gateway) `[2026-11]` - Android SMS and OTP gateway with a local HTTP REST API and a web console.
- [smpp-ts](https://github.com/AristideDongo/smpp-ts) `[2026-12]` - SMPP v3.4/v5.0 client and server for Node.js in TypeScript, with no runtime dependencies.

## Wireline & Fixed Access

Fixed networks: broadband access (BNG, PON, DSL, DOCSIS), CPE management, PSTN/ISDN and Minitel.

### BNG, PPPoE & Subscriber Access

- [accel-ppp](https://github.com/accel-ppp/accel-ppp) `[2026-12]` - High performance PPPoE/IPoE/L2TP/PPTP/SSTP access server for Linux. Used as a software BNG/BRAS.
- [osvbng](https://github.com/veesix-networks/osvbng) `[2026-12]` - Open-source virtual BNG for ISPs, built on VPP, FRR and DPDK.
- [bng](https://github.com/codelaboratoryltd/bng) `[2026-03]` - eBPF-accelerated Broadband Network Gateway for Kubernetes edge deployments. Coordination service: [nexus](https://github.com/codelaboratoryltd/nexus).
- [rp-pppoe](https://codeberg.org/dskoll/rp-pppoe) - PPPoE client, server and relay for Linux. Hosted on **Codeberg**.
- [zouppp](https://github.com/hujun-open/zouppp) `[2026-10]` - Go modules that implement PPPoE, PPP and related protocols, with a load-test client.
- [LibreQoS](https://github.com/LibreQoE/LibreQoS) `[2026-12]` - Self-hosted traffic management and network operations platform for ISPs. Uses CAKE and fq_codel to reduce bufferbloat per subscriber.
- [BNG Blaster](https://github.com/rtbrick/bngblaster) `[2026-12]` - Network tester for access and routing protocols (PPPoE, IPoE, L2TP, IS-IS, BGP). Emulates a large number of subscribers. From RtBrick.
- [pppoe-retriever](https://github.com/guillermodotn/pppoe-retriever) `[2026-07]` - Extracts the PPPoE credentials from ISP-locked routers.
- [pppoe-half-bridge](https://github.com/arcboxlabs/pppoe-half-bridge) `[2026-08]` - Turns an OpenWrt device into a PPPoE offload device.
- [bngblaster-controller](https://github.com/rtbrick/bngblaster-controller) `[2026-12]` - Control daemon with a REST API for remote BNG Blaster test runs.
- [opencord/bng](https://github.com/opencord/bng) `[2025-09]` - Embedded BNG application for the ONF SEBA platform.
- [PureNAS](https://github.com/nightflyza/PureNAS) `[2026-05]` - Linux IPoE NAS/BRAS/BNG, from the Ubilling author.
- [vpp-pppoeclient](https://github.com/Hi-Jiajun/vpp-pppoeclient) `[2026-12]` - PPPoE client plugin for FD.io VPP. Documentation in Chinese.

### PON & FTTH

- [VOLTHA](https://github.com/opencord/voltha) `[2026-08]` - Virtual OLT Hardware Abstraction from the ONF. Controls PON hardware as a programmable switch. Core: [voltha-go](https://github.com/opencord/voltha-go). Adapters: [voltha-openolt-adapter](https://github.com/opencord/voltha-openolt-adapter), [voltha-openonu-adapter-go](https://github.com/opencord/voltha-openonu-adapter-go). OLT agent: [openolt](https://github.com/opencord/openolt). Simulator: [bbsim](https://github.com/opencord/bbsim).
- [RTL960x](https://github.com/Anime4000/RTL960x) `[2026-12]` - Reverse engineering of RTL960x-based xPON ONT sticks. Lets you adapt the ONT to your OLT.
- [Hack GPON](https://github.com/hack-gpon/hack-gpon.github.io) `[2026-12]` - Community wiki about GPON and XGS-PON ONTs: root access, SFP sticks and ISP settings.
- [PONwiki](https://github.com/up-n-atom/PONwiki) `[2026-11]` - Passive Optical Network wiki from the 8311 community, with ONT and ISP bypass guides.
- [ponc](https://github.com/qoala101/ponc) `[2023-12]` - Graphical tool to design, manage and optimize passive optical network layouts.
- [GPONMonitor](https://github.com/bartekkois/GPONMonitor) `[2025-03]` - Monitoring tool for Dasan Networks GPON OLTs.
- [snmp-olt-zte](https://github.com/Cepat-Kilat-Teknologi/snmp-olt-zte) `[2026-12]` - REST API that monitors ZTE C320 and C300 OLTs through SNMP.
- [KusumaVisionNMS](https://github.com/Masamune21-dev/KusumaVisionNMS) `[2026-12]` - FTTH network management platform to monitor and provision GPON/EPON OLTs.
- [gpwn-toolkit](https://github.com/gpwn-org/gpwn-toolkit) `[2026-08]` - Libraries and a TUI to test fiber GPON deployments.
- [FiberQ](https://github.com/vukovicvl/fiberq) `[2026-12]` - QGIS plugin to design, analyze and document fiber optic networks.
- [GPON telemetry](https://github.com/Strykar/GPON) `[2026-07]` - Prometheus exporter and Grafana dashboard for DDM telemetry of HSGQ/ODI GPON SFP ONUs over SSH.
- [odi-oss](https://github.com/AndreZiviani/odi-oss) `[2026-12]` - Open firmware for the ODI DFP-34X-2C2 GPON SFP stick: Linux 6.18 with its own drivers and userland.
- [omcipcap](https://github.com/RainbowCloudLabs/omcipcap) `[2026-10]` - Semantic analysis of GPON and XGS-PON OMCI (ITU-T G.988) captures.
- [zteOnu](https://github.com/Septrum101/zteOnu) `[2026-12]` - Opens the factory mode of ZTE ONU devices over telnet.
- [uboot-an758x](https://github.com/pbs05/uboot-an758x) `[2026-12]` - U-Boot with a web recovery page for Airoha AN7581/AN7583 ONU and fiber gateway boards.
- [open-dfp-34x-2c](https://github.com/saquili/open-dfp-34x-2c) `[2026-11]` - Open firmware for the ODI DFP-34X-2C GPON SFP stick, built from source: Linux 6.18, its own OMCI stack and an HTTPS panel.
- [AlphaWRT GN630V](https://github.com/idiazraz/gn630v-alphawrt) `[2026-12]` - OpenWrt for the Skyworth GN630V GPON ONT (Airoha AN7529CT).
- [bgw320-505-ucg-fiber](https://github.com/jonmchan/bgw320-505-ucg-fiber) `[2026-11]` - GPON bypass from an Arris BGW320-505 to a UniFi Cloud Gateway Fiber, with a script to reinstall after upgrades.
- [ma5671a-openwrt](https://github.com/juanmreyesa/ma5671a-openwrt) `[2026-11]` - OpenWrt feed for the MA5671A GPON SFP stick (Lantiq Falcon): OMCI daemon, GPL drivers, voice and LuCI.
- [zte-f6600p-exporter](https://github.com/vevsvevs/zte-f6600p-exporter) `[2026-11]` - Configuration exporter for the ZTE F6600P ONT: Type 6 decryption, GPON information and optional temporary Telnet access.
- [g2425g-openwrt](https://github.com/dtechterminal/g2425g-openwrt) `[2026-12]` - OpenWrt for the Nokia G-2425G GPON ONT (EcoNet EN7528), installed in the second firmware slot, with GPON support.
- [udr7-sfp-2.5g](https://github.com/MeGunes/udr7-sfp-2.5g) `[2026-12]` - Kernel module port for the UniFi Dream Router 7 enabling 2.5G GPON/XGS-PON SFP sticks at 2.5G SGMII+ / HSGMII without a media converter.
- [X-XG2010G](https://github.com/xmxiaom/X-XG2010G) `[2026-11]` - OpenWrt / ImmortalWrt firmware build for the Gemtek XG2010G 10G PON ONT (Airoha AN7581) with GPON/EPON support.
- [OpenONU](https://github.com/OpenONU/OpenONU) `[2026-12]` - OpenWrt-based ONU firmware for Airoha AN7581/AN7583 and Realtek RTL9617C platforms.
- [huawei-hn8010ts-20](https://github.com/joaofl/huawei-hn8010ts-20) `[2026-12]` - Root CLI access and a configuration-export crypto tool for the Huawei OptiXstar HN8010Ts-20 XGS-PON ONT.

### DSL & DOCSIS

- [go-dsl](https://github.com/janh/go-dsl) `[2025-07]` - Go library and application that reads xDSL statistics from many modem types.
- [xdsl-exporter](https://github.com/Dentrax/xdsl-exporter) `[2023-03]` - Prometheus exporter for xDSL line statistics.
- [docsis](https://github.com/rlaager/docsis) `[2026-12]` - Encodes a DOCSIS binary configuration file from a text configuration file, and decodes it.
- [OSCAR](https://github.com/Comcast/Oscar) `[2026-12]` - Java API and command-line tools for encoding and decoding DOCSIS, PacketCable, DPoE and DPoG configuration files. From Comcast.
- [OSCAR-UI](https://github.com/mgarcia01752/oscar-ui) `[2026-12]` - Windows and Ubuntu desktop editor for viewing, editing and inspecting cable modem configuration files using OSCAR.
- [bcm2-utils](https://github.com/jclehner/bcm2-utils) `[2025-02]` - Utilities to dump and edit the firmware and configuration of Broadcom-based cable modems.
- [DOCSight](https://github.com/itsDNNS/docsight) `[2026-12]` - Self-hosted DOCSIS monitor that records signal levels and incidents as evidence of cable faults.
- [cable_modem_monitor](https://github.com/solentlabs/cable_modem_monitor) `[2026-12]` - Home Assistant integration that monitors the signal quality of cable modems.
- [docsis-ns3](https://github.com/cablelabs/docsis-ns3) `[2026-09]` - ns-3 module to simulate DOCSIS 3.1 links. From CableLabs.
- [os-provisioning](https://github.com/cablelabs/os-provisioning) `[2026-06]` - Network provisioning and management platform for DOCSIS, FTTH and fixed-wireless access networks. From CableLabs.
- [fritzdocsis](https://github.com/mulbc/fritzdocsis) `[2025-10]` - DOCSIS channel monitoring for FRITZ!Box cable routers.
- [TR069-Bot](https://github.com/eimparas/TR069-Bot) `[2026-01]` - Telemetry for xDSL networks over TR-069.
- [ofdmEstimator](https://github.com/BradyVolpe/ofdmEstimator) `[2026-03]` - Estimates the capacity of a DOCSIS 3.1 OFDM channel.
- [open-dci](https://github.com/roc-ops/open-dci) `[2026-03]` - Open DOCSIS Configuration Interchangeable format.
- [PyPNM](https://github.com/PyPNMApps/PyPNM) `[2026-12]` - DOCSIS 3.x/4.0 Proactive Network Maintenance toolkit for cable modems, as a Python library or a FastAPI service.
- [no-trouble-found](https://github.com/chaffed/no-trouble-found) `[2026-10]` - Uses your cable modem as a signal meter to find the best coax outlet in a home.

### CPE Management (TR-069 / TR-369)

- [GenieACS](https://github.com/genieacs/genieacs) `[2026-11]` - Fast and lightweight TR-069 Auto Configuration Server (ACS) for CPE management.
- [genieacs-container](https://github.com/GeiserX/genieacs-container) `[2026-12]` - Docker image and Helm chart for GenieACS. Runs its four services in one container for amd64 and arm64, with MongoDB beside it on Docker Compose or Kubernetes.
- [SKYACS](https://github.com/skydashnet/SKYACS) `[2026-07]` - TR-069/CWMP control plane for managed CPE fleets, in Go.
- [Oktopus](https://github.com/OktopUSP/oktopus) `[2026-12]` - TR-369 (USP) controller and TR-069 (CWMP) ACS platform for CPEs and IoT devices.
- [go-acs](https://github.com/hakureiyuyuko/go-acs) `[2026-12]` - Single-binary TR-069/CWMP ACS in Go and SQLite for ONTs and FTTR hosts.
- [TeamsACS](https://github.com/CA17/TeamsACS) `[2026-09]` - TR-069 ACS server for MikroTik devices.
- [OB-USPA](https://github.com/BroadbandForum/obuspa) `[2026-12]` - Broadband Forum reference USP (TR-369) agent. Data models: [cwmp-data-models](https://github.com/BroadbandForum/cwmp-data-models).
- [EasyCwmp](https://github.com/pivasoftware/easycwmp) `[2021-08]` - TR-069 CWMP client for OpenWrt and Linux CPEs.
- [genieacs-sim](https://github.com/genieacs/genieacs-sim) `[2022-03]` - TR-069 client simulator for GenieACS.
- [SimulaTR69](https://github.com/localhots/SimulaTR69) `[2025-11]` - CPE simulator for the TR-069 protocol. Use it to test an ACS.
- [genieacs-relay](https://github.com/Cepat-Kilat-Teknologi/genieacs-relay) `[2026-12]` - REST relay in Go in front of the GenieACS NBI for CPE Wi-Fi settings, provisioning and diagnostics.
- [cwmp_ex](https://github.com/Fullrate/cwmp_ex) `[2025-12]` - TR-069 CWMP protocol (Amendment 5) library in Elixir.
- [zacs](https://github.com/m4siri/zacs) `[2026-07]` - TR-069 ACS in Zig.
- [genieacs-ha](https://github.com/GeiserX/genieacs-ha) `[2026-12]` - Home Assistant integration for routers managed by GenieACS.
- [helix-acs](https://github.com/raykavin/helix-acs) `[2026-12]` - TR-069 Auto Configuration Server (ACS) for CPE management.
- [cwmp (Rust)](https://github.com/jdalberg/cwmp) `[2026-05]` - CWMP (TR-069) protocol implementation in Rust.
- [genieacs-ftth-manager](https://github.com/kungfukomang/genieacs-ftth-manager) `[2026-11]` - GenieACS TR-069 dashboard with GIS mapping of the FTTH fibre topology (OTB, ODC, ODP, subscribers) and a Telegram bot (Indonesian).

### PSTN, ISDN & E1/T1

- [DAHDI](https://github.com/asterisk/dahdi-linux) `[2026-12]` - Digium/Asterisk Hardware Device Interface: Linux kernel drivers for analog, BRI and E1/T1 telephony cards. Related: [dahdi-tools](https://github.com/asterisk/dahdi-tools), [libpri](https://github.com/asterisk/libpri) (PRI/Q.931 library).
- [dahdi-linux (Osmocom fork)](https://gitea.osmocom.org/retronetworking/dahdi-linux) - Osmocom fork of DAHDI with icE1usb support and many fixes. Hosted on **Osmocom Gitea**.
- [dahdi-linux (Connections Museum)](https://github.com/connectionsmuseum/dahdi-linux) `[2025-12]` - DAHDI fork with revertive pulse signalling, for panel and crossbar exchanges of the Connections Museum.
- [PhreakScript](https://github.com/InterLinked1/phreakscript) `[2026-12]` - Utility that automates the installation, maintenance and debugging of Asterisk and DAHDI, with extra patches for legacy telephony.
- [mISDN](https://github.com/ISDN4Linux/mISDN) `[2023-01]` - Modular ISDN kernel driver for Linux. User space: [mISDNuser](https://github.com/ISDN4Linux/mISDNuser) (utilities, library and CAPI 2.0).
- [CapiSuite](https://github.com/larsimmisch/capisuite) `[2016-12]` - Python-scriptable ISDN telephony suite with an answering machine and fax functions.
- [capi-hacks](https://gitea.osmocom.org/retronetworking/capi-hacks) - Linux programs based on libcapi20 that implement ISDN applications. Hosted on **Osmocom Gitea**.
- [yate-ras](https://gitea.osmocom.org/retronetworking/yate-ras) - ISDN and synchronous network access server, similar to a PortMaster. Hosted on **Osmocom Gitea**.
- [uk0](https://gitea.osmocom.org/retronetworking/uk0) - Software-defined ISDN U interface (4B3T). Connects an NT1 to a sound card with a 192 kHz sample rate. Hosted on **Osmocom Gitea**.
- [osmo-isdntap](https://gitea.osmocom.org/retronetworking/osmo-isdntap) - ISDN tap software. Records D-channels as GSMTAP and stores raw B-channel data of calls. Hosted on **Osmocom Gitea**.
- [osmo-e1d](https://gitea.osmocom.org/retronetworking/osmo-e1d) `[2026-08]` - Osmocom E1 daemon for icE1usb USB interfaces and OCTOI (Osmocom Community TDM over IP). Hosted on **Osmocom Gitea**.
- [osmo-e1-hardware](https://gitea.osmocom.org/retronetworking/osmo-e1-hardware) - Open E1 hardware designs: icE1usb, osmo-e1-tap, osmo-e1-xcvr and osmo-e1-tracer. Hosted on **Osmocom Gitea**.
- [osmo-e1-recorder](https://gitea.osmocom.org/cellular-infrastructure/osmo-e1-recorder) - Osmocom E1/T1 span recorder. Hosted on **Osmocom Gitea**.
- [OsmoCC](https://gitea.osmocom.org/cc/osmo-cc-router) - Osmocom Call Control: a call router with endpoints for [SIP](https://gitea.osmocom.org/cc/osmo-cc-sip-endpoint), [mISDN](https://gitea.osmocom.org/cc/osmo-cc-misdn-endpoint), [SS5](https://gitea.osmocom.org/cc/osmo-cc-ss5-endpoint), [PSTN via Osmo-V5](https://gitea.osmocom.org/cc/osmo-cc-pstn-endpoint), [ALSA](https://gitea.osmocom.org/cc/osmo-cc-alsa-endpoint), [CAS](https://gitea.osmocom.org/cc/osmo-cc-cas-endpoint), [PRI via osmo-e1d](https://gitea.osmocom.org/nt2mku/osmo-cc-e1d-endpoint) and [call recording](https://gitea.osmocom.org/cc/osmo-cc-callrec-endpoint). Library: [libosmo-cc](https://gitea.osmocom.org/cc/libosmo-cc). Hosted on **Osmocom Gitea**.
- [osmo-v5](https://gitea.osmocom.org/retronetworking/osmo-v5) - Open-source implementation of the LE (Local Exchange) side of the ETSI/ITU V5 interface. Hosted on **Osmocom Gitea**.
- [x25-utils](https://gitea.osmocom.org/retronetworking/x25-utils) - User-space tools for the Linux kernel X.25 implementation. Hosted on **Osmocom Gitea**.
- [osmo-amr](https://gitea.osmocom.org/retronetworking/osmo-amr) - USB interface for AMR (Audio Modem Riser) modems, with hardware design files and utilities. Hosted on **Osmocom Gitea**.
- [fax-services](https://gitea.osmocom.org/retronetworking/fax-services) - Collection of fax services for retronetworking. Related: [fax2fedi](https://gitea.osmocom.org/retronetworking/fax2fedi) (telefax to Fediverse gateway). Hosted on **Osmocom Gitea**.
- [Phone_SLIM](https://github.com/GadgetReboot/Phone_SLIM) `[2025-12]` - Open hardware POTS subscriber line interface module (SLIC) for analog telephones.
- [SpanDSP](https://github.com/freeswitch/spandsp) `[2026-12]` - Low-level telephony DSP library: fax (T.30, T.38), modems, DTMF and tone detection. Used by FreeSWITCH and Asterisk.
- [gofaxserver](https://github.com/sagostin/gofaxserver) `[2026-12]` - Multi-tenant Fax over IP server with FreeSWITCH and SpanDSP.
- [Corelatus GTH examples](https://github.com/matthiasl/Corelatus-GTH-example-code) `[2026-11]` - Example code in several languages to control Corelatus GTH E1/T1 and SDH/SONET hardware.
- [RotaryCell](https://github.com/fregacmols/RotaryCell) `[2026-12]` - Battery-powered, fully reversible cellular conversion for classic rotary telephones.
- [BinModem](https://github.com/CasualArclamp/BinModem) `[2026-12]` - Dial-up softmodem in Rust: V.22bis, V.32, V.34, V.42, V.42bis and a V.250 AT interface, with a sound card as the line.

### Minitel & Videotex

- [pynitel](https://github.com/cquest/pynitel) `[2022-05]` - Python library to write Minitel servers and software.
- [PyMinitel](https://github.com/Zigazou/PyMinitel) `[2026-04]` - Python library to control a Minitel from a Linux PC through a serial link.
- [miedit](https://github.com/Zigazou/miedit) `[2024-02]` - Minitel page editor that runs in the browser.
- [MiniPAVI](https://github.com/ludosevilla/minipavi) `[2026-11]` - Videotex access point gateway (PAVI). Connects Minitels to services over WebSocket, telnet or a modem.
- [minigo](https://codeberg.org/noelmrtn/minigo) - Go library to run a Minitel server through V.23 modems and WebSocket. Hosted on **Codeberg**.
- [cristel](https://github.com/cquest/cristel) `[2025-10]` - Videotex server software for the Apple II.
- [NXtel](https://github.com/Threetwosevensixseven/NXtel) `[2026-11]` - Videotex TCP/IP server and client for the ZX Spectrum Next.
- [Minitel-ESP32](https://github.com/iodeo/Minitel-ESP32) `[2025-10]` - Sample code to reuse a Minitel with an ESP32. Related: [Socketel](https://github.com/iodeo/Socketel) (MicroPython portal to Minitel web services).
- [Minitel1B_Hard](https://github.com/eserandour/Minitel1B_Hard) `[2026-11]` - Minitel 1B library for Arduino and ESP32 with HardwareSerial. SoftwareSerial variant: [Minitel1B_Soft](https://github.com/eserandour/Minitel1B_Soft).
- [MinitelOS](https://github.com/Minitel-Hacking-Crew/MinitelOS) `[2026-09]` - Custom operating system for ESP32 that turns a Minitel into a standalone terminal. From the Minitel Hacking Crew.
- [MiniMit](https://github.com/multiplie-fr/minimit) `[2024-02]` - ESP32 board and firmware that connects a Minitel to Wi-Fi services.
- [minitel-native](https://github.com/fabio-d/minitel-native) `[2026-09]` - Software and hardware tools to run native programs on the Minitel CPU.
- [jfdelnero/minitel](https://github.com/jfdelnero/minitel) `[2026-08]` - Code examples for the French Minitel terminal, with a videotex page converter.
- [3615IA](https://github.com/nocomp/3615IA) `[2026-09]` - Gateway that connects a real Minitel to large language models.
- [asterisk-Softmodem](https://github.com/proquar/asterisk-Softmodem) `[2018-08]` - V.23 softmodem application for Asterisk, with Bildschirmtext (BTX) support.
- [btx_modem](https://github.com/Casandro/btx_modem) `[2025-02]` - V.23 modem with the data link layer as an Asterisk application, for BTX terminals.
- [v23](https://github.com/aquila12/v23) `[2017-10]` - V.23 softmodem.
- [Minitel-HA](https://github.com/Mrt0t0/Minitel-HA) `[2026-11]` - Controls Home Assistant from a real Minitel or a web browser in Videotex.
- [ITOMItel](https://github.com/itomistudio/ITOMItel) `[2026-10]` - Raspberry Pi kiosk for a Philips Videotel/Minitel-style terminal on its serial port: shop catalogue, articles and RAI Televideo.
- [lx-composite-to-minitel](https://github.com/lucblender/lx-composite-to-minitel) `[2025-11]` - KiCad project of a Minitel mod that adds a composite video input.
- [minitel (Rust)](https://github.com/plule/minitel) `[2026-10]` - Rust development stack for the Minitel: runs on an ESP32 dongle or a WebSocket server, reads and writes .vdt files.
- [minitel-ef9345-testsuite](https://github.com/fabio-d/minitel-ef9345-testsuite) `[2026-09]` - Test suite for the EF9345/TS9347 Minitel video chip emulation in MAME.

## Satellite Communication

See also: [SDR on ESP32](#sdr-on-esp32) (amateur TV transmitters).

- [Hughes_OneWeb_Monitor](https://github.com/nickvsnetworking/Hughes_OneWeb_Monitor) `[2025-04]` - Hughes OneWeb Terminal Prometheus Exporter
- [SatNOGS](https://gitlab.com/librespacefoundation/satnogs) - Open Source Global Satellite Ground Station Network focused on LEO satellites, from the Libre Space Foundation. Hosted on **GitLab**.
- [gr-leo](https://gitlab.com/librespacefoundation/gr-leo) `[2026-09]` - GNU Radio Out-of-Tree module simulating the telecommunication channel between orbiting satellites and ground stations, from Libre Space Foundation / ESA SDR Makerspace. Hosted on **GitLab**.
- [OpenSN](https://github.com/OpenSN-Library/OpenSN-Library) `[2026-10]` - Open source library for emulating LEO satellite networks. Container-based, 5-10x faster than StarryNet.
- [Satellite-Open-Source](https://github.com/jwwthu/Satellite-Open-Source) `[2026-11]` - Curated collection of open source code and data for satellite communication research.
- [Hypatia](https://github.com/snkas/hypatia) `[2024-05]` - LEO satellite network simulation framework with ns-3 packet-level simulation and CesiumJS visualization. Supports Starlink and Kuiper constellations. Published at ACM IMC 2020.
- [LEOViz](https://github.com/clarkzjw/LEOViz) `[2026-08]` - LEO satellite constellation measurement and visualization tool for Starlink/OneWeb. Grafana/CesiumJS integration. From University of Victoria.
- [GNSS-SDR](https://sourceforge.net/projects/gnss-sdr/) - Open source software-defined GNSS (Global Navigation Satellite Systems) receiver written in C++ and based on GNU Radio. Hosted on **SourceForge**.
- [OAI-5G-NR-NTN](https://github.com/ngkore/OAI-5G-NR-NTN) `[2026-04]` - Deployment guide and configurations for OpenAirInterface 5G NR over Non-Terrestrial Networks using RFsimulator with both GEO and LEO satellite scenarios.
- [starlink-grpc-tools](https://github.com/sparky8512/starlink-grpc-tools) `[2026-11]` - De-facto reference Python toolkit for talking to the SpaceX Starlink user terminal's local gRPC API: stats, history, alerts, Prometheus/InfluxDB exporters.
- [starlink_exporter](https://github.com/clarkzjw/starlink_exporter) `[2026-01]` - Self-contained Prometheus exporter and Grafana stack for Starlink dish telemetry. Companion to LEOViz from the same author.
- [ground-station](https://github.com/sgoudelis/ground-station) `[2026-12]` - Browser-based ground station suite for satellite tracking, SDR reception, hardware control, and telemetry decoding.
- [SGP.NET](https://github.com/parzivail/SGP.NET) `[2026-11]` - C# SGP4 satellite prediction library with TLE loading and coordinate system conversions.
- [svarog](https://github.com/gut-space/svarog-server) `[2026-11]` - Ground station network server for receiving satellite transmissions on VHF, UHF, and more.
- [open5gs-satellite](https://github.com/root-hbx/open5gs-satellite) `[2026-01]` - Open5GS adapted for satellite (NTN) network research.
- [ntn-operators](https://github.com/thc1006/ntn-operators) `[2026-12]` - Kubernetes operators for non-terrestrial networks: satellite ephemeris, ground station lifecycle, and cell management.
- [LeoHoSim_MATLAB](https://github.com/jtlee-97/LeoHoSim_MATLAB_2024) `[2026-05]` - Time-stepped MATLAB simulator for 5G NTN with a 600 km LEO constellation (per 3GPP TR 38.821) and a hybrid handover mechanism for handheld UEs.
- [sdr-o-ran-platform](https://github.com/thc1006/sdr-o-ran-platform) `[2026-04]` - SDR + cloud-native O-RAN research platform for satellite NTN with AI/ML (DRL) optimization and quantum-safe (NIST PQC) cryptography.
- [gr-iridium](https://github.com/muccc/gr-iridium) `[2026-12]` - GNU Radio Iridium burst detector and demodulator. Companion [iridium-toolkit](https://github.com/muccc/iridium-toolkit) `[2026-04]` parses the demodulated frames. From CCC Munich.
- [inmarsat-sniffer](https://github.com/alphafox02/inmarsat-sniffer) `[2026-12]` - Standalone Inmarsat L-band decoder: STD-C EGC and Aero ACARS/ADS-C/CPDLC from a single SDR.
- [ntn-in-a-box](https://github.com/hyavari/ntn-in-a-box) `[2026-12]` - Shapes a network path like a satellite pass (LEO windows, GEO blockages) with tc/netem, to test apps under NTN conditions.
- [ntnkit](https://github.com/hyavari/ntnkit) `[2026-08]` - TypeScript libraries for apps on NTN links: priority queue, byte budgets and pass-aware sending.


- [librespacefoundation/python-satellitetle](https://gitlab.com/librespacefoundation/python-satellitetle) `[2026-06]` - Fetch satellite TLEs from various online sources. Hosted on **GitLab**.
- [librespacefoundation/picobus](https://gitlab.com/librespacefoundation/picobus) `[2026-12]` - 8p pico-satellite deployer. Hosted on **GitLab**.
- [librespacefoundation/pystrf](https://gitlab.com/librespacefoundation/pystrf) `[2026-09]` - Python based radio frequency satellite tracking. Hosted on **GitLab**.
- [satellite-solar-power-budget](https://gitlab.com/librespacefoundation/satellite-solar-power-budget) Hosted on **GitLab**.
- [satnogs-ops](https://gitlab.com/librespacefoundation/satnogs-ops) `[2026-10]` - Repository for tracking SatNOGS Operations Hosted on **GitLab**.
- [open-source-5g-ntn](https://github.com/sabbir-uoulu/open-source-5g-ntn) `[2026-10]` - Reproducible 5G NR NTN testbed: end-to-end GEO satellite attach on OpenAirInterface and Open5GS with an emulated satellite link.
- [meshsat](https://github.com/meshsat/meshsat) `[2026-11]` - Gateway bridging Meshtastic LoRa, Iridium satellite, cellular SMS, APRS and TAK over a Reticulum network.
- [esp32-iridium-modem](https://github.com/johnosullivan/esp32-iridium-modem) `[2026-07]` - ESP32 library for the Iridium satellite network using AT commands.
- [dvbs2](https://github.com/aff3ct/dvbs2) `[2025-09]` - DVB-S2 SDR transceiver powered by AFF3CT and StreamPU.
- [meshsat-android](https://github.com/meshsat/meshsat-android) `[2026-12]` - Standalone Android field gateway bridging Meshtastic LoRa, Iridium satellite, APRS, and SMS.
- [ntn-sionna](https://github.com/Muhammaduazir69/ntn-sionna) `[2026-12]` - GPU-accelerated ray-traced satellite-to-ground channel model for 5G NTN built on NVIDIA Sionna RT.
- [docker-gr-iridium-toolkit](https://github.com/rpatel3001/docker-gr-iridium-toolkit) `[2026-03]` - Dockerized environment for running gr-iridium and iridium-toolkit to capture and decode Iridium bursts.
- [InmarScope](https://github.com/SarahRoseLives/InmarScope) `[2026-09]` - Multi-channel SDR-first Inmarsat decoder. Android AERO decoder from the same author: [PocketAERO](https://github.com/SarahRoseLives/PocketAERO).
- [sdrpp-inmarsatc-demodulator](https://github.com/cropinghigh/sdrpp-inmarsatc-demodulator) `[2025-08]` - Inmarsat-C TDM demodulator plugin for SDR++.
- ⚠️ [DecBGAN](https://github.com/CasualArclamp/DecBGAN-deprecated) `[2026-11]` - Inmarsat BGAN forward-link decoder (ETSI TS 102 744): physical layer, SRCC turbo FEC, bearer control.
- [open-source-5g-ntn-leo](https://github.com/sabbir-uoulu/open-source-5g-ntn-leo) `[2026-10]` - LEO extension of the open-source 5G NR NTN testbed: full satellite pass with live propagation delay and Doppler.
- [SatDump](https://github.com/SatDump/SatDump) `[2026-11]` - Generic satellite data processing software: SDR recording, demodulation and decoding for weather and other satellites.
- [iridium-sniffer](https://github.com/alphafox02/iridium-sniffer) `[2026-12]` - Standalone Iridium satellite burst detector and demodulator in C.
- [OpenNTN](https://github.com/ant-uni-bremen/OpenNTN) `[2026-12]` - Sionna extension with the 3GPP TR 38.811 NTN channel models for dense urban, urban and suburban scenarios.
- [gr-satellites](https://github.com/daniestevez/gr-satellites) `[2026-12]` - GNU Radio decoders for the telemetry of many amateur and research satellites.
- [Gpredict](https://github.com/csete/gpredict) `[2026-12]` - Satellite tracking and orbit prediction application with radio and antenna rotator control.
- [ns3-thz-ntn](https://github.com/Muhammaduazir69/ns3-thz-ntn) `[2026-12]` - ns-3 module for terahertz non-terrestrial networks with satellite, mmWave and O-RAN integration.
- [ntn-cho-framework](https://github.com/Muhammaduazir69/ntn-cho-framework) `[2026-12]` - ns-3 framework for 3GPP Rel-17 conditional handover in LEO satellite networks, with time-to-exit prediction.
- [MOSAIC](https://github.com/lancs-net/MOSAIC) `[2025-09]` - Testbed to combine 5G and LEO satellite links for NTN experiments.
- [Dishylink](https://github.com/DaveyHert/Dishylink) `[2026-12]` - Desktop and browser app for macOS and Windows that monitors the performance and health of a Starlink dish.
- [Raspberry-Downlink](https://github.com/holifo/raspberry-downlink) `[2026-12]` - METEOR-M2 LRPT ground station for Raspberry Pi with live SatDump decoding, a satellite map and a web panel.
- [thaumas](https://github.com/alphafox02/thaumas) `[2026-12]` - FPGA and ARM firmware that turns a Pluto-class SDR into a stand-alone Iridium receiver for SBD and ACARS messages.
- [DATVision](https://github.com/HB9IIU/DATVision) `[2026-11]` - DVB-S and DVB-S2 receiver for RTL-SDR and ADALM-Pluto targeting QO-100 and terrestrial ATV, with spectrum view, video decoding and LAN streaming.

## LPWAN / LoRaWAN

- [The Things Stack](https://github.com/TheThingsNetwork/lorawan-stack) `[2026-12]` - Open-source LoRaWAN Network Server. Powers The Things Network and The Things Industries.
- [ChirpStack](https://github.com/chirpstack/chirpstack) `[2026-12]` - Open-source LoRaWAN Network Server with Class A/B/C, multicast, FUOTA, and MQTT/HTTP integrations. REST proxy: [chirpstack-rest-api](https://github.com/chirpstack/chirpstack-rest-api).
- [chirpstack-packet-multiplexer](https://github.com/chirpstack/chirpstack-packet-multiplexer) `[2026-10]` - Forward Semtech UDP packet-forwarder data to multiple LoRaWAN network servers simultaneously.
- [Helium router](https://github.com/helium/router) `[2026-11]` - LoRaWAN Network Server used by the Helium network, in Erlang.
- [LoRa_Craft](https://github.com/PentHertz/LoRa_Craft) `[2025-11]` - Some Scapy layers and tools to study LoRa PHY and LoRaWAN.
- [lorawan-analyzer](https://github.com/1rabbit/lorawan-analyzer) `[2026-12]` - Real-time LoRaWAN traffic analyzer. Works with any LoRaWAN gateway on any LNS : ChirpStack, TTN, Helium... ChirpStack unlocks additional application-level enrichment.
- [LoRaWAN-SIM](https://github.com/deltazita/LoRaWAN-SIM) `[2026-12]` - A LoRaWAN simulator for confirmed/unconfirmed transmissions and multiple gateways.
- [maverick](https://github.com/antonygiomarxdev/maverick) `[2026-04]` - Offline-first LoRaWAN gateway + network server in a single binary. Runs on Raspberry Pi. No cloud required.
- [ttn-gateway-collector](https://github.com/bertrik/ttn-gateway-collector) `[2026-12]` - Collects data from multiple TTN (v3) gateways for LoRaWAN traffic analysis.
- [nixos-lorawan-gateway](https://github.com/DistRap/nixos-lorawan-gateway) `[2025-09]` - NixOS LoRaWAN Gateway.
- [elora](https://github.com/Orange-OpenSource/elora) `[2026-12]` - An ns-3 module for end-to-end LoRaWAN emulation with real network server stacks.
- [wisevision_lorawan_bridge](https://github.com/wise-vision/wisevision_lorawan_bridge) `[2026-04]` - Streams data from ChirpStack / LoRaWAN gateways straight into ROS 2 topics.
- [chirpstack-basicstation-eu868](https://github.com/furkankayam/chirpstack-basicstation-eu868) `[2026-03]` - ✅ Production-ready ChirpStack v4 LoRaWAN stack with BasicStation gateway support on Docker.
- [lorawan-simulator](https://github.com/emanuele-dedonatis/lorawan-simulator) `[2026-02]` - An open-source LoRaWAN® network simulator to simulate multiple gateways and devices for testing LoRaWAN® applications without physical hardware.
- [LoRaWAN-Basic-Station-RAK831-](https://github.com/WGLabz/LoRaWAN-Basic-Station-RAK831-) `[2025-12]` - LoRa Basics™ Station - The LoRaWAN Gateway Software.
- [heltec-wireless-tracker](https://github.com/lacyberfabrique/heltec-wireless-tracker) `[2025-10]` - Tracker GPS LoRaWAN basé sur Heltec Wireless Tracker (ESP32-S3 + SX1262 + GPS). Transmet en temps réel les coordonnées GPS via LoRaWAN (TTN/ChirpStack) avec affichage sur écran TFT intégré, gestion OTAA persistante et réception downlink pour la distance depuis la gateway.
- [PiWAN](https://github.com/Cosmic-Pulse/PiWAN) `[2026-11]` - An all-in-one gateway solution for Raspberry Pi + LoRaWAN using BasicStation and Grafana.
- [xiao-lora-water-meter](https://codeberg.org/JF002/xiao-lora-water-meter) - Low-power battery operated LoRaWAN pulse counter, intended to be used as a water meter, to monitor the water usage of my house. Hosted on **Codeberg**.
- ⚠️ [~~lorawan~~](https://codeberg.org/hiltsu/lorawan) - This repository contains files and resources for my personal LoRaWAN project. The goal is to build a complete LoRaWAN hardware and software stack covering the field device (node), the gateway, and network management. Hosted on **Codeberg**.
- [uwan](https://codeberg.org/b00bl1k/uwan) - 📶 Uwan Micro LoRaWAN Stack. Hosted on **Codeberg**.
- [lorawan_decode](https://codeberg.org/StephanWaldtmann/lorawan_decode) - Hosted on **Codeberg**.
- [lorawan-weatherbuoy-infographic](https://codeberg.org/pinecone460/lorawan-weatherbuoy-infographic) - infographic about LoRaWAN-connected buoys communicating and measuring oceanic weather data. final project for oceanography 161 (intro to evnironmental monitoring) at the university of washington. Hosted on **Codeberg**.
- [node-red-applications](https://codeberg.org/loralarm/node-red-applications) - Applications for Lora devices done in node-red. LoraLarm.org. Hosted on **Codeberg**.
- [pyLoRa](https://codeberg.org/fab/pyLoRa) - LoRa Transmissions of Gemini or Gopher posts over USB-Stick (serial) in Python3. Hosted on **Codeberg**.
- [seeed-lorawan-kit](https://codeberg.org/Supernova/seeed-lorawan-kit) - Customization of the Seeed LoRaWAN Kit firmware for other sensors. Hosted on **Codeberg**.
- [the-things-stack-docker](https://github.com/xoseperez/the-things-stack-docker) `[2026-11]` - The Things Stack LoRaWAN Network Server (Open Source Edition) on a Raspberry Pi using Docker.
- [lorawan-app-connect](https://github.com/MultiTechSystems/lorawan-app-connect) `[2025-08]` - Default application example mPower application and server API implementation for a distributed LoRaWAN network
- [lorawan-stack-migrate](https://github.com/TheThingsNetwork/lorawan-stack-migrate) `[2026-08]` - Migrate devices from other LoRaWAN Network Servers to The Things Stack
- [utracker](https://codeberg.org/b00bl1k/utracker) - A firmware project based on the uwan library that allows you to create a LoRaWAN device Hosted on **Codeberg**.
- [Orange-ExpLoRer-Kit-for-LoRa](https://github.com/Orange-OpenSource/Orange-ExpLoRer-Kit-for-LoRa) `[2020-06]` - The LoRa® Explorer Kit is a development board powered by Microchip that allows easy and quick prototyping of IoT obje...
- [nrf9151-connectkit](https://github.com/makerdiary/nrf9151-connectkit) `[2026-11]` - Prototyping kit based on the nRF9151 SiP with LTE-M, NB-IoT, NTN, DECT NR+ and GNSS.
- [nrf9160](https://github.com/mdepx/nrf9160) `[2026-09]` - LTE-M, NB-IoT and GPS examples for the nRF9160-DK and nRF9161-DK on the MDEPX RTOS.
- [NBSN95](https://github.com/dragino/NBSN95) `[2026-08]` - Open-source firmware for Dragino NBSN95 NB-IoT sensor node based on STM32 and Quectel BC95-G.
- [gd6-open](https://github.com/ManThink/gd6-open) `[2026-12]` - ESP32-based multi-channel LoRaWAN gateway firmware.
- [rutx-lorawan-gateway](https://github.com/lionelfelix-ssai/rutx-lorawan-gateway) `[2026-05]` - Turns a Teltonika RUTX11 cellular router into an 8-channel LoRaWAN gateway using a RAK7371 USB concentrator.
- [rpi-sim70X0](https://github.com/BUSSE-IS/rpi-sim70X0) `[2026-08]` - PPP network configuration and automation for SIMCom SIM7000 and SIM7070 NB-IoT/LTE-M HATs on Raspberry Pi.
- [chirpstack-concentratord](https://github.com/chirpstack/chirpstack-concentratord) `[2026-12]` - Concentrator HAL daemon for LoRa gateways. Gateway-side forwarder: [chirpstack-mqtt-forwarder](https://github.com/chirpstack/chirpstack-mqtt-forwarder).
- [Leshan](https://github.com/eclipse-leshan/leshan) `[2026-11]` - Eclipse Java library and server for OMA LwM2M device management over cellular IoT (NB-IoT/LTE-M) and other IP bearers.
- ⚠️ [Wakaama](https://github.com/eclipse-wakaama/wakaama) `[2026-05]` - Eclipse C implementation of the OMA LwM2M protocol for constrained devices.
- [Anjay](https://github.com/AVSystem/Anjay) `[2026-12]` - C implementation of the client-side OMA LwM2M protocol from AVSystem. Lighter variant: [Anjay-lite](https://github.com/AVSystem/Anjay-lite).
- [lwm2m-registry](https://github.com/OpenMobileAlliance/lwm2m-registry) `[2026-12]` - Official OMA registry of LwM2M object and resource definitions.
- [chirpstack-gateway-bridge](https://github.com/chirpstack/chirpstack-gateway-bridge) `[2026-10]` - Converts packet-forwarder protocols into Protobuf or JSON over MQTT. Related: [chirpstack-gateway-os](https://github.com/chirpstack/chirpstack-gateway-os) (OpenWrt images), [chirpstack-gateway-mesh](https://github.com/chirpstack/chirpstack-gateway-mesh).
- [lora-rs](https://github.com/lora-rs/lora-rs) `[2026-12]` - LoRa and LoRaWAN crates for end devices in Rust.
- [lorawan-devices](https://github.com/TheThingsNetwork/lorawan-devices) `[2026-12]` - Device repository for LoRaWAN devices: profiles, payload codecs and metadata.
- [signetlabdei/lorawan](https://github.com/signetlabdei/lorawan) `[2026-12]` - ns-3 module for the simulation of LoRaWAN networks.
- [LoRa Basics Modem](https://github.com/Lora-net/SWL2001) `[2026-11]` - Semtech reference LoRaWAN stack for end devices.
- [one_channel_hub](https://github.com/Lora-net/one_channel_hub) `[2026-10]` - Semtech reference packet forwarder and HAL for a LoRaWAN one-channel hub on ESP32.
- [Lora-Wideband-Decoder](https://github.com/persistentcache/Lora-Wideband-Decoder) `[2026-11]` - Self-hosted wideband intercept receiver that decodes Meshtastic, LoRaWAN and MeshCore traffic with an SDR.
- [Orthrus](https://github.com/at0m-b0mb/Orthrus-CardputerAdv) `[2026-11]` - Handheld LoRaWAN security assessment tool for the M5Stack Cardputer-Adv.
- [meshtastic-sniffer](https://github.com/alphafox02/meshtastic-sniffer) `[2026-10]` - Wideband passive Meshtastic LoRa receiver with multi-station fusion and offline PSK recovery.
- [gr-lora_sdr](https://github.com/tapparelj/gr-lora_sdr) `[2026-01]` - GNU Radio LoRa transceiver with a full receiver chain that works at very low SNR. From EPFL.
- [arduino-lorawan](https://github.com/mcci-catena/arduino-lorawan) `[2026-10]` - Arduino library on top of arduino-lmic for The Things Network and other LoRaWAN networks.
- [esxp1302](https://github.com/lora-gateway/esxp1302) `[2026-06]` - 8-channel ESP32 LoRa gateway based on the SX1302.
- [FreeRTOS-LoRaWAN](https://github.com/FreeRTOS/Lab-Project-FreeRTOS-LoRaWAN) `[2026-12]` - Reference implementation of LoRaWAN connectivity on FreeRTOS.
- [STM32LoRaWAN](https://github.com/stm32duino/STM32LoRaWAN) `[2026-12]` - Arduino library for LoRaWAN on the STM32WL series.
- [MKRWAN](https://github.com/arduino-libraries/MKRWAN) `[2026-09]` - Arduino library for LoRaWAN on the MKR WAN boards.
- [CatWAN USB Stick](https://github.com/ElectronicCats/CatWAN_USB_Stick) `[2026-10]` - Open-source LoRa and LoRaWAN USB stick to capture and analyze LoRa packets.
- [lora-serialization](https://github.com/thesolarnomad/lora-serialization) `[2026-03]` - LoRaWAN payload serialization and deserialization library for The Things Network.
- [LMICPP-Arduino](https://github.com/ngraziano/LMICPP-Arduino) `[2026-02]` - C++ rewrite of the LMIC LoRaWAN stack for Arduino.
- [Exploiteers-Wireshark-LoRa](https://github.com/exploiteers/Exploiteers-Wireshark-LoRa) `[2025-10]` - Wireshark plugin that dissects LoRa packets, mostly Meshtastic.
- [lorawan-connection](https://github.com/home-assistant-libs/lorawan-connection) `[2026-12]` - Small, backend-neutral LoRaWAN connection abstraction in Python. From Home Assistant.
- [FreakWAN](https://github.com/antirez/freakwan) `[2026-01]` - Chat network over bare LoRa (no LoRaWAN) with floor routing. From antirez.
- [Loko](https://github.com/tomipiriyev/Loko) `[2026-10]` - Tiny open-hardware GPS tracker with LoRaWAN.
- [ArduLora](https://github.com/NamNamIoT/ArduLora) `[2026-09]` - Arduino-compatible LoRa/LoRaWAN board.
- [lorawan-frequency-plans](https://github.com/TheThingsNetwork/lorawan-frequency-plans) `[2026-07]` - LoRaWAN regional frequency plans used by The Things Stack.
- [MeshCoreSniffer](https://github.com/SarahRoseLives/MeshCoreSniffer) `[2026-12]` - Real-time RTL-SDR sniffer for MeshCore LoRa traffic: group text and adverts.
- [meshtasticd-proxmox](https://github.com/meshtastic/meshtasticd-proxmox) `[2026-11]` - Proxmox VE container template for meshtasticd nodes: simulated nodes that mesh over UDP, or on air with a CH341 LoRa board.
- [Meshtastic](https://github.com/meshtastic/firmware) `[2026-12]` - Official firmware of Meshtastic, an open-source, off-grid LoRa mesh communication system. Clients: [Android](https://github.com/meshtastic/Meshtastic-Android), [Apple](https://github.com/meshtastic/Meshtastic-Apple), [web](https://github.com/meshtastic/web) and [Python CLI](https://github.com/meshtastic/python). Other official tools: [device-ui](https://github.com/meshtastic/device-ui), [protobufs](https://github.com/meshtastic/protobufs), [web-flasher](https://github.com/meshtastic/web-flasher), [Rust library](https://github.com/meshtastic/rust), [network-management-client](https://github.com/meshtastic/network-management-client), [site-planner](https://github.com/meshtastic/meshtastic-site-planner), [Home Assistant integration](https://github.com/meshtastic/home-assistant), [ATAK plugin](https://github.com/meshtastic/ATAK-Plugin), [Arduino library](https://github.com/meshtastic/Meshtastic-arduino) and [MCP server](https://github.com/meshtastic/meshtastic-mcp).
- [MeshCore](https://github.com/meshcore-dev/MeshCore) `[2026-12]` - Lightweight hybrid-routing mesh protocol and firmware for LoRa packet radios. Clients: [meshcore-open](https://github.com/zjs81/meshcore-open) (Flutter); signed over-the-air repeater updates: [meshcore-ota](https://github.com/funkmesh-deutschland/meshcore-ota). Official tools: [meshcore-cli](https://github.com/meshcore-dev/meshcore-cli), [Python bindings](https://github.com/meshcore-dev/meshcore_py), [Home Assistant integration](https://github.com/meshcore-dev/meshcore-ha), [JS library](https://github.com/meshcore-dev/meshcore.js), [map](https://github.com/meshcore-dev/map.meshcore.io) and [web flasher](https://github.com/meshcore-dev/flasher.meshcore.io).
- [ClusterDuck Protocol](https://github.com/ClusterDuck-Protocol/ClusterDuck-Protocol) `[2026-08]` - Firmware for an ad-hoc LoRa mesh of IoT devices, for disaster response when networks are down.
- [LoRaMesher](https://github.com/LoRaMesher/LoRaMesher) `[2026-12]` - Library that implements a distance-vector routing protocol for messages between LoRa nodes.
- [MeshTNC](https://github.com/datapartyjs/MeshTNC) `[2026-10]` - Turns consumer LoRa radios into KISS TNC packet radio modems.
- [Meshpoint](https://github.com/KMX415/meshpoint) `[2026-12]` - Meshtastic and MeshCore base station on a Raspberry Pi with an SX1302/SX1303 8-channel concentrator, with TX/RX and browser messaging.
- [MeshStation](https://github.com/IronGiu/MeshStation) `[2026-08]` - Meshtastic network analyzer and desktop GUI that receives with a simple SDR.
- [meshmarauder](https://github.com/datapartyjs/meshmarauder) `[2025-11]` - LoRa mesh radio pentesting tool.
- [potato-mesh](https://github.com/l5yth/potato-mesh) `[2026-12]` - Federated node dashboard for local Meshtastic, MeshCore and Reticulum communities.
- [meshing-around](https://github.com/SpudGunMan/meshing-around) `[2026-12]` - BBS, games and alert bot scripts for Meshtastic.
- [MeshSense](https://github.com/Affirmatech/MeshSense) `[2025-10]` - Connects to a Meshtastic node over Bluetooth or Wi-Fi and shows live node, signal and traceroute information.
- [contact](https://github.com/pdxlocations/contact) `[2026-12]` - Curses console client for Meshtastic: mesh chat and device configuration from the terminal.
- [meshmap.net](https://github.com/brianshea2/meshmap.net) `[2026-10]` - Map of Meshtastic nodes heard over MQTT.
- [meshtastic-matrix-relay](https://github.com/jeremiah-k/meshtastic-matrix-relay) `[2026-12]` - Relay between a Matrix room and a Meshtastic radio.
- [Remote-Terminal-for-MeshCore](https://github.com/jkingsman/Remote-Terminal-for-MeshCore) `[2026-07]` - Remote client for MeshCore radios with packet capture, store-and-decrypt, bots and MQTT.
- [CoreScope](https://github.com/Kpa-clawbot/CoreScope) `[2026-12]` - MeshCore network analyzer: live packet view, replay, channel decryption, node health and analytics.
- [MeshCoreOne](https://github.com/MeshCore-One/MeshCoreOne) `[2026-12]` - Native MeshCore client for iPhone, iPad and Mac.
- [meshcore-bot](https://github.com/agessaman/meshcore-bot) `[2026-12]` - Extensible utility bot for MeshCore networks.
- [openhop_repeater](https://github.com/openhop-dev/openhop_repeater) `[2026-12]` - MeshCore repeater daemon in Python for Linux hosts with SPI LoRa radios. Library: [openhop_core](https://github.com/openhop-dev/openhop_core).
- [MeshCoreTRX](https://github.com/SarahRoseLives/MeshCoreTRX) `[2026-10]` - Full-duplex MeshCore transceiver for the ADALM-PLUTO SDR.
- [mesh-client](https://github.com/Colorado-Mesh/mesh-client) `[2026-12]` - Desktop client for Meshtastic, MeshCore, Reticulum and MeshCom over BLE, USB serial, TCP and MQTT.
- [meshtastic-map](https://github.com/liamcottle/meshtastic-map) `[2026-06]` - Map of all Meshtastic nodes heard over MQTT.
- [Malla](https://github.com/zenitraM/malla) `[2026-12]` - Web analyzer for Meshtastic networks from MQTT data.
- [stridetastic](https://github.com/0wulf/stridetastic) `[2026-05]` - Extensible observability framework for Meshtastic networks.
- [meshtastic-metrics-exporter](https://github.com/tcivie/meshtastic-metrics-exporter) `[2026-07]` - Exports Meshtastic MQTT data to Prometheus, with Grafana dashboards.
- [LWN-Simulator](https://github.com/UniCT-ARSLab/LWN-Simulator) `[2026-12]` - LoRaWAN node and network simulator that works with a real network server such as ChirpStack.
- [ZephCore](https://github.com/liquidraver/ZephCore) `[2026-12]` - Port of the MeshCore firmware to the Zephyr RTOS.
- [FerrixCore](https://github.com/navmad/FerrixCore) `[2026-12]` - no_std embedded Rust firmware for MeshCore, built on Embassy.
- [MeshCore-mishmesh](https://github.com/burakcan/MeshCore-mishmesh) `[2026-12]` - Standalone companion firmware for MeshCore radios.
- [wadamesh](https://github.com/ALLFATHER-BV/wadamesh) `[2026-12]` - Touch-UI MeshCore firmware for the LilyGo T-Deck and Heltec V4 TFT.
- [MESHtop](https://github.com/HamRadioDude/MESHTop) `[2026-12]` - Desk screen for MeshCore on an ESP32 touch panel or Raspberry Pi: live map and messenger, with CoreScope traffic.
- [meshcoretomqtt](https://github.com/Cisien/meshcoretomqtt) `[2026-10]` - Sends MeshCore debug and packet capture data to MQTT for analysis.
- [Akita Meshtastic-MeshCore Bridge](https://github.com/AkitaEngineering/Akita-Meshtastic-Meshcore-Bridge) `[2026-12]` - Software bridge that relays messages between Meshtastic and MeshCore networks.
- [overmesh](https://github.com/Slofi/overmesh) `[2026-12]` - Self-hosted dashboard for Meshtastic and MeshCore: node map, chat, bot and offline maps.
- [meshinfo](https://github.com/MeshAddicts/meshinfo) `[2026-12]` - Real-time web UI for a regional or private Meshtastic mesh.
- [meshview](https://github.com/meshview/meshview) `[2026-12]` - Real-time monitoring and diagnostics for Meshtastic mesh networks, in Rust.
- [termtastic](https://github.com/acelot/termtastic) `[2026-12]` - Terminal console client for Meshtastic, in Rust.
- [flokk](https://github.com/fiskeben/flokk) `[2026-12]` - Go CLI to administer Meshtastic nodes over serial, TCP or BLE, with an IRC bridge.
- [meshtastic-telegram-gateway](https://github.com/tb0hdan/meshtastic-telegram-gateway) `[2025-11]` - Telegram bot that forwards messages to and from Meshtastic devices.
- [MESH-API](https://github.com/mr-tbot/mesh-api) `[2026-11]` - Off-grid message router, API gateway and MCP server supporting both Meshtastic and MeshCore nodes with cross-network routing.
- [MeshCore-Cardputer-ADV](https://github.com/Stachugit/MeshCore-Cardputer-ADV) `[2026-01]` - Standalone MeshCore firmware for the M5Stack Cardputer ADV with LoRa radio support.
- [MeshZero](https://github.com/s0liton/MeshZero) `[2026-12]` - Native Meshtastic client for the M5Stack CardputerZero with the Cap LoRa-1262.
- [meshcore-zero](https://github.com/unagisan69/meshcore-zero) `[2026-12]` - Standalone MeshCore messaging client for the M5Stack CardputerZero with the SX1262 LoRa cap.
- [Highbridge](https://github.com/Kabifff/Highbridge) `[2026-12]` - Cross-protocol mesh radio client and bridge for Android and desktop interfacing with Meshtastic, MeshCore and Reticulum (RNode) radios.
- [Scooby Deck](https://github.com/5c00byD00/scooby-deck) `[2026-12]` - Dual-mesh firmware for the LilyGO T-Deck Plus running both MeshCore and Meshtastic on a single SX1262 radio.
- [meshcore-sensecap-m2](https://github.com/andyfowler/meshcore-sensecap-m2) `[2026-12]` - MeshCore repeater and observer firmware for the Seeed SenseCAP M2 LoRa gateway (OpenWrt + openHop).
- [LibreTag](https://github.com/jooray/libretag) `[2026-12]` - Open-source encrypted LoRa location tracker tags over MeshCore with Nostr bridges.
- [meshtastic-rust](https://github.com/Peaks2000/meshtastic-rust) `[2026-11]` - Native Rust and GTK4 desktop client for Meshtastic over USB, Wi-Fi/TCP and BLE.
- [MESHCORE-ATAK-Plugin](https://github.com/danielciscoswart/MESHCORE-ATAK-Plugin) `[2026-11]` - ATAK-CIV plugin connecting Android ATAK to a MeshCore LoRa radio over Bluetooth.
- [MeshCore-P4](https://github.com/Skillie-ZA/MeshCore-P4) `[2026-12]` - MeshCore firmware for ESP32-P4 touchscreens (M5Stack Tab5 and Guition JC1060) with a live mesh traffic map.
- [meshcore-meshtastic-ble-bridge](https://github.com/Vilda007/meshcore-meshtastic-ble-bridge) `[2026-11]` - BLE bridge between MeshCore and Meshtastic LoRa networks on a Raspberry Pi with web dashboard and offline queues.
- [meshcore-room-server-extended-multiroom](https://github.com/pmalecek/meshcore-room-server-extended-multiroom) `[2026-12]` - MeshCore room server firmware adding up to 4 sub-rooms on a single node hub.
- [ridgehop](https://github.com/Joaquincuevas/ridgehop) `[2026-12]` - LoRa and Meshtastic RF link planner and MCP server using terrain elevation and ITM propagation modeling.
- [meshcore-loraota](https://github.com/lmartini/meshcore-loraota) `[2026-12]` - MeshCore fork adding direct over-the-air firmware updates over LoRa and battery management for remote repeaters.
- [meshscan-zero](https://github.com/mfiumara/meshscan-zero) `[2026-11]` - Receive-only LoRa scanner and web dashboard for M5Stack CardputerZero decoding MeshCore, Meshtastic and raw LoRa.
- [Chirptenna](https://github.com/sqtactical/chirptenna) `[2026-12]` - Printed PCB antenna generator for LoRa/Meshtastic and 2.4 GHz with openEMS simulation, KiCad/Gerber export and NanoVNA workflow.
- ⚠️ [~~Meshtastic-Zephyr~~](https://github.com/sslange/Meshtastic-Zephyr) `[2026-12]` - Zephyr-native implementation of the Meshtastic firmware.
- [meshtastic-zephyr](https://github.com/kartben/meshtastic-zephyr) `[2026-11]` - Zephyr-native Meshtastic stack for Zephyr-supported boards with a LoRa transceiver.
- [MeshThing](https://github.com/JackT2K/MeshThing) `[2026-12]` - Turns a Spotify Car Thing into a touchscreen Meshtastic client over Bluetooth LE.
- [MeSTalk](https://github.com/the-louie/MeSTalk) `[2026-12]` - MeshCore chat client for the Atari Mega STE, with a stock MeshCore radio on the serial port.
- [OxiMesh](https://github.com/derpyspike/oximesh) `[2026-12]` - `no_std` Rust firmware for ESP32-S3 and nRF52840 LoRa nodes that speaks Meshtastic, MeshCore and Reticulum RNode on one radio.
- [Mesh Unity](https://github.com/Mesh-Unity/MeshUnity) `[2026-12]` - Android app that uses Meshtastic and MeshCore radios at the same time, with a bridge between the two networks.
- [MeshClient](https://github.com/saimw163-maker/MeshClient) `[2026-12]` - Native Meshtastic client for macOS and Android over Bluetooth LE, with a shared C protocol core. Documentation in Russian and English.

## Wi-Fi

See also: [SDR on ESP32](#sdr-on-esp32).

- [openwifi](https://github.com/open-sdr/openwifi) `[2026-11]` - Open-source IEEE 802.11 Wi-Fi baseband on SDR (Xilinx Zynq + AD9361): Linux mac80211 driver and software. The FPGA design is in [openwifi-hw](https://github.com/open-sdr/openwifi-hw).
- [TIP OpenWiFi](https://github.com/Telecominfraproject/wlan-ap) `[2026-12]` - Telecom Infra Project's open, disaggregated Wi-Fi access point firmware, based on OpenWrt. Managed by the cloud controller [uCentral gateway](https://github.com/Telecominfraproject/wlan-cloud-ucentralgw).
- [hostapd](https://w1.fi/hostapd/) - User-space daemon for Wi-Fi access points and authentication servers: WPA2/WPA3, IEEE 802.1X/EAP and RADIUS.
- [gr-ieee802-11](https://github.com/bastibl/gr-ieee802-11) `[2026-05]` - IEEE 802.11 a/g/p OFDM transceiver for GNU Radio.
- [bladeRF-wiphy](https://github.com/Nuand/bladeRF-wiphy) `[2026-10]` - Open-source IEEE 802.11 compatible SDR modem in VHDL for the bladeRF 2.0 micro FPGA.
- [Ferris-on-Air (FoA)](https://github.com/esp32-open-mac/FoA) `[2026-08]` - Experimental open IEEE 802.11 (WLAN) stack in Rust for the ESP32.
- [libwifi](https://github.com/libwifi/libwifi) `[2026-01]` - C library to generate and parse 802.11 frames.
- [vwifi](https://github.com/Raizo62/vwifi) `[2026-11]` - Simulates Wi-Fi (802.11) between virtual machines with mac80211_hwsim interfaces. Useful for Wi-Fi labs without radios.
- [RadAir](https://github.com/sarsdev-tr/RadAir) `[2026-12]` - Offline IEEE 802.11 PHY airtime analyzer and spectrum viewer in Rust.
- [mdlayher/wifi](https://github.com/mdlayher/wifi) `[2026-12]` - Go package for IEEE 802.11 device actions and statistics over nl80211.
- [VirtualAP](https://github.com/ravindu644/VirtualAP) `[2026-12]` - Turns a rooted Android device into a hostapd-powered Wi-Fi access point and OpenWrt router with VPN tunneling and repeater mode.
- [halowscope](https://github.com/alphafox02/halowscope) `[2026-10]` - 2.4 GHz spectrum analyzer streamed over Wi-Fi HaLow (802.11ah) on an ESP32-S3 HaLow module.

### CSI Sensing

- [ESP-CSI](https://github.com/espressif/esp-csi) `[2026-04]` - Espressif's Wi-Fi Channel State Information (CSI) applications for ESP32: indoor positioning and human detection.
- [ESP32-CSI-Tool](https://github.com/StevenMHernandez/ESP32-CSI-Tool) `[2024-07]` - Extracts CSI from ESP32 microcontrollers in active and passive modes.
- [Atheros-CSI-Tool](https://github.com/xieyaxiongfly/Atheros-CSI-Tool) `[2026-01]` - Linux kernel tree that extracts CSI from commercial Atheros 802.11n Wi-Fi cards.
- [Linux 802.11n CSI Tool](https://github.com/dhalperi/linux-80211n-csitool) `[2022-03]` - CSI extraction for the Intel 5300 card, based on iwlwifi. The reference tool of early Wi-Fi sensing research.
- [FeitCSI](https://github.com/KuskoSoft/FeitCSI) `[2025-05]` - CSI extraction tool for Intel 802.11ax (AX200/AX210) cards.
- [CSIKit](https://github.com/Gi-z/CSIKit) `[2026-11]` - Python CSI processing and visualisation tools for Atheros, Intel, Nexmon, ESP32, FeitCSI and PicoScenes formats.
- [router-csi-toolkit](https://github.com/jjjwu/router-csi-toolkit) `[2026-11]` - Capture, analysis and OpenWrt/mt76 tuning scripts for Wi-Fi CSI experiments on the GL-MT6000 router.
- [csiread](https://github.com/citysu/csiread) `[2024-10]` - Fast CSI parser for Intel, Atheros, Nexmon, ESP32 and PicoScenes files.
- [ESPectre](https://github.com/francescopace/espectre) `[2026-12]` - Wi-Fi motion sensing platform for ESP32 with ESPHome, native and Matter frontends. GPLv3, with a commercial licence option.
- [RuView](https://github.com/ruvnet/RuView) `[2026-12]` - Presence detection, vital-sign monitoring and pose estimation from the CSI of commodity Wi-Fi devices, in Rust.
- [RuView Radar Lite](https://github.com/x1958075990h-pixel/RuView_Radar_Lite) `[2026-03]` - Pure Python DSP engine and web UI for ESP32 Wi-Fi CSI sensing, without the Rust and Docker stack of RuView.
- [CSIght](https://github.com/joelewis012/CSIght) `[2026-07]` - Wi-Fi CSI radar for Flipper Zero and ESP32: motion, presence and proximity detection.
- [WiFi-CSI-Sensing-Benchmark](https://github.com/xyanchen/WiFi-CSI-Sensing-Benchmark) `[2023-11]` - SenseFi: PyTorch benchmark of deep-learning models on public Wi-Fi CSI sensing datasets.
- [WIFI_CSI_based_HAR](https://github.com/Retsediv/WIFI_CSI_based_HAR) `[2026-07]` - Human activity recognition from Wi-Fi CSI with deep-learning models.
- [WiFi-CSI-Human-Pose-Detection-V2](https://github.com/euaziel/-WiFi-CSI-Human-Pose-Detection-V2) `[2026-09]` - Camera-free human pose estimation from Wi-Fi CSI with deep learning.
- [Awesome-WiFi-CSI-Sensing](https://github.com/NTUMARS/Awesome-WiFi-CSI-Sensing) `[2025-07]` - List of papers, datasets and tools for Wi-Fi CSI sensing.
- [ESP-PPB](https://github.com/jonathanmuller/esp-ppb) `[2026-03]` - Wireless ESP32-C3 Wi-Fi CSI synchronization platform that phase-locks multiple nodes over the air using Wi-Fi FTM and a VCTCXO to sub-PPB accuracy.
- [Tab5-Monster-C5-CSI-Human-Sensing](https://github.com/skizzophrenic/Tab5-Monster-C5-CSI-Human-Sensing) `[2026-11]` - Passive Wi-Fi CSI presence, motion and breathing sensing firmware for M5Stack Tab5 with M5MonsterC5.

## Protocols

### ASN1-based, S1AP/NGAP

- [asn1c](https://gitea.osmocom.org/osmocom/asn1c) - asn1c (Lev Walkin) extended with features required by MAP/TCAP. Hosted on **Osmocom Gitea**.
- [5g-ngap](https://github.com/sigscale/5g-ngap) `[2023-06]` - NG Application Protocol (NGAP) (3GPP TS 38.413).
- [Pycrate](https://github.com/pycrate-org/pycrate) `[2026-12]` - A Python library to ease the development of encoders and decoders for various protocols and file formats, especially telecom ones. Provides an ASN.1 compiler and a CSN.1 runtime.
- [pycrate-rs](https://github.com/EFForg/pycrate-rs) `[2025-07]` - Rust telecom protocol parser generated from pycrate. From the EFF (Rayhunter project).
- [bazel-pycrate](https://github.com/ravens/bazel-pycrate) `[2023-07]` - A bazel-based pycrate ready jupyter notebook env
- [hampi](https://github.com/gabhijit/hampi) `[2026-09]` - The Goal of this project is to implement an ASN.1 Compiler in Rust which can generate Rust bindings for different ASN.1 specifications.
- [Eclipse Titan TTCN-3 (core)](https://gitlab.eclipse.org/eclipse/titan/titan.core/) `[2026-12]` - Open source TTCN-3 compiler and runtime from Ericsson/Eclipse, with built-in ASN.1 BER/PER/XML codecs. Used for telecom protocol conformance testing. Hosted on **GitLab (Eclipse)**.
- [oxirush-ngap](https://github.com/linouxis9/oxirush-ngap) `[2026-12]` - Rust codec for 5G NGAP (TS 38.413), generated from the 3GPP ASN.1: typed IEs by name, message checks with their causes, and JSON trees.
- [oxirush-s1ap](https://github.com/linouxis9/oxirush-s1ap) `[2026-12]` - Rust codec for LTE S1AP (TS 36.413), generated from the 3GPP ASN.1 like oxirush-ngap.
- [oxirush-aper](https://github.com/linouxis9/oxirush-aper) `[2026-12]` - Aligned PER (X.691) runtime and generator in Rust behind oxirush-ngap and oxirush-s1ap.
- [ASN1-Definitions](https://github.com/handymenny/ASN1-Definitions) `[2026-06]` - S1AP, NGAP, LTE and NR RRC ASN.1 definitions extracted from Wireshark.
- [3gpp-specs-in-json](https://github.com/proj3rd/3gpp-specs-in-json) `[2026-12]` - 3GPP ASN.1 specifications converted to lib3rd-readable JSON.
- [asn1c](https://github.com/vlm/asn1c) `[2026-06]` - The original open-source ASN.1 compiler for C. Base of the forks used by OAI, free5GC and Open5GS.
- [ASN1SCC](https://github.com/esa/asn1scc) `[2026-12]` - ASN.1 compiler for embedded systems that generates C and Ada. From the European Space Agency.
- [asn1tools](https://github.com/eerimoq/asn1tools) `[2026-09]` - Python ASN.1 parser and codec for BER, DER, JER, OER, PER, UPER and XER, with a C source generator for OER and UPER.
- [rasn](https://github.com/librasn/rasn) `[2026-11]` - Safe `#[no_std]` ASN.1 codec framework in Rust with BER, CER, DER, OER, PER/UPER and JER codecs and a compiler for ASN.1 modules.

### NAS 4G/5G and Milenage

- [nas-models](https://github.com/UnifyAir/nas-models) `[2026-11]` - 5G NR Nas Models
- [mts-nas](https://github.com/ericsson-mts/mts-nas) `[2023-04]` - Project to decode/encode Non-Access Stratum (NAS) protocol.
- [LTE-security](https://fabricioapps.blogspot.com/2012/05/lte-security.html) - a Windows application that implements all the security procedures for LTE referred in Annex A and Annex B of 3GPP 33.401. Last update in 2020, direct [link](https://www.dropbox.com/s/adpa2yuac99riqt/LTE%20Security%203.3.zip?dl=0)
- [milenage](https://github.com/emakeev/milenage) `[2020-10]` - Go implementation of milenage ciphers.
- [nas-5gs](https://github.com/hzane/nas-5gs) `[2020-02]` - Routines for Non-Access-Stratum (NAS) protocol for NAS-NR(5GS).
- [oxirush-nas](https://github.com/linouxis9/oxirush-nas) `[2026-12]` - Rust codec for 5GS and EPS NAS (TS 24.501, TS 24.301): decode, build, validate and protect messages, with JSON trees. From Valentin D'Emmanuele - France.
- [CryptoMobile](https://github.com/P1sec/CryptoMobile) `[2023-01]` - C implementations with Python bindings for mobile network cryptographic algorithms (Milenage, TUAK, Kasumi, SNOW, ZUC). From P1 Security.
- [milenage (Go)](https://github.com/wmnsk/milenage) `[2025-05]` - MILENAGE algorithm implementation in Go for 3G/4G/5G AKA authentication.
- [oxirush-security](https://github.com/linouxis9/oxirush-security) `[2026-12]` - 5GS and EPS security in Rust: MILENAGE, key derivation, NIA/NEA and EIA/EEA (SNOW 3G, AES, ZUC) and SUCI concealment. Companion to oxirush-nas.

### GTP/PFCP

- [Kernel GTP-U](https://osmocom.org/projects/linux-kernel-gtp-u) - This is an implementation of the GTP-U (user plane) inside the Linux kernel.
- [go-gtp](https://github.com/wmnsk/go-gtp) `[2026-10]` - Package gtp provides simple and painless handling of GTP(GPRS Tunneling Protocol), implemented in the Go Programming Language.
- [go-pfcp](https://github.com/wmnsk/go-pfcp) `[2026-11]` - PFCP(Packet Forwarding Control Protocol) is a signaling protocol used in mobile networking infrastructure(LTE EPC, 5GC) to realize CUPS architecture(Control and User Plane Separation, not a printing system) defined in 3GPP TS29.244.
- [gtplib](https://github.com/travelping/gtplib) `[2025-09]` - Erlang GTPv1/GTPv2 library.
- [gtpv2](https://github.com/blorticus/gtpv2) `[2021-09]` - GPRS Tunneling Protocol Library for golang.
- [scapy-gtp](https://github.com/secdev/scapy/blob/master/scapy/contrib/gtp.py) `[2026-12]` - Scapy (A interactive packet manipulation program) GTP layer. Spec: 3GPP TS 29.060 and 3GPP TS 29.274. Some IEs: 3GPP TS 24.008.
- [gtp_dialer](https://github.com/fasferraz/gtp_dialer) `[2025-11]` - GTPv1/GTPv2 Dialer
- [nwGTPv2](https://sourceforge.net/projects/nwgtpv2/) - Free and open source implementation of eGTP (GTPv2) control plane, supporting S11, S5, S8 EPC interfaces. Also provides nwEPC SAE-Gateway framework. Hosted on **SourceForge**.
- [pfcpsim](https://github.com/omec-project/pfcpsim) `[2026-12]` - PFCP client simulator for UPF testing. From the SD-Core/OMEC project.
- [pfcplib](https://github.com/travelping/pfcplib) `[2024-06]` - Erlang library for encoding/decoding PFCP frames per 3GPP TS 29.244. From Travelping.
- [OpenGGSN](https://sourceforge.net/projects/ggsn/) - Open source Gateway GPRS Support Node (GGSN) with SGSN emulator for core network testing. Maintained within Osmocom. Hosted on **SourceForge**.
- [NextMN go-pfcp-networking](https://github.com/nextmn/go-pfcp-networking) `[2026-10]` - PFCP networking functionalities on top of go-pfcp. From the NextMN project.
- [libosmo-pfcp](https://gitea.osmocom.org/osmocom/libosmo-pfcp) - C library for PFCP protocol encoding/decoding and session endpoint management. Hosted on **Osmocom Gitea**.
- [gtp-load-gen](https://gitea.osmocom.org/cellular-infrastructure/gtp-load-gen) - High-performance GTP-U load generator using Linux io_uring. Hosted on **Osmocom Gitea**.
- [gtp-rs](https://github.com/ErvinsK/gtp-rs) `[2025-12]` - Pure Rust implementation of 3GPP GTP (GTPv1 and GTPv2) protocols.
- [oxirush-gtp-u](https://github.com/linouxis9/oxirush-gtp-u) `[2026-12]` - GTPv1-U codec in Rust (TS 29.281, TS 38.415) with a Tokio endpoint, a test UPF, Linux TUN routing and an eBPF fast path.
- [free5gc gtp5g-tracer](https://github.com/free5gc/gtp5g-tracer) `[2025-10]` - Debug gtp5g kernel module using eBPF. From the free5GC project.
- [rs-pfcp](https://github.com/xandlom/rs-pfcp) `[2026-12]` - Rust implementation of the PFCP protocol (3GPP TS 29.244), modeled on go-pfcp. Includes an interop test harness against the Go reference.
- [gopacket-gtp](https://github.com/nextmn/gopacket-gtp) `[2026-08]` - Patch for gopacket fixing serialization of GTP Extension Headers. From the NextMN project.
- [simple_pfcp_client](https://github.com/s5uishida/simple_pfcp_client) `[2026-08]` - Minimal PFCP client useful for poking at UPFs and validating PFCP exchanges during 5GC labs.


- [gtp_u_edp](https://github.com/travelping/gtp_u_edp) `[2018-06]` - GTPv1-U Proxy.
- [iptables_ext_gtp](https://github.com/herlesupreeth/iptables_ext_gtp) `[2017-10]` - iptables extension for gtp encap and decap.
- [gtp_u_kmod](https://github.com/travelping/gtp_u_kmod) `[2023-10]` - GTPv1-U Erlang interface process for Kernel Datapath.
- [osmo-uecups](https://gitea.osmocom.org/cellular-infrastructure/osmo-uecups) - Osmocom UE/MME/SGW/SGSN side GTP-U Implementation with control/user plane separation. Hosted on **Osmocom Gitea**.
- [libgtpnl](https://gitea.osmocom.org/cellular-infrastructure/libgtpnl) - netlink library for Linux kernel GTP code. Hosted on **Osmocom Gitea**.
- [cisco_pfcp](https://github.com/dufourgilles/cisco_pfcp) `[2026-03]` - Wireshark PFCP decoder updated with Cisco CUPS-specific IEs.
- [pfcp_packet_generator](https://github.com/cem8kaya/pfcp_packet_generator) `[2026-10]` - Generates realistic PFCP traffic for 5G core tests.
### SCTP

- [sctp](https://github.com/ishidawataru/sctp) `[2025-11]` - Stream Control Transmission Protocol (SCTP) in Go.
- [usrsctp](https://github.com/sctplab/usrsctp) `[2026-11]` - This is a userland SCTP stack supporting FreeBSD, Linux, Mac OS X and Windows.
- [PySCTP](https://github.com/P1sec/pysctp) `[2026-02]` - PySCTP - SCTP bindings for Python.
- [MTS: Multiprotocol Test Tool](https://github.com/ericsson-mts/mts) `[2023-11]` - MTS (Multi-protocol Test Suite) is a multi-protocol testing tool specially designed for telecom IP-based architectures (see above "Features" section for more details).
- [scapy-sctp](https://github.com/secdev/scapy/blob/master/scapy/layers/sctp.py) `[2026-12]` - Scapy (A interactive packet manipulation program) SCTP layer.
- [ellora](https://github.com/gabhijit/ellora/) `[2023-11]` - Rust SCTP Toolkit. The Goal of this project is to make safe bindings for Linux SCTP stack that can be used within Rust's `async` ecosystem.
- [oxirush-sctp](https://github.com/linouxis9/oxirush-sctp) `[2026-11]` - Async Rust API for the Linux kernel SCTP stack on Tokio, forked from ellora's sctp-rs.
- [sctplb](https://github.com/omec-project/sctplb) `[2026-12]` - SCTP Load Balancer for 5G core networks. From the SD-Core/OMEC project.
- [sctp-go](https://github.com/thebagchi/sctp-go) `[2026-11]` - SCTP library for Go using native kernel sockets.
- [go-sctp](https://github.com/georgeyanev/go-sctp) `[2026-09]` - Go SCTP implementation with net-package-style Dial/Listen API.
- [node-lksctp](https://github.com/onomondo/node-lksctp) `[2026-12]` - Node.js SCTP bindings based on the Linux kernel SCTP stack (lksctp). From Onomondo.
- [packetdrill (nplab)](https://github.com/nplab/packetdrill) `[2026-12]` - packetdrill network stack test tool with SCTP and UDP-Lite support, from the FH Münster SCTP team.
- [dcsctp](https://github.com/webrtc/dcsctp) `[2026-12]` - SCTP implementation for WebRTC data channels, from the WebRTC project.
- [sctplib](https://github.com/dreibh/sctplib) `[2026-12]` - User-space SCTP implementation. Related: [socketapi](https://github.com/dreibh/socketapi), [tsctp](https://github.com/dreibh/tsctp) test tool.
- [sctp-proto](https://github.com/algesten/sctp-proto) `[2026-12]` - Sans-IO SCTP implementation in Rust.
- [lksctp-tools](https://github.com/sctp/lksctp-tools) `[2026-10]` - Linux kernel SCTP user-space library (libsctp) and test tools.
- [nerva](https://github.com/praetorian-inc/nerva) `[2026-12]` - Fast service fingerprinting CLI for 170+ protocols over TCP, UDP and SCTP. From Praetorian.

### VoWiFi/VoLTE

See also: [SBC, IMS](#sbc-ims).

- [SWu-IKEv2](https://github.com/fasferraz/SWu-IKEv2) `[2026-04]` - SWu client emulator in Python that establishes an IKEv2/IPSec tunnel with an ePDG, implementing both control plane (IKEv2) and user plane (IPSec).
- [osmo-epdg](https://gitea.osmocom.org/erlang/osmo-epdg) - Implement an ePDG with an embedded AAA server. osmo-ePDG also requires a modified [strongswan-epdg](https://gitea.osmocom.org/ims-volte-vowifi/strongswan-epdg). Hosted on **Osmocom Gitea**.
- [ims-client](https://gitea.osmocom.org/septs/ims-client) - IMS client with SWu (VoWiFi) protocol in PHP. Hosted on **Osmocom Gitea**.
- [NWu-Non3GPP-5GC](https://github.com/fasferraz/NWu-Non3GPP-5GC) `[2024-09]` - NWu IKEv2/IPSec dialer for 5GC N3IWF (Non-3GPP Interworking Function). From the author of eNB s1 emulator and gtp_dialer.
- [GBA_ME](https://github.com/fasferraz/GBA_ME) `[2023-10]` - Generic Bootstrapping Architecture (GBA) ME emulator in Python. From fasferraz.
- [vowifi-epdg-scanning](https://github.com/sbaresearch/vowifi-epdg-scanning) `[2026-10]` - VoWiFi ePDG scanning toolkit and dataset from SBA Research, used to enumerate and probe operator ePDG endpoints worldwide.
- [vowifi-sms](https://github.com/dmitzsaz/vowifi-sms) `[2025-10]` - Go-based VoWiFi (IMS/ePDG) client capable of registering to a carrier IMS over Wi-Fi and receiving SMS without an active mobile connection.
- [carrier_wifi_http_server](https://github.com/herlesupreeth/carrier_wifi_http_server) `[2023-03]` - Server hosting the carrier certificate used by handsets to encrypt the IMSI when authenticating to WLAN (Hotspot 2.0) and ePDG (VoWiFi).
- [free5gc/ike](https://github.com/free5gc/ike) `[2026-10]` - free5GC's standalone IKEv2 implementation used by N3IWF/TNGF. Reusable as a Go IKE library outside free5GC.
- [vowifi_gateway](https://github.com/pagecat/vowifi_gateway) `[2026-08]` - VoWiFi-to-SIP gateway with voice and SMS support, needing only a Linux server and a PC/SC card reader.
- [shannon-ims](https://github.com/deeeeeeeeap/shannon-ims) `[2026-11]` - Go-based SWu/IMS stack for cellular modems with VoWiFi registration and IMS-AKA.
- [vectorcore-ePDG](https://github.com/vectorcore-mobile/vectorcore-ePDG) `[2026-12]` - Full ePDG implementation in Go for VoWiFi calling with an eBPF GTP-U dataplane.
- [VectorCore AAA](https://github.com/vectorcore-mobile/vectorcore-aaa) `[2026-12]` - 3GPP AAA server in Erlang for non-3GPP access (SWm, SWx, STa, S6b), used with vectorcore-ePDG.
- [ims-go](https://github.com/damonto/ims-go) `[2026-12]` - Go implementation of the VoWiFi and VoLTE client side.
- [node-ikev2](https://github.com/hyavari/node-ikev2) `[2026-09]` - IKEv2 (RFC 7296) packet parser and serializer for Node.js, written in TypeScript.


### Diameter

- [diameter](https://github.com/mensonen/diameter) `[2026-12]` - A diameter stack implementation written in python.
- [go-diameter](https://github.com/fiorix/go-diameter) `[2026-11]` - Package go-diameter is an implementation of the Diameter Base Protocol RFC 6733 and a stack for the Go programming language.
- [jdiameter](https://github.com/RestComm/jdiameter/) `[2024-01]` - RestComm jDiameter provides an Open Source Java implementation of the Diameter standard for Authentication, Authorization, and Accounting (AAA).
- ⚠️ [diafuzzer](https://github.com/Orange-OpenSource/diafuzzer) `[2019-10]` - Diameter fuzzer, based on specifications of Diameter applications following rfc 3588 / 6733 from Orange.
- [bromelia](https://github.com/heimiricmr/bromelia) `[2024-05]` - A Python micro framework for building Diameter protocol applications.
- [freeDiameter](http://www.freediameter.net/) - Open source implementation of the Diameter protocol (RFC 6733). Extensible platform for AAA with modular architecture. Also available on [GitLab (Eurecom)](https://gitlab.eurecom.fr/oai/freediameter).
- [Open Diameter](https://sourceforge.net/projects/diameter/) - Open source C++ implementation of the Diameter protocol, licensed under GPLv2/LGPLv2. Hosted on **SourceForge**.
- [eradius](https://github.com/travelping/eradius) `[2026-11]` - Erlang RADIUS server framework. From Travelping.
- [prometheus_diameter_collector](https://github.com/travelping/prometheus_diameter_collector) `[2026-12]` - Diameter Prometheus.io collector for monitoring Diameter signaling. From Travelping.
- [xk6-diameter](https://github.com/lwlee2608/xk6-diameter) `[2025-10]` - k6 extension for Diameter protocol load testing. Written in Go.
- [diameter-rs](https://github.com/lwlee2608/diameter-rs) `[2026-10]` - Rust implementation of the Diameter Protocol (RFC 6733).
- [SigScale RADIUS](https://github.com/sigscale/radierl) `[2026-11]` - RADIUS protocol stack for Erlang with EAP and DIAMETER transport support. Part of the SigScale telecom stack.
- [quarkus-jdiameter](https://github.com/quarkiverse/quarkus-jdiameter) `[2026-11]` - Quarkus extension adding Diameter protocol support, based on jDiameter.
- [VolkDS/diameter](https://github.com/VolkDS/diameter) `[2026-12]` - Implementation of the Diameter Base Protocol (RFC 6733) for C++.
- [blorticus-go/diameter](https://github.com/blorticus-go/diameter) `[2026-03]` - Diameter protocol implementation for Golang.
- [sparta-diameter](https://github.com/sipgate/sparta-diameter) `[2026-12]` - RFC 6733 Diameter protocol implementation in Java 17, from sipgate.
- [VectorCore DRA](https://github.com/vectorcore-mobile/vectorcore-dra) `[2026-08]` - Diameter Routing Agent (DRA) for LTE networks.

### SS7/SIGTRAN

See also: [SS7](#ss7) in Interconnect.

- [go-m3ua](https://github.com/wmnsk/go-m3ua) `[2026-12]` - Package m3ua provides easy and painless handling of M3UA protocol in pure Golang.
- [go-sccp](https://github.com/wmnsk/go-sccp) `[2026-12]` - Package sccp provides simple and painless handling of SCCP(Signaling Connection Control Part) in SS7/SIGTRAN stack, implemented in the Go Programming Language.
- [libosmo-sccp-legacy](https://gitea.osmocom.org/osmocom/libosmo-sccp-legacy) - Currently maintained software should use libosmo-sigtran instead. Hosted on **Osmocom Gitea**.
- [libosmo-sccp](https://gitea.osmocom.org/osmocom/libosmo-sccp) - SCCP + SIGTRAN (SUA/M3UA) libraries as well as OsmoSTP. Hosted on **Osmocom Gitea**.
- [asn1-ss7](https://gitea.osmocom.org/cellular-infrastructure/asn1-ss7) - ITU/ETSI/3GPP ASN1 files for TCAP, ROS, MAP and CAP. Hosted on **Osmocom Gitea**.
- [osmo_ss7](https://gitea.osmocom.org/erlang/osmo_ss7) - Erlang implementation of M2UA/M3UA/MTP3/SCCP/ISUP codec + utils. Hosted on **Osmocom Gitea**.
- [osmo_map](https://gitea.osmocom.org/erlang/osmo_map) - Erlang implementation of TCAP/MAP. Hosted on **Osmocom Gitea**.
- [osmo_sccp](https://gitea.osmocom.org/erlang/osmo_sccp) - Erlang implementation of SCCP (ITU-T Q.71x). Hosted on **Osmocom Gitea**.
- [go-tcap](https://github.com/wmnsk/go-tcap) `[2026-12]` - Package tcap provides simple and painless handling of TCAP(Transaction Capabilities Application Part) in SS7/SIGTRAN protocol stack.
- [gsmap](https://github.com/fkgi/gsmap) `[2026-12]` - Go implementation of MAP, TCAP, SCCP and xUA (SIGTRAN) protocols.
- [openss7](http://www.openss7.org/) - An opensource development project (called OpenSS7) to provide a robust and GPL'ed SS7, SIGTRAN, ISDN and VoIP stack for Linux and other UN*X operating systems.
- [Extended jSS7](https://github.com/PAiC-team/Extended-jSS7) `[2023-07]` - Extended Java SS7 stack with MTP2/MTP3, ISUP, SCCP, TCAP, CAMEL (Phase I-IV) and MAP. Supports SIGTRAN (SCTP/M3UA) over IP.
- [signerl](https://gitea.osmocom.org/erlang/signerl/) - Erlang SS7 TCAP/MAP implementation. Originally from Motivity, continued within the Osmocom project. Hosted on **Osmocom Gitea**.
- [SigScale TCAP](https://github.com/sigscale/tcap) `[2026-07]` - SS7 Transaction Capabilities Application Part (TCAP) protocol stack in Erlang, used by MAP and CAP applications in mobile operator networks.
- [SigScale CSE](https://github.com/sigscale/cse) `[2026-11]` - Custom (CAMEL) Service Environment in Erlang. Part of the SigScale SS7 stack.
- [SigScale GTT](https://github.com/sigscale/gtt) `[2026-02]` - Global Title Translation (GTT) in Erlang. Part of the SigScale SS7 stack.
- [SigScale M3UA](https://github.com/sigscale/m3ua) `[2026-09]` - SIGTRAN M3UA protocol stack in Erlang. Part of the SigScale SS7 stack with companion [SCCP](https://github.com/sigscale/sccp), [MAP](https://github.com/sigscale/map), [CAP](https://github.com/sigscale/cap), and [INAP](https://github.com/sigscale/inap) modules.
- [osmo-dia2gsup](https://gitea.osmocom.org/erlang/osmo_dia2gsup) - Diameter-to-GSUP inter-working function in Erlang. Bridges Diameter-based AAA with Osmocom GSUP protocol. Hosted on **Osmocom Gitea**.
- [osmo_cap](https://gitea.osmocom.org/erlang/osmo_cap) - CAMEL Application Part (CAP) implementation in Erlang. Hosted on **Osmocom Gitea**.
- [libosmo-asn1-tcap](https://gitea.osmocom.org/ss7-in-c/libosmo-asn1-tcap) - TCAP message decoding library in C, generated from ASN.1. Hosted on **Osmocom Gitea**.
- [m3ua-testtool](https://gitea.osmocom.org/nplab/m3ua-testtool) - M3UA conformance tests from nplab (Michael Tüxen). Hosted on **Osmocom Gitea**.
- Additional RestComm sub-projects: [load-balancer](https://github.com/RestComm/load-balancer), [sctp](https://github.com/RestComm/sctp), [jain-slee.diameter](https://github.com/RestComm/jain-slee.diameter), [charging-server](https://github.com/RestComm/charging-server), [jain-slee.ss7](https://github.com/RestComm/jain-slee.ss7)

### Dataplane acceleration

- [fastswan](https://github.com/acassen/fastswan) `[2026-11]` - Linux Kernel XFRM/IPsec offload via eBPF/XDP. Relevant for mobile core SWu/N3IWF tunnels. From the gtp-guard/keepalived author.
- [xdp-fwd](https://github.com/acassen/xdp-fwd) `[2026-03]` - XDP Forwarding suite for high-performance packet processing via eBPF/XDP. From the gtp-guard/keepalived author.
- [socket-takeover](https://github.com/acassen/socket-takeover) `[2023-11]` - Live socket transfer between processes, engineered for zero-downtime upgrades of dataplane services such as gtp-guard.
- [fpp-vpp](https://github.com/travelping/fpp-vpp) `[2026-04]` - Foundation library used by Travelping's VPP-based subprojects (upg-vpp etc.) for VPP-based fastpath telco services.
- ⚠️ [Ligato](https://github.com/ligato/vpp-agent) `[2025-04]` - Controlplane agent for FD.io VPP
- [FD.io](https://fd.io) - FD.io is a vector processing engine (VPP). VPP processes a number of packets in parallel instead of one at a time thus significantly improving packet throughput.
- [OVS](http://www.openvswitch.org) - Open vSwitch is a production quality, multilayer virtual switch licensed under the open source Apache 2.0 license.
- [DPDK](https://www.dpdk.org) - DPDK is the Data Plane Development Kit that consists of libraries to accelerate packet processing workloads running on a wide variety of CPU architectures. [Vista Creek (FPGA-based baseband accelerator)](https://www.intel.com/content/www/us/en/wireline/products/programmable/applications/nfv.html) support has been added to [DPDK](https://doc.dpdk.org/guides/bbdevs/fpga_lte_fec.html).
- [MoonGen](https://github.com/emmericp/MoonGen) `[2025-11]` - Fully scriptable high-speed packet generator built on DPDK and LuaJIT, able to saturate 10G links with 64-byte packets on a single core.
- [librtpsynth](https://github.com/sippy/librtpsynth) `[2026-11]` - High-performance C library for generating and synthesizing RTP packet streams. From Sippy Software.
- [vpp-plugin-rs](https://github.com/rshearman/vpp-plugin-rs) `[2026-12]` - Framework for writing VPP plugins in Rust.

### Others

- [CSDR](https://github.com/simonyiszk/csdr) `[2024-02]` - csdr is a command line tool to carry out DSP tasks for Software Defined Radio.
- [DiagLibrary](https://github.com/sanjaywave/DiagLibrary) `[2016-08]` -  a JNI library that implement a DIAG protocol parser under C code to be used under Android or Linux.
- [5G Trace visualizer](https://github.com/telekom/5g-trace-visualizer) `[2023-08]` - DT set of Python scripts allow you to convert pcap, pcapng or pdml 5G protocol traces (Wireshark, tcpdump, ...) into SVG sequence diagrams.
- [sigshark](https://github.com/2b-as/sigshark) `[2026-01]` - Sigshark makes working with SS7 TCAP (MAP/CAP) and Diameter signaling pcap files easier. Its features include "flattening" (putting each SCTP chunk in its own packet) and transaction sorting/grouping.
- ⚠️ [ipccdownloader](https://github.com/mrlnc/ipcc-downloader) `[2025-03]` - Download IPCC Carrier Profiles
- [4g-speed](https://github.com/jake-cryptic/4g-speed) `[2021-10]` - 4G Theoretical Speed Calculator | FDD & TDD Support
- [MCC_MNC](https://github.com/P1sec/MCC_MNC) `[2026-09]` - Accurate MCC/MNC data as JSON and Python dicts, providing MNO public information. From P1 Security.
- [phonenumber-normalizer](https://github.com/telekom/phonenumber-normalizer) `[2026-07]` - Phone number normalization to E.164 and national formats in Go. From Deutsche Telekom.
- [OpenAPI-Dissector](https://github.com/telekom/OpenAPI-Dissector) `[2025-10]` - Experimental Wireshark dissector generator from OpenAPI specs, useful for 5G SBI protocol analysis. From Deutsche Telekom.
- [RLS-wireshark-dissector](https://github.com/nextmn/RLS-wireshark-dissector) `[2026-08]` - Wireshark dissector for the Radio Link Simulation Protocol from UERANSIM. From NextMN.
- [gsmtapv3](https://gitea.osmocom.org/peremen/gsmtapv3) - GSMTAPv3 specification proposal and reference code for next-generation cellular packet capture format. Hosted on **Osmocom Gitea**.
- [osmo-gsm-shark](https://gitea.osmocom.org/nhofmeyr/osmo-gsm-shark) - Network trace tool that summarizes mobile network activity from pcap captures. Hosted on **Osmocom Gitea**.
- [IoT-SAFE-APDU-library](https://github.com/Orange-OpenSource/IoT-SAFE-APDU-library) `[2021-07]` - APDU library to communicate with a GSMA IoT SAFE applet ( https://www.gsma.com/iot/iot-safe)
- [bg96](https://github.com/fasferraz/bg96) `[2023-10]` - IoT Quectel BG96 AT Command tool
- [rainy](https://github.com/s5uishida/rainy) `[2023-09]` - rainy - a tiny tool for iot data collection and monitoring
- ⚠️ [xr-telemetry-m2m-web](https://github.com/cisco/xr-telemetry-m2m-web) `[2016-07]` - A small web app to explore the IOS-XR internal data model, for streaming telemetry or other automation uses
- [sonair-dataset](https://github.com/wineslab/sonair-dataset) `[2025-12]` - Dataset for the paper D. Uvaydov, D. Unal, K. Enhos, E. Demirors and T. Melodia, "SonAIr: Real-Time Deep Learning For...
- [iotContinuum](https://github.com/Orange-OpenSource/iotContinuum) `[2025-07]` - Development kit is provided by IoT Continuum to developers who are willing to start from scratch cellular IoT project...
- [xr-telemetry-m2m-lib](https://github.com/cisco/xr-telemetry-m2m-lib) `[2016-02]` - Libraries for interacting with the IOS-XR M2M service.
- [TinyGSM](https://github.com/vshymanskyy/TinyGSM) `[2026-12]` - Small Arduino library for GSM/LTE/NB-IoT modules that just works.
- [SIM7000-LTE-Shield](https://github.com/botletics/SIM7000-LTE-Shield) `[2026-12]` - Botletics SIM7000 LTE CAT-M1/NB-IoT shield and library for Arduino.
- [lwcell](https://github.com/MaJerle/lwcell) `[2026-11]` - Lightweight cellular modem AT-command host library.
- [FreeRTOS-Cellular-Interface](https://github.com/FreeRTOS/FreeRTOS-Cellular-Interface) `[2026-11]` - FreeRTOS implementation of the 3GPP TS 27.007 AT cellular interface.
- [pcap2uml](https://github.com/dgudtsov/pcap2uml) `[2025-08]` - Call-flow visualizer for HTTP, SIP, Diameter, GSM MAP and CAMEL from pcap.
- ⚠️ [~~3gpp-documentation~~](https://github.com/emanuelfreitas/3gpp-documentation) `[2025-11]` - Organized index of 3GPP documentation.
- [PDUlib](https://github.com/mgaman/PDUlib) `[2025-08]` - Encode and decode SMS PDU strings for GSM modems, 7-bit and 16-bit alphabets.
- [gsm7-rs](https://github.com/jbg/gsm7-rs) `[2026-07]` - GSM 7-bit (3GPP TS 23.038) encoding and decoding in Rust.
- [pion/sdp](https://github.com/pion/sdp) `[2026-10]` - Go implementation of the Session Description Protocol (SDP).
- [3gppDecoder](https://github.com/konglinglong/3gppDecoder) `[2026-07]` - 3GPP message decoder for 2G, 3G, 4G and 5G protocols, written in Red. Documentation in Chinese.
- [nrarfcn](https://github.com/blevic/nrarfcn) `[2026-04]` - Python package that converts between 5G NR-ARFCN, frequencies and bands.
- [protocol-forge](https://github.com/yangying-dev/protocol-forge) `[2026-11]` - 3GPP protocol workbench to inspect, edit and replay PFCP, NGAP, GTP-U, NAS, S1AP and Diameter packets from PCAP.


## Infrastructure

- [sylva-core](https://gitlab.com/sylva-projects/sylva-core) `[2026-12]` - This repository contains the core development of the Sylva Telco Cloud Stack Hosted on **GitLab**.

### NFV, Openstack

- [Openstack Kolla](https://github.com/openstack/kolla) `[2026-12]` - Production ready containers and Ansible tools for deploying an Openstack cluster to run NFV functions.
- ⚠️ [SNAPS-openstack](https://github.com/cablelabs/snaps-openstack) `[2021-09]` - Openstack deployment to be used on SNAPS booted machine from Cablelabs.
- [OPNFV](https://www.opnfv.org/software/downloads) - The OPNFV project addresses a number of aspects in the development of a consistent virtualisation platform including common hardware requirements, software architecture, MANO and applications.

### Containers, Kubernetes

- [das-schiff-network-operator](https://github.com/telekom/das-schiff-network-operator) `[2026-12]` - Kubernetes-operator to declaratively manage EVPN-to-the-Host deployments using custom resources.
- [Intel Multus CNI plugin](https://github.com/intel/multus-cni) `[2026-12]` - Multus CNI is a container network interface (CNI) plugin for Kubernetes that enables attaching multiple network interfaces to pods from Intel.
- [Intel SRVIOV/DPDK CNI plugin](https://github.com/intel/sriov-cni) `[2026-12]` - SR-IOV CNI plugin works with SR-IOV device plugin for VF allocation for a container.
- [DANM](https://github.com/danm-cni/danm) `[2026-12]` - Telco-grade network management in a Kubernetes cluster. Started at Nokia, now maintained in the danm-cni organization.
- ⚠️ [SNAPS-kubernetes](https://github.com/cablelabs/snaps-kubernetes) `[2021-12]` - Kubernetes deployment to be used on SNAPS booted machine from Cablelabs.
- [Free5GC on kubeCORD](https://github.com/sufuf3/kube5GC) `[2019-05]` - This project is for deploying Free5GC on kubeCORD.
- ⚠️ [CNCF CNF-Testbed](https://github.com/cncf/cnf-testbed) `[2026-03]` - The CNCF CNF Testbed provides reference code and test cases for running networking code on Kubernetes and OpenStack using emerging cloud native technologies in the Telecom domain.
- [towards5gs-helm](https://github.com/Orange-OpenSource/towards5gs-helm) `[2024-10]` - Helm charts for deploying free5GC and other 5G network functions on Kubernetes. From Orange.
- [free5gc-helm](https://github.com/free5gc/free5gc-helm) `[2026-12]` - Official Helm charts for deploying free5GC on Kubernetes.
- [open5gs-operator](https://github.com/Gradiant/open5gs-operator) `[2026-11]` - Kubernetes operator for deploying and managing Open5GS. From Gradiant.
- [Project Sylva](https://gitlab.com/sylva-projects/sylva) `[2026-12]` - Production-grade Telco Cloud Stack under Linux Foundation Europe. Common cloud software framework for VNF/CNF, backed by Orange, Deutsche Telekom, Vodafone, Telefonica. Hosted on **GitLab**.
- [aether-cni](https://github.com/omec-project/aether-cni) `[2026-12]` - Container image bundling the Kubernetes CNI plugins used in Aether SD-Core, tuned specifically for UPF in DPDK mode.
- [OAI Helm Chart Catalog](https://gitlab.eurecom.fr/oai/orchestration/charts) `[2026-10]` - Official Helm chart catalog for deploying OAI 5G Core and RAN network functions on Kubernetes. Hosted on **GitLab (Eurecom)**.


- ⚠️ [~~NeoNephos-Katalis~~](https://github.com/telekom/NeoNephos-Katalis) `[2025-03]` - Katalis is inspired by the word "Catalyst", symbolizing transformation, acceleration, and orchestration—key concepts in federated Telco and Kubernetes infrastructure.
- [loxilb](https://github.com/loxilb-io/loxilb) `[2026-11]` - eBPF-based cloud-native load-balancer for Kubernetes, edge and telco (5G service mesh, SCTP/GTP aware).
- [cloud-native-telco](https://github.com/swisscom/cloud-native-telco) `[2026-11]` - Swisscom's documentation of their cloud-native telco transformation with Kubernetes and automation, including conference talks and reference material.
- [5g-images](https://github.com/Gradiant/5g-images) `[2026-12]` - Build recipes for the container images of the OpenVerso CNFs (Open5GS, free5GC, srsRAN, OAI, UERANSIM). From Gradiant.
- [dra-driver-ettus-sdr](https://github.com/Gradiant/dra-driver-ettus-sdr) `[2026-09]` - Kubernetes Dynamic Resource Allocation (DRA) driver that gives Ettus USRP SDRs to cluster workloads.
- [dra-voip](https://github.com/thc1006/dra-voip) `[2026-12]` - Kubernetes Dynamic Resource Allocation for rtpengine relays: each relay gets a fixed IP address and UDP port block, steered by Kamailio.
### Baremetal management

- ⚠️ [SNAPS-boot](https://github.com/cablelabs/snaps-boot) `[2019-09]` - Baremetal cluster management solution to prepare for a Openstack or k8s deployment from Cablelabs.
- [MAAS](https://maas.io) - Self-service, remote installation of Windows, CentOS, ESXi and Ubuntu on real servers turns your data center into a bare-metal cloud - Metal As A Service.

## Orchestration

- [5g-sharp-orchestrator](https://github.com/Ethon-Shield/5g-sharp-orchestrator) `[2025-04]` - tool that serves as a comprehensive wrapper for configuring, deploying and monitoring 5G open-source network components, simplifying the orchestration process.
- [ETSI Open Source MANO (OSM)](https://osm.etsi.org/) - ETSI-hosted NFV Management and Orchestration (MANO) stack for multi-cloud Telco orchestration, with network slicing support (eMBB, URLLC, mMTC).
- [Open Baton](https://openbaton.github.io/) - ETSI NFV MANO compliant framework with TOSCA support and network slicing via SDN.
- [Nephio](https://github.com/nephio-project/nephio) `[2026-10]` - Kubernetes-based automation platform for deploying and managing 5G Network Functions and underlying infrastructure. Linux Foundation project.
- [TeraFlowSDN](https://labs.etsi.org/rep/tfs/controller) - Cloud-native SDN orchestrator and controller for transport networks from ETSI. IP-optical convergence, telemetry, closed-loop automation. Hosted on **ETSI Labs**.
- [OpenCAPIF](https://labs.etsi.org/rep/ocf/capif) - Open source 3GPP Common API Framework (CAPIF) for managing API exposure/consumption in 5G networks. Hosted on **ETSI Labs**.
- [OpenSlice](https://osl.etsi.org/) - Open source OSS for delivering Network Slice as a Service (NSaaS). Implements ETSI ZSM and TMF OpenAPIs. Hosted on **ETSI Labs**.
- [OpenOP](https://oop.etsi.org/) - Open-source Operator Platform for Telco Cloud network federation and 6G experimentation. Exposes CAMARA APIs. Hosted on **ETSI Labs**. Reference components: [Federation Manager](https://labs.etsi.org/rep/oop/code/federation-manager), [Service Resource Manager](https://labs.etsi.org/rep/oop/code/service-resource-manager), [Open Exposure Gateway](https://labs.etsi.org/rep/oop/code/open-exposure-gateway).
- [TeraFlowSDN NSC](https://labs.etsi.org/rep/tfs/nsc) - Network Slice Controller architecture and implementation that complements TeraFlowSDN, providing 3GPP/IETF-aligned slice lifecycle management across transport segments. Hosted on **ETSI Labs**.
- [OpenCAPIF SDK](https://labs.etsi.org/rep/ocf/sdk) - Python/Go SDK for OpenCAPIF (originally produced inside the EU 6G-SANDBOX project) for API providers and invokers. Hosted on **ETSI Labs**.
- [Nephoran Intent Operator](https://github.com/thc1006/nephoran-intent-operator) `[2026-03]` - LLM-enhanced Nephio R5 + O-RAN automation system that turns natural-language intents into KRM packages for telecom NF orchestration.
- [OpenOP Open Exposure Gateway](https://labs.etsi.org/rep/oop/code/open-exposure-gateway) - OpenOP component implementing the CAMARA Edge Cloud management API. Hosted on **ETSI Labs**.
- [Tacker](https://github.com/openstack/tacker) `[2026-12]` - OpenStack ETSI NFV MANO orchestrator and VNF manager (GitHub mirror).

## Lab & Testbeds

### Ready-to-Use Environments

- [s5uishida sample-config catalog](https://github.com/s5uishida) - Reference deployment configurations for Open5GS/free5GC + UERANSIM/srsRAN/OAI permutations. Topology variants: [Open5GS+UERANSIM](https://github.com/s5uishida/open5gs_5gc_ueransim_sample_config), [free5GC+UERANSIM](https://github.com/s5uishida/free5gc_ueransim_sample_config), [Open5GS EPC+OAI](https://github.com/s5uishida/open5gs_epc_oai_sample_config), [Open5GS+srsRAN](https://github.com/s5uishida/open5gs_5gc_srsran_sample_config), [free5GC+srsRAN](https://github.com/s5uishida/free5gc_srsran_sample_config), [Open5GS EPC+srsRAN](https://github.com/s5uishida/open5gs_epc_srsran_sample_config). Feature variants: [Prometheus metrics](https://github.com/s5uishida/open5gs_5gc_ueransim_metrics_sample_config), [S-NSSAI UPF select (Open5GS)](https://github.com/s5uishida/open5gs_5gc_ueransim_snssai_upf_sample_config) / [(free5GC)](https://github.com/s5uishida/free5gc_ueransim_snssai_upf_sample_config), [nearby UPF (Open5GS)](https://github.com/s5uishida/open5gs_5gc_ueransim_nearby_upf_sample_config) / [(free5GC)](https://github.com/s5uishida/free5gc_ueransim_nearby_upf_sample_config), VPP/DPDK UPF [(Open5GS)](https://github.com/s5uishida/open5gs_5gc_ueransim_vpp_upf_dpdk_sample_config) / [(free5GC)](https://github.com/s5uishida/free5gc_ueransim_vpp_upf_dpdk_sample_config), eUPF [(Open5GS 5GC)](https://github.com/s5uishida/open5gs_5gc_ueransim_eupf_sample_config) / [(Open5GS EPC)](https://github.com/s5uishida/open5gs_epc_srsran_eupf_sample_config), ULCL [(simple)](https://github.com/s5uishida/free5gc_ueransim_ulcl_sample_config) / [(I-UPF + 2 PSA-UPFs)](https://github.com/s5uishida/free5gc_ueransim_ulcl_2_sample_config), [SCP Model C](https://github.com/s5uishida/open5gs_5gc_ueransim_scp_model_c_sample_config).
- [open5gs-b210](https://github.com/StevenVanAcker/open5gs-b210) `[2025-11]` - Installation scripts for a dockerized VoLTE setup using Open5GS with an Ettus USRP B210.
- [Private-5g-setup-with-Open5gs-and-srsRAN-and-B210](https://github.com/ManojPandekamat/Private-5g-setup-with-Open5gs-and-srsRAN-and-B210) `[2025-07]` - Setting up a real time 5g network using **Open5gs** as core and srsRAN as RAN which is connected to real 5G COTS Devices (5G Mobiles) using USRP B210 as BASE Satation.
- [Task-offloading-in-private-5g-network-using-usrpB210](https://github.com/RAHUL2052003/Task-offloading-in-private-5g-network-using-usrpB210) `[2025-08]` - Real-time private 5G network setup using Open5GS and srsRAN with USRP B210 for task offloading.
- [k8s_srsran_open5gs](https://github.com/sulaimanalmani/k8s_srsran_open5gs) `[2026-03]` - Containerized/kubernetes deployment of E2E 5G testbed using srsRAN and Open5gs.
- [oai5g-rru](https://github.com/sopnode/oai5g-rru) `[2026-12]` - OpenAirInterface 5G Core Network Deployment on SophiaNode/R2lab using Helm Charts and nepi-ng
- ⚠️ [Open5GS-VoLTE](https://github.com/miaoski/docker_open5gs) `[2021-05]` - Install-and-run lab for Open5GS + Kamailio IMS VoLTE study. _Consider using [herlesupreeth/docker_open5gs](https://github.com/herlesupreeth/docker_open5gs) instead._
- [Open5GS Docker](https://github.com/herlesupreeth/docker_open5gs) `[2026-11]` - Docker files to build and run open5gs in a docker by Herle Supreeth.
- [Open5gs-K8s-VyOS](https://dev.to/infinitydon/virtual-4g-simulation-using-kubernetes-and-gns3-3b7k) - This tutorial is about how to deploy a virtual 4G stack using GNS3 and Kubernetes.
- [OpenAICellular](https://openaicellular.github.io/oaic/quickstart.html) - OAIC is an open-source effort led by a consortium of academic institutions to provide fully open-source software architecture, library, and toolset that encompass both the AI controllers (OAIC-C) as well as an AI testing framework (OAIC-T).
- [sample configs](https://github.com/s5uishida/sample_config_misc_for_mobile_network) `[2026-12]` - Sample Configurations and Miscellaneous for Mobile Network.
- [free5gc-compose](https://github.com/free5gc/free5gc-compose) `[2026-11]` - Docker Compose files for deploying the full free5GC 5G core stack.
- [free5GLabs](https://github.com/free5gc/free5GLabs) `[2026-09]` - Hands-on labs to guide building 5G networks with free5GC.
- [ETSI MEC Sandbox](https://labs.etsi.org/rep/mec/etsi-mec-sandbox) - Interactive environment for learning and experimenting with ETSI MEC service APIs. Hosted on **ETSI Labs**.
- [open5gs-k8s](https://github.com/niloysh/open5gs-k8s) `[2026-03]` - Open5GS 5G Core on Kubernetes with Helm charts and deployment guides.
- [docker-open5gs (Borjis131)](https://github.com/Borjis131/docker-open5gs) `[2025-11]` - Open5GS 5G Core container images with Docker Compose deployments and Helm charts for Kubernetes.
- [oai-cn5g-fed](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-fed) `[2026-12]` - Federation of OAI CN 5G repositories. Docker Compose deployment for the full OAI 5G core. Hosted on **GitLab (Eurecom)**.
- [NextMN testbed](https://github.com/nextmn/testbed) `[2026-08]` - Ready-to-use testbed for the NextMN project with SRv6, UPF, and 5G simulators.
- [free5gc-k8s](https://github.com/niloysh/free5gc-k8s) `[2024-05]` - free5GC 5G Core on Kubernetes with Helm charts and deployment guides.
- [testbed-automator](https://github.com/niloysh/testbed-automator) `[2025-10]` - Scripts for automating deployment of 5G testbeds with Open5GS, free5GC, and UERANSIM.
- [aether-onramp](https://github.com/opennetworkinglab/aether-onramp) `[2026-12]` - Ansible-driven installer for deploying the Aether 5G stack (SD-Core, RAN, monitoring) on bare metal. Official Aether quick-start path.
- [5G-Monarch](https://github.com/niloysh/5g-monarch) `[2026-01]` - Companion repo for the 5G-MoNArch paper on monitoring/observability of cloud-native 5G deployments on Kubernetes.
- [T-5GS](https://github.com/T-5GS/T-5GS) `[2025-12]` - Near-realistic open-source 5G testbed for multi-core network interoperability and multi-tenant scenarios, built on PacketRusher and Open5GS.
- [free5gc/IPTV](https://github.com/free5gc/IPTV) `[2023-01]` - Sample 5G application demonstrating IPTV-style multicast/streaming traffic over a free5GC deployment.
- [OAI Raytracing Channel Emulator](https://gitlab.eurecom.fr/oai/raytracing-channel-emulator) `[2026-09]` - Ray-tracing-based wireless channel emulator integrated with OpenAirInterface for realistic 5G NR PHY testing. Hosted on **GitLab (Eurecom)**.
- [Open5GS-srsRAN deployment guide](https://github.com/ngkore/Open5GS-srsRAN) `[2026-03]` - End-to-end deployment guide for Open5GS 5G Core with srsRAN and srsUE. From NGKore.
- [frush](https://github.com/free-ran-ue/frush) `[2026-07]` - Bash-like interactive shell for operating free-ran-ue and validating 5G core (free5GC) behavior. Companion: [fru-helm](https://github.com/free-ran-ue/fru-helm), [fru-compose](https://github.com/free-ran-ue/fru-compose).
- [install_eupf](https://github.com/s5uishida/install_eupf) `[2026-12]` - Step-by-step host install for eUPF (eBPF/XDP UPF) for 5GC labs.
- [install_oai_upf](https://github.com/s5uishida/install_oai_upf) `[2026-12]` - Step-by-step host install for OAI-CN5G-UPF (eBPF/XDP) for 5GC labs.
- [install_goupf](https://github.com/s5uishida/install_goupf) `[2026-12]` - Step-by-step host install for free5GC's go-upf user-plane.
- [install_vpp_upf_dpdk](https://github.com/s5uishida/install_vpp_upf_dpdk) `[2026-09]` - Step-by-step host install for UPG-VPP (DPDK/VPP UPF). Companion guide series with the eUPF/OAI-UPF/goupf installers.
- [build_srsran_5g_zmq](https://github.com/s5uishida/build_srsran_5g_zmq) `[2026-10]` - Build srsRAN_Project (5G) with ZeroMQ for end-to-end RFsim labs against Open5GS / free5GC.
- [open5Gcube](https://github.com/open5Gcube/open5Gcube) `[2026-12]` - Modular framework for building mobile network laboratories.
- [OAI-UERANSIM](https://github.com/AIDY-F2N/OAI-UERANSIM) `[2025-11]` - Deploy the OAI 5G core plus UERANSIM gNB and UEs on a Kubernetes cluster.
- [ocudu-gpu-channel](https://github.com/zhouyou-gu/ocudu-gpu-channel) `[2026-12]` - GPU-accelerated, ZMQ-native channel emulator that drops between srsRAN/OCUDU radios and applies CUDA channel models within the 5G NR slot deadline.
- [StormSIM](https://github.com/lvdund/StormSIM) `[2026-07]` - Large scalable 5G UE/gNB emulator.
- [virtuallte](https://github.com/GaetanF/virtuallte) `[2026-12]` - Userspace virtual 5G/LTE UE (User Equipment).
- [open5G2GO](https://github.com/Waveriders-Collective/open5G2GO) `[2026-11]` - Homelab toolkit for private 5G SA and 4G LTE networks, built on Open5GS.
- [5g-charts](https://github.com/Gradiant/5g-charts) `[2026-12]` - Helm charts for deploying 5G technologies. From Gradiant.
- [containerlab-cellular](https://github.com/giros-dit/containerlab-cellular) `[2026-04]` - Containerlab scenarios for spinning up cellular mobile network topologies.
- [osmo-nidc](https://github.com/godfuzz3r/osmo-nidc) `[2025-11]` - Osmocom GSM network-in-a-Docker-container for quick 2G lab deployments.
- [Open5GS + Kamailio VoLTE guide](https://github.com/ryantheelder/open5gs_kamailio) `[2026-08]` - Step-by-step instructions to set up VoLTE with Kamailio IMS, Open5GS core and srsRAN.
- [5G RAN on OpenShift lab](https://github.com/RHsyseng/5g-ran-deployments-on-ocp-lab) `[2026-09]` - Lab guide for running 5G RAN deployments on OpenShift. From Red Hat Systems Engineering.
- [open5gs-lbo-hr-5g-roaming](https://github.com/infinitydon/open5gs-lbo-hr-5g-roaming) `[2025-08]` - Cloud-native 5G roaming lab on Kubernetes with Open5GS, PacketRusher, cert-manager and OpenBao, covering LBO and Home Routed modes.
- [6G-Testbed](https://github.com/5G-MAG/6G-Testbed) `[2026-12]` - Framework for analyzing AI and LLM service traffic patterns over 5G and future 6G testbeds. From 5G-MAG.
- [gsm-cell-testing](https://codeberg.org/Phosh/gsm-cell-testing) - GSM cell setup for testing mobile broadband on Linux phones, from the Phosh project. Hosted on **Codeberg**.
- [fru-lab](https://github.com/free-ran-ue/fru-lab) `[2026-12]` - Browser-driven Go/React lab orchestrator that deploys and monitors a free5GC core and free-ran-ue gNB/UE containers on Docker.

### Remote control

- [OpenSTF](https://openstf.io) - Enable remote control of phone over ADB over an HTML5 interfaces.
- [Vyzor](http://vysor.io) - A window to your Android, streaming Android UI through ADB in a Google Chrome Browser app.

### GPS, Time

- ⚠️ [GPS-SDR-SIM](https://github.com/osqzss/gps-sdr-sim) `[2025-01]` - GPS signal generator with a SDR radio and ephemeris files.
- [Tools for MT3339](https://github.com/f5eng/mt3339-utils) `[2023-01]` - Ephemeris injector for MT3339-based GPS chipset
- [gnss-signal-simulator-rs](https://github.com/danusha2345/gnss-signal-simulator-rs) `[2026-10]` - Multi-constellation GNSS SDR signal simulator in Rust (GPS L1CA/L5/L2C/L1C, Galileo E1/E5a).
- [Switchberry](https://github.com/Time-Appliances-Project/Switchberry) `[2026-12]` - Raspberry Pi CM-controlled Ethernet switch and timing platform. From the OCP Time Appliances Project.
- [Pharos](https://github.com/EEddeenn/Pharos) `[2026-10]` - GNSS intermediate-frequency signal simulator in Zig for GPS, Galileo, BeiDou and GLONASS: a scenario gives IF samples, RINEX observations and position files.
- [multi-sdr-gps-sim](https://github.com/Mictronics/multi-sdr-gps-sim) `[2026-11]` - Generates a GPS L1 baseband IQ stream on the fly for HackRF, ADALM-Pluto or LimeSDR.
- [statime](https://github.com/pendulum-project/statime) `[2026-12]` - Precision Time Protocol (IEEE 1588 / PTP) implementation in Rust, with a Linux daemon.

## Testing

- [S1APTester](https://github.com/magma/S1APTester) `[2022-12]` - A test tool that simulates the s1aptest functionality of a LTE network.
- [SIPp](https://github.com/SIPp/sipp) `[2026-12]` - SIP protocol test tool and traffic generator. Industry-standard for SIP load testing and conformance.
- [voip_perf](https://github.com/jchavanton/voip_perf) `[2026-03]` - SIP performance testing tool for VoIP infrastructure benchmarking.
- [gossipper](https://github.com/sipcapture/gossipper) `[2026-12]` - Go reimplementation of SIPp for modern SIP load testing.
- [ntt](https://github.com/nokia/ntt) `[2026-12]` - TTCN-3 test framework.
- [Eclipse Titan TTCN3](https://projects.eclipse.org/projects/tools.titan) - Eclipse Titan is a TTCN-3 compilation and execution environment with an  Eclipse-based IDE.
- [TTCN3vscode](https://github.com/nokia/vscode-ttcn3) `[2026-12]` - TTCN-3 vs code plugin
- [ixia-c](https://github.com/open-traffic-generator/ixia-c) `[2026-12]` - Ixia-c is a modern, powerful and API-driven traffic generator designed to cater to the needs of hyperscalers, network hardware vendors and hobbyists alike.
- ⚠️ [srsRAN_matlab](https://github.com/srsran/srsRAN_matlab) `[2026-03]` - MATLAB-based PHY-layer testing and verification tools for srsRAN. From SRS.
- [Telcometer](https://github.com/itsMohammadHeidari/Telcometer) `[2024-10]` - Diameter Credit-Control Application Load Testing script powered by [Grafana K6](https://github.com/grafana/k6)
- [Sionna](https://github.com/NVlabs/sionna) `[2026-12]` - GPU-accelerated open-source library from NVIDIA for link-level simulation of communication systems. Covers OFDM, MIMO, LDPC, Polar codes, and ray tracing for 5G/6G research.
- [Simu5G](https://simu5g.org/) - OMNeT++ based 5G network simulator for end-to-end performance evaluation.
- [ns-3 LTE/NR](https://gitlab.com/nsnam/ns-3-dev) `[2026-12]` - Discrete-event network simulator with LTE and 5G NR modules. Main development on **GitLab**.
- [5G-LENA](https://gitlab.com/cttc-lena/nr) `[2026-12]` - ns-3 NR module for 5G New Radio simulation (PHY/MAC/OFDMA, MIMO, NR-U, NR V2X). From CTTC OpenSim. [NR-U extension](https://gitlab.com/cttc-lena/nr-u). Hosted on **GitLab**.
- [Wireshark](https://gitlab.com/wireshark/wireshark) `[2026-12]` - Essential protocol analyzer with dissectors for GSMTAP, Diameter, GTP, S1AP, NGAP, SS7/TCAP and more. Main development on **GitLab**.
- [Seagull](https://gull.sourceforge.net/) - Multi-protocol traffic generator for IMS testing: Diameter (RFC3588) over TCP/SCTP, TCAP (over SS7/Sigtran), XCAP, Radius. From HP. [SourceForge](https://sourceforge.net/projects/gull/).
- [ETSI Forge Test Suites](https://forge.etsi.org/rep/explore/projects) - Official ETSI test suites in TTCN-3 and Robot Framework for telecom protocols (Diameter, GTP, S1AP, NAS, MEC, NFV). Hosted on **ETSI Forge (GitLab)**.
- [Nokia Moler](https://github.com/nokia/moler) `[2026-12]` - Python library for building automated tests of network equipment. From Nokia.
- [twampy](https://github.com/nokia/twampy) `[2026-03]` - Python tools for TWAMP and STAMP (Two-Way Active Measurement Protocol) network performance measurement. From Nokia.
- [5g-traffic-generator](https://github.com/niloysh/5g-traffic-generator) `[2025-09]` - Tool for sending GTP-U packets with configurable TEID and QFI values. Useful for exercising UPFs and 5G data-plane setups.
- [CoreNetworkTrafficGenerator](https://github.com/tariromukute/CoreNetworkTrafficGenerator) `[2026-12]` - 5G Core traffic generator emulating gNodeB and UEs (control + user plane), with eBPF/BCC SCTP metrics. Validated against Open5GS, free5GC, and OAI.
- [petrel](https://github.com/lwlee2608/petrel) `[2024-11]` - Diameter load generator from the diameter-rs / xk6-diameter author, focused on high-throughput Diameter benchmarking.
- [seet](https://github.com/fonoster/seet) `[2026-10]` - SIP end-to-end test orchestrator coordinating multiple SIP user-agents for complex multi-leg test scenarios. From Fonoster.
- [sipp-js](https://github.com/fonoster/sipp-js) `[2026-10]` - JavaScript wrapper around SIPp making it easy to script SIP load and conformance tests from Node.js / TypeScript.
- [ETSI INT 5GC NGAP test suite](https://forge.etsi.org/rep/int/5g-core/ngap) - TTCN-3 conformance/interoperability test suite for 3GPP NGAP (N2) from ETSI TC INT. Companion [NAS test suite](https://forge.etsi.org/rep/int/5g-core/nas) and [Emergency Services over 5G IOP](https://forge.etsi.org/rep/int/vx5g/emergency-5g-iop). Hosted on **ETSI Forge (GitLab)**.
- [C-V2X Interoperability Testing Tool](https://github.com/usnistgov/C-V2XInteroperabilityTestingTool) `[2026-03]` - Automated Cellular Vehicle-to-Everything (C-V2X) interoperability testing tool. From NIST.
- [5GNRad](https://github.com/usnistgov/5GNRad) `[2026-02]` - 5G NR Integrated Sensing And Communication (ISAC) link-level simulator in MATLAB. From NIST.
- [snmp-collector](https://github.com/sigscale/snmp-collector) `[2023-10]` - SNMP Manager for 3GPP Alarm IRP
- [5GC-Bench](https://github.com/panitsasi/5GC-Bench) `[2025-12]` - Modular benchmarking framework to stress-test 5G core control- and user-plane VNFs under synthetic and realistic workloads.
- [edaf](https://github.com/samiemostafavi/edaf) `[2026-04]` - End-to-end delay analytics framework for 5G-and-beyond networks.
- [t38faxcap](https://github.com/minektur/t38faxcap) `[2026-05]` - Extract T.38 fax images from PCAP files and export them as TIFF.
- [pcaptoparquet](https://github.com/nokia/pcaptoparquet) `[2026-09]` - Converts PCAP network packet captures into Apache Parquet format for high-throughput telecom analytics. From Nokia.
- [pqcap](https://github.com/sipcapture/pqcap) `[2026-10]` - Hybrid PCAP-NG and Apache Parquet capture format for ultra-fast telecom packet filtering. From the authors of HOMER.
- [ussd-simulator](https://github.com/mwakaambrose/ussd-simulator) `[2026-06]` - Web-based USSD application development and interactive mobile testing simulator.
- [telefonist](https://github.com/negbie/telefonist) `[2026-10]` - Automate SIP test calls. From the heplify author.
- [easySIPp](https://github.com/kiran-daware/easySIPp) `[2026-10]` - Web platform for SIPp with visual scenario builder and call-flow views.
- [ringo](https://github.com/davidborzek/ringo) `[2026-12]` - Terminal SIP softphone and declarative telephony test runner.
- [xk6-sip-media](https://github.com/srthorat/xk6-sip-media) `[2026-06]` - k6 extension for SIP/RTP load testing with Opus, G.722 and G.711 media.
- [osmo-ttcn3-hacks](https://gitea.osmocom.org/ttcn3/osmo-ttcn3-hacks) - Osmocom TTCN-3 test suites (Eclipse Titan) for BSC, MSC, SGSN, HLR, PCU, GGSN, MGW, SIP and more. Also: [osmo-ttcn3-openapi-generator](https://gitea.osmocom.org/ttcn3/osmo-ttcn3-openapi-generator) (TTCN-3 types from OpenAPI). Hosted on **Osmocom Gitea**.
- [voip_patrol](https://github.com/jchavanton/voip_patrol) `[2026-12]` - VoIP signaling and media test automation based on PJSIP, with XML scenarios and JSON results.
- [VOLTS](https://github.com/igorolhovskiy/volts) `[2026-11]` - Voip Open Linear Testing Suite. Runs voip_patrol, SIPp and media checks from one scenario set.
- [xk6-sip](https://github.com/Dmitry-Fedotov-Dev/xk6-sip) `[2026-12]` - k6 extension for SIP load and functional tests. Scripted subscribers call each other through the PBX with RTP.
- [CNTi Test Suite](https://github.com/lfn-cnti/testsuite) `[2026-12]` - LF Networking Cloud Native Telecom Initiative test suite. Checks the cloud native practices of CNFs on Kubernetes.
- [psc-ns3](https://github.com/usnistgov/psc-ns3) `[2026-10]` - Public safety communication models for ns-3 (ProSe, MCPTT, UAV relay). From NIST.
- [NetSimulyzer](https://github.com/usnistgov/NetSimulyzer) `[2026-12]` - 3D visualizer to display, debug and present ns-3 scenarios. From NIST.
- [Asterisk Test Suite](https://github.com/asterisk/testsuite) `[2026-12]` - Official functional test suite for the Asterisk PBX, with SIPp and Python test scenarios.
- [sipstress](https://github.com/achrafka/sipstress) `[2026-05]` - Python SIP call generator with INVITE/RTP, health checks and JSON, HTML or PDF reports.
- [TIPSY](https://github.com/hsnlab/tipsy) `[2026-11]` - Benchmark suite for programmable data planes and NFV frameworks with telco pipelines such as BNG and 5G mobile gateway.
- [kubesim_5gc](https://github.com/kubedge/kubesim_5gc) `[2026-10]` - 5G core node simulator for Kubernetes.
- Additional travelping sub-projects: [docker-pcap](https://github.com/travelping/docker-pcap), [ergw-gtp-c-node](https://github.com/travelping/ergw-gtp-c-node)

## AI & Machine Learning

AI and machine learning tools for telecom networks, covering foundation models, physical layer optimization, network management, and security.

### Telecom LLMs & AI Assistants

- [Infernos](https://github.com/sippy/Infernos) `[2026-11]` - Real-time multi-modal inference server for interacting with humans and other intelligences around
- [Eclipse LMOS](https://github.com/eclipse-lmos) `[2026-04]` - Open-source multi-agent AI platform deployed by Deutsche Telekom for Frag Magenta customer service. Eclipse Foundation project.
- [Tele-LLMs](https://github.com/Ali-maatouk/Tele-LLMs) `[2025-04]` - Series of open-source LLMs (1B-8B params) specialized in telecom. Trained on 2.5B tokens from arXiv, 3GPP, Wikipedia. From Yale.
- [Telco-RAG](https://github.com/netop-team/Telco-RAG) `[2024-09]` - RAG framework specialized for 3GPP documents. Addresses challenges of retrieval-augmented generation on highly technical telecom standards.
- [3GPP Expert Skill](https://github.com/lugasia/3gpp-skill) `[2026-08]` - Claude Code skill providing deep 3GPP expertise across all generations (2G–6G), protocol stacks, core network, security, and deployment planning.
- [Best LwM2M Agentic Skills](https://github.com/svdwalt007/Best-LwM2M-Agentic-Skills) `[2026-10]` - Agent skill for OMA LwM2M device management: all versions v1.0-v2.0, CoAP/DTLS/OSCORE stack, and 3GPP CIoT bindings (NB-IoT/LTE-M, non-IP, PSM/Queue Mode). _Note: the repo commits `.claude/settings.local.json` with Write/Edit and Stop hooks. Copy `SKILL.md` and `references/` only._
- [3GPP MCP Server](https://github.com/edhijlu/3gpp-mcp-server) `[2025-09]` - MCP server enabling AI assistants (Claude, VSCode) to search 3GPP specifications via the TSpec-LLM dataset.
- [3gpp-mcp](https://github.com/higebu/3gpp-mcp) `[2026-12]` - Go MCP server making 3GPP specs navigable by LLMs: parses .docx specs into SQLite with FTS5 full-text search, section browsing, and cross-reference following.
- [TeleQnA](https://github.com/netop-team/TeleQnA) `[2024-01]` - Benchmark dataset (10K multiple-choice questions) for evaluating LLM telecom knowledge. Part of GSMA Open-Telco LLM Benchmarks.
- [Telco-AIX](https://github.com/open-experiments/Telco-AIX) `[2026-11]` - Applied AI experiments for telecom: self-healing networks (AutoNet), MCP-based diagnostic agents, GenAI for NOC.
- [teddi-mcp](https://forge.3gpp.org/rep/reimes/teddi-mcp) - MCP server for ETSI's TEDDI (Terms and Definitions Database Interactive). Search 3GPP/ETSI terms programmatically from AI assistants. Hosted on **3GPP Forge**.
- [MobiLLM](https://github.com/5GSEC/MobiLLM) `[2026-10]` - Domain-specific LLM for cellular security from the 5GSEC group. Trained for analyzing and reasoning about 5G/cellular security incidents and threats.
- [The AI Telco Engineer](https://github.com/NVlabs/the-ai-telco-engineer) `[2026-07]` - NVIDIA Research repo prototyping LLM/agent workflows for telecom engineering tasks (network design, troubleshooting). Companion to NVIDIA's wider AI-RAN push.
- [Chat3GPP](https://github.com/huangl22/Chat3GPP) `[2025-01]` - Open-source RAG framework purpose-built for 3GPP documents, combining hybrid retrieval (BM25 + HNSW + RRF) and BGE-M3 reranking without fine-tuning.
- [telco-network-configuration](https://github.com/bubbleran/telco-network-configuration) `[2025-06]` - Agentic AI workflow blueprint that recommends close-to-optimal RAN parameter configurations at a cell site. Showcases LLM-driven RAN parameter tuning.
- [OpenSlice MCP Server](https://labs.etsi.org/rep/osl/code/org.etsi.osl.mcp.server) - Model Context Protocol server exposing OpenSlice (network-slice / TMF Open API) operations to LLM agents. Hosted on **ETSI Labs**.
- [agentran](https://github.com/wineslab/agentran) `[2026-05]` - Multi-agent framework for AI-RAN control. From WINES Lab.
- [llm-shark](https://github.com/kinghighland/llm-shark-release) `[2026-07]` - LLM-powered flowshark for 4G/5G/IMS signaling diagnosis.
- [talk-to-pcap](https://github.com/Sagar-Mashal/talk-to-pcap) `[2025-11]` - AI-powered natural-language interface for 3GPP LTE/5G pcap analysis.
- [claude-phone](https://github.com/theNetworkChuck/claude-phone) `[2026-01]` - Voice interface for Claude Code over SIP/3CX.
- [exten_bot](https://github.com/estvita/exten_bot) `[2025-09]` - Speech-to-speech OpenAI Realtime VoIP bot as a SIP extension.
- [Gemini Live SIP Proxy](https://github.com/livetok-ai/sip-proxy) `[2025-11]` - SIP proxy bridging phone calls to the Gemini Live realtime API for voice agents.
- [AetherLink-SDR-MCP](https://github.com/N-Erickson/AetherLink-SDR-MCP) `[2026-11]` - MCP server to control RTL-SDR and HackRF from LLM agents: spectrum scans and signal decoding.
- [LLM_for_telecom](https://github.com/rezagoodarzi/LLM_for_telecom) `[2025-12]` - Fine-tuned LLM optimized on telecommunications domain data and 3GPP specifications with RAG.
- [3GPP-Everything](https://github.com/EpisodeYu/3GPP-Everything) `[2026-08]` - RAG agent over 3GPP 5G specifications (Rel-18/19 TS) that answers with paragraph-level citations and strict grounding.
- [pbx-mcp](https://github.com/ictinnovations/pbx-mcp) `[2026-10]` - MCP server for Asterisk and FreeSWITCH: lets AI assistants inspect channels, SIP registrations and call state. Sibling: [ictpbx-mcp](https://github.com/ictinnovations/ictpbx-mcp).
- [genieacs-mcp](https://github.com/GeiserX/genieacs-mcp) `[2026-12]` - Go MCP server for the GenieACS NBI: lets AI assistants search TR-069 CPEs, read their parameters, tasks and faults, and reboot them, push firmware or set parameters.
- [asterisk-ai-voice-agent](https://github.com/ictinnovations/asterisk-ai-voice-agent) `[2026-11]` - Self-hosted AI voice agent for Asterisk: streaming STT, LLM and TTS over AudioSocket, with barge-in and tool calls.
- [telephony-voice-agent-benchmark](https://github.com/ictinnovations/telephony-voice-agent-benchmark) `[2026-09]` - Measures what a caller hears from a telephony voice agent: frame pacing, continuity and barge-in latency over AudioSocket.
- [AVA](https://github.com/hkjarral/AVA-AI-Voice-Agent-for-Asterisk) `[2026-12]` - AI voice agent for Asterisk and FreePBX over AudioSocket, RTP or WebSocket.
- [ai-native-callcenter](https://github.com/rasonyang/ai-native-callcenter) `[2026-12]` - Self-hosted AI call center on FreeSWITCH: AI agents answer calls and humans can take over.
- [callpilot](https://github.com/tianye1999/callpilot) `[2026-11]` - AI phone agent on a Quectel EC20/EG25 4G modem: answers and places calls with realtime voice AI and sends SMS.
- [yuviz](https://github.com/yuviz-ai/yuviz) `[2026-11]` - Voice AI platform (STT, LLM with tools and RAG, TTS) over real SIP telephony.
- [AgentRing](https://github.com/mutonby/agentring) `[2026-12]` - Lets AI agents call your phone over VoIP and take calls back. Self-hosted, on LiveKit.
- [agent-bluetooth](https://github.com/Hormold/agent-bluetooth) `[2026-12]` - Lets an AI agent make and take calls on a real phone through a USB Bluetooth (HFP) dongle.
- [AVR Infra](https://github.com/agentvoiceresponse/avr-infra) `[2026-06]` - Agent Voice Response stack: ASR, LLM and TTS services on Asterisk AudioSocket.
- [telecom-agent](https://github.com/yuweian195/telecom-agent) `[2026-11]` - AIOps agent for alarm compression, root-cause analysis and a NOC dashboard (Chinese).

See also: [specpilot](#learning-resources) (AI-powered 3GPP spec assistant), [3gpp-crawler](#learning-resources) (3GPP FTP crawler), [GSMA Open-Telco LLM Benchmarks](https://huggingface.co/GSMA) (TeleYAML, TeleLogs, TeleMATH on HuggingFace).

### AI for Physical Layer & RF

- [DeepMIMO](https://github.com/DeepMIMO/DeepMIMO) `[2026-12]` - Ray-tracing dataset toolchain for mmWave and massive MIMO ML research. Python and MATLAB. Also: [DeepMIMO-5GNR](https://github.com/DeepMIMO/DeepMIMO-5GNR).
- [OpenDPD](https://github.com/lab-emi/OpenDPD) `[2026-12]` - PyTorch end-to-end learning framework for power amplifier modeling and digital pre-distortion. pip-installable.
- [HBF-Net](https://github.com/HamedHojatian/HBF-Net) `[2023-07]` - Unsupervised deep learning for massive MIMO hybrid beamforming.
- [deep-learning-channel-estimation](https://github.com/emilbjornson/deep-learning-channel-estimation) `[2021-02]` - Deep learning channel estimation in massive MIMO under hardware non-linearities. IEEE OJCOMS. From Bjornson.
- [TorchSig](https://github.com/TorchDSP/torchsig) `[2026-11]` - PyTorch signal processing ML toolkit. 60+ signal types, pretrained models, modulation families (FSK, QAM, PSK, OFDM).
- [RFML](https://github.com/brysef/rfml) `[2024-09]` - Radio Frequency Machine Learning with PyTorch. Automatic modulation classification, DeepSig dataset loaders, adversarial training.
- [on-device-ai-comm](https://github.com/abman23/on-device-ai-comm) `[2024-05]` - On-device AI/LLM communication system integrating a pre-trained LLM with 5G-NR PHY over 3GPP CDL channels.
- [Instant Radio Maps](https://github.com/NVlabs/instant-rm) `[2024-07]` - Fast and differentiable radio map generation using neural radiance field techniques. From NVIDIA Research.
- [diff-rt](https://github.com/NVlabs/diff-rt) `[2024-05]` - Sionna RT differentiable ray tracing research code for learning wireless propagation. From NVIDIA.
- [Sionna RT](https://github.com/NVlabs/sionna-rt) `[2026-12]` - Standalone differentiable ray tracing package extracted from NVIDIA Sionna for ML wireless propagation research.
- [Sionna Large Radio Maps](https://github.com/NVlabs/sionna-large-radio-maps) `[2026-02]` - Large-scale wireless coverage map simulation built on Sionna RT, producing city-scale radio maps for ML training and planning research.
- [SALAD](https://github.com/NVlabs/salad) `[2025-10]` - Self-Adaptive Link Adaptation for wireless communications. ML-based MCS/link adaptation research code from NVIDIA.
- [LibIQ](https://github.com/wineslab/lib-iq) `[2026-03]` - Modular Python library for analyzing, visualizing, and classifying I/Q time-series in wireless systems. From WiNES Lab.
- [DeepBeam](https://github.com/wineslab/deepbeam) `[2025-12]` - Deep waveform learning for coordination-free beam management in mmWave networks (ACM MobiHoc 2021 code). From WiNES Lab.
- [open-cloud-semantic-ran](https://github.com/6G-Cloud-RnE-Open-Hub/open-cloud-semantic-ran) `[2025-09]` - Software implementations of semantic PHY-RAN systems (cloud-native semantic communications RAN). Early 6G research code.
- [Sionna PlutoSDR](https://github.com/rikluost/sionna-PlutoSDR) `[2025-09]` - Adalm PlutoSDR interface for NVIDIA Sionna with full-duplex 1T1R operation on a single SDR. Bridges Sionna research with commodity SDR hardware.
- [OpenGERT](https://github.com/serhatadik/OpenGERT) `[2025-09]` - Open-source Geometry Extraction tool for Sionna Ray-Tracing including ray-tracing sensitivity analysis. Useful for building 3D scenes for Sionna RT.
- [CASTRO-5G](https://codeberg.org/gomezcuba/CASTRO-5G) `[2026-04]` - Python toolkit (Univ. Vigo) for sparse multipath 5G channel simulation, compressed-sensing channel estimation, mmWave link adaptation and ISAC location signal processing. GPLv3. Hosted on **Codeberg**.
- [SionnaRTStudio](https://github.com/puloktarafder/SionnaRTStudio) `[2026-11]` - Browser-based wireless digital twin on NVIDIA Sionna RT GPU ray tracing: OSM scenes, multipath links and coverage maps.
- [Neural-Channel-Estimator-5G](https://github.com/taovietducofficial/Neural-Channel-Estimator-5G) `[2026-10]` - CNN and Transformer channel estimators for 5G NR built on NVIDIA Sionna.
- [NetMonster2Sionna](https://github.com/pietroguidetti02/NetMonster2Sionna) `[2026-04]` - Constructs realistic Sionna RT wireless digital twin scenes using OpenStreetMap and crowdsourced cellular tower data.
- [sionna-neural-ofdm-channel-estimation](https://github.com/s6ii5vii/sionna-neural-ofdm-channel-estimation) `[2026-11]` - Deep learning OFDM wireless channel estimation pipeline implemented using NVIDIA Sionna and TensorFlow.
- [spectrogram-segmentation](https://github.com/qoherent/spectrogram-segmentation) `[2026-05]` - Deep learning for 5G NR and LTE signal detection and identification in spectrograms.
- [AI-RAN-on-NPU](https://github.com/refresh3939/AI-RAN-on-NPU) `[2026-04]` - OFDM baseband transceiver on a Huawei Ascend 310B1 NPU.
- [ai-phy-neural-receiver-benchmark](https://github.com/obiedeh/ai-phy-neural-receiver-benchmark) `[2026-12]` - Compares DeepRx-style neural receivers with LS+LMMSE receivers on a Sionna 5G NR link.

### O-RAN AI/ML

- [O-RAN SC AIMLFW](https://docs.o-ran-sc.org/projects/o-ran-sc-aiml-fw-aiml-dashboard/en/latest/) - Modular ML pipeline for O-RAN: feature extraction, model training, storage and serving via Kubeflow/KServe. Hosted on **O-RAN SC Gerrit**.
- [O-RAN SC RIC ML xApps](https://wiki.o-ran-sc.org/display/RICAPP) - Suite of ML-based Near-RT RIC xApps: Anomaly Detection (UE classification), QoE Prediction (throughput forecasting), Traffic Steering (ML-informed handover). Hosted on **O-RAN SC Gerrit**.
- [5G-Spector](https://github.com/5GSEC/5G-Spector) `[2024-11]` - O-RAN compliant runtime intrusion detection xApp for L3 (RRC/NAS) cellular attack detection.
- [MobiWatch](https://github.com/5GSEC/MobiWatch) `[2025-08]` - O-RAN xApp using unsupervised deep learning to detect L3 cellular anomalies and attacks.
- [MobiFlow-Auditor](https://github.com/5GSEC/MobiFlow-Auditor) `[2026-11]` - O-RAN compliant xApp providing fine-grained, security-aware statistics monitoring over 5G RAN and UEs. Telemetry source for the MobiWatch detection xApp.
- [MobieXpert](https://github.com/5GSEC/MobieXpert) `[2026-10]` - First signature-based L3 cellular attack-detection xApp for O-RAN, complementing the deep-learning MobiWatch.
- [oai-anomaly-detection](https://github.com/teo-tsou/oai-anomaly-detection) `[2026-10]` - AI/ML framework for 5G anomaly detection plus closed-loop RB allocation and UE connectivity management on OpenAirInterface and FlexRIC.
- [MalO-RAN](https://github.com/wineslab/mal-o-ran) `[2026-03]` - Framework for evaluating data poisoning attacks on O-RAN AI-based xApps. From WiNES Lab.
- [ns-O-RAN-Gym](https://github.com/wineslab/ns-o-ran-gym) `[2025-04]` - Gymnasium-based RL environment for O-RAN with Traffic Steering and Energy Saving scenarios. From WiNES Lab.
- [ric-energy-optimization-xapp](https://github.com/Hamid-telco-ai/ric-energy-optimization-xapp) `[2026-04]` - AI-driven O-RAN xApp for energy-efficient RAN operation using closed-loop control and real-time telemetry.

### Network Optimization & Slicing

- [DeepCoMP](https://github.com/CN-UPB/DeepCoMP) `[2023-07]` - Dynamic multi-cell selection for cooperative multipoint (CoMP) using multi-agent deep RL.
- [Network Slicing Gym](https://github.com/jjalcaraz-upct/network-slicing) `[2024-11]` - OpenAI Gym environment for network slicing with model-based RL agent. Compatible with Stable-Baselines.
- [DeepNetSlice](https://github.com/AlexPasqua/DeepNetSlice) `[2024-05]` - RL tool for network slice placement (VNF placement). PyTorch + Stable-Baselines3. IEEE ICMLCN 2024.
- [DRL-GNN](https://github.com/knowledgedefinednetworking/DRL-GNN) `[2023-05]` - Combined DRL + GNN architecture for network routing optimization. Generalizes over arbitrary topologies.
- [RouteNet](https://github.com/knowledgedefinednetworking/demo-routenet) `[2023-03]` - GNN architecture for network performance modeling (delay, jitter, loss prediction). ACM SIGCOMM'19. See also [RouteNet-Fermi](https://github.com/BNN-UPC/RouteNet-Fermi).
- [O-RAN Intent-MANO](https://github.com/thc1006/O-RAN-Intent-MANO-for-Network-Slicing) `[2025-09]` - Intent-based MANO for O-RAN network slicing: natural-language intents mapped to QoS with automated E2E slice deployment.
- [RL-5G-RAN-slicing](https://github.com/raadsr15/RL-5G-RAN-slicing) `[2026-02]` - Reinforcement learning framework for dynamic 5G RAN network slicing using PPO.
- [NASP](https://github.com/fhgrings/NASP) `[2025-09]` - Network Slice as a Service platform for beyond-5G networks.
- [Virne](https://github.com/GeminiLight/virne) `[2026-09]` - Simulator and benchmark for NFV resource allocation: virtual network embedding, service function chain deployment and network slicing, with RL baselines.

### Simulation & RL Environments

- [mobile-env](https://github.com/stefanbschneider/mobile-env) `[2026-08]` - An open, minimalist Gym environment for autonomous coordination in wireless mobile networks.
- [ns3-gym](https://github.com/tkn-tub/ns3-gym) `[2026-02]` - OpenAI Gym integration with ns-3 for RL in networking research.
- [ns3-ai](https://github.com/hust-diangroup/ns3-ai) `[2026-09]` - Python-C++ bridge enabling AI frameworks (TensorFlow, PyTorch) to interact with ns-3 simulations.
- [RFRL Gym](https://github.com/vtnsi/rfrl-gym) `[2025-02]` - RL training environment for wireless communications: dynamic spectrum access, jamming scenarios.
- [ns3sionna](https://github.com/tkn-tub/ns3sionna) `[2025-12]` - ns-3 module bringing realistic Sionna ray-tracing channel simulation to ns-3.
- [ns-O-RAN-ns3-mmwave](https://github.com/wineslab/ns-o-ran-ns3-mmwave) `[2025-03]` - ns-O-RAN integration with the ns-3 mmWave module providing O-RAN E2 simulation on top of mmWave 5G/NR scenarios. From WiNES Lab.
- [ns3-iboran](https://github.com/Orange-OpenSource/ns3-iboran) `[2026-12]` - ns-3-based Open RAN simulation environment with native support for intent-based orchestration. From Orange.
- [ORCHAV](https://github.com/usnistgov/ORCHAV) `[2026-11]` - Scenario-driven orchestration and visualization workflows for Sionna RT radio propagation studies. From NIST.

### Datasets & Benchmarks

- [open-ran-commercial-traffic-twinning-dataset](https://github.com/wineslab/open-ran-commercial-traffic-twinning-dataset) `[2025-12]` - Partially supported by the O-RAN ALLIANCE, by the U.S. NSF under grants CNS-1925601, CNS-2112471 and CNS-2120447, by the U.S. NTIA’s PWSCIF under Award No. 25-60-IF011, by the bRAIN project PID2021-128250NB-I00 funded by MCIN/AEI/10.13039/50 1100011033, and by the European Union ERDF "A way of making Europe.".
- [5GMdata](https://github.com/lasseufpa/5gm-data) `[2022-05]` - Datasets and code for ML in 5G mmWave MIMO systems involving mobility.
- [ColO-RAN Dataset](https://github.com/wineslab/colosseum-oran-coloran-dataset) `[2024-09]` - Open dataset for ML-based xApps in O-RAN closed-loop control. DRL-based RAN slicing/scheduling. From WiNES Lab / IEEE TMC.
- [NetworkModelingDatasets](https://github.com/BNN-UPC/NetworkModelingDatasets) `[2025-10]` - Datasets for network modeling simulated with OMNet++. Companion to the RouteNet family.
- [TelecomTS](https://github.com/Ali-maatouk/TelecomTS) `[2026-05]` - Multi-modal telecom dataset from the Tele-LLMs team.
- [MM-TelcoBench](https://github.com/gagan-iitb/MM-TelcoBench) `[2025-11]` - Multimodal telecom benchmark for LLM evaluation: network operations, troubleshooting, PCAP analysis, 5G faults.
- [RANalyzer Dataset](https://github.com/wineslab/RANalyzer-Dataset) `[2026-04]` - End-to-end 5G performance measurement dataset useful for training and evaluating performance-prediction models. From WiNES Lab.
- [BostonTwin](https://github.com/wineslab/boston_twin) `[2025-07]` - Digital-twin dataset and API of Boston for ray-tracing-based wireless coverage and network simulation research. From WiNES Lab.
- [TeleTwin](https://github.com/ngkore/TeleTwin) `[2026-02]` - Digital twin of telecom towers. Web-based 3D visualization platform for telecom infrastructure modelling. From NGKore.
- [Colosseum O-RAN ComMag Dataset](https://github.com/wineslab/colosseum-oran-commag-dataset) `[2024-12]` - Dataset for the IEEE ComMag paper "Intelligence and Learning in O-RAN for Data-driven NextG Cellular Networks" from WiNES Lab.
- [5GDatasets](https://github.com/DLTeamTUC/5GDatasets) `[2025-07]` - Public 5G security datasets (PCAPs, CSVs, AMF logs) covering flooding, fuzzing and replay attacks against control- and user-plane. Generated on Open5GS, OAI, and Amarisoft cores.
- [deepsense-spectrum-sensing-datasets](https://github.com/wineslab/deepsense-spectrum-sensing-datasets) `[2025-12]` - Dataset for the paper D. Uvaydov, S. D’Oro, F. Restuccia and T. Melodia, "DeepSense: Fast Wideband Spectrum Sensing T...
- [cellular-mobility-research-dataset](https://github.com/melrosenetworks/cellular-mobility-research-dataset) `[2026-05]` - Cellular drive-test dataset for GNSS-independent positioning and mobility reconstruction research.
- [telcoaibench](https://github.com/open-experiments/telcoaibench) `[2026-08]` - Evaluations of AI models on telecom tasks, from the Telco-AIX team.
- [GSMA Open Telco evals](https://github.com/gsma-labs/evals) `[2026-06]` - Evaluations used in the GSMA Open Telco initiative to benchmark LLMs on telecom tasks.
- [TeleCom-Bench](https://github.com/ZTE-AICloud/TeleCom-Bench) `[2026-06]` - LLM benchmark with 12 evaluation sets and 22,678 telecom samples, from 3GPP knowledge to network agent workflows.
- [open-telco-datasets](https://github.com/bubbleran/open-telco-datasets) `[2026-06]` - Use-case driven open telco datasets from BubbleRAN.

---

## Security

### Security Exploitation/fuzzing Frameworks

- [5g-RF-Hack-RedTeam](https://github.com/KevinDevSecOps/5g-RF-Hack-RedTeam) `[2025-09]` - Red Team toolkit for 5G security research using SDR (HackRF, Flipper Zero, etc.) Hecho con ♦️por CK.
- [Modmobjam](https://github.com/PentHertz/Modmobjam) `[2023-04]` - A smart jamming proof of concept for mobile equipments that could be powered with Modmobmap tool.
- [sigover_injector](https://github.com/SysSec-KAIST/sigover_injector) `[2022-05]` - A tool for SigOver, signal overshadowing attack on the LTE broadcast signals in physical domain.
- [UE-based 5G Pentesting Framework](https://github.com/Barkhausen-Institut/UE-based-5G-Pentesting-Framework) `[2026-07]` - Functional and security testing of 5G networks from the UE perspective. From the Barkhausen Institut.
- [5G-Gibbon](https://github.com/Suffix30/5G-Gibbon) `[2025-12]` - 5G/4G LTE core network security testing toolkit with red- and blue-team capabilities.
- [MNSF](https://github.com/noz-co-id/MNSF) `[2026-04]` - Mobile Network Security Framework: SDR-based security testing across 2G-5G using OpenBTS, Osmocom, Open5GS and srsRAN.
- [SF5G](https://github.com/sfn-tools/sf5g) `[2025-12]` - Baseband security research toolkit ("Something From 5G").
- ⚠️ [SigPloit](https://github.com/SigPloiter/SigPloit) `[2019-12]` - Telecom Signaling Exploitation Framework - SS7, GTP, Diameter & SIP.
- [5GC_API_parse](https://github.com/PentHertz/5GC_API_parse) `[2021-07]` - 5GC API parse is a BurpSuite extension allowing to assess 5G core network functions, by parsing the OpenAPI 3.0 not supported by previous OpenAPI extension in Burp, and generating requests for intrusion tests purposes.
- [FirmWire](https://github.com/FirmWire/FirmWire) `[2026-08]` - FirmWire is a full-system baseband firmware emulation platform for fuzzing, debugging, and root-cause analysis of smartphone baseband firmwares.
- [5Ghoul](https://github.com/asset-group/5ghoul-5g-nr-attacks) `[2026-12]` - 5G NR attack and fuzzing framework targeting Qualcomm and MediaTek 5G baseband implementations.
- [hexagon_fuzz](https://github.com/srlabs/hexagon_fuzz) `[2025-10]` - A fuzzing framework for Qualcomm Hexagon baseband firmware using QEMU system emulation, from SRLabs.
- [SIPVicious](https://github.com/EnableSecurity/sipvicious) `[2026-07]` - SIP/VoIP security testing toolset for auditing SIP-based VoIP systems.
- [SIMurai](https://github.com/tomasz-lisowski/simurai) `[2024-08]` - SIM card fuzzer and security research tool (USENIX Security 2024). From the author of swSIM/swICC.
- [SentryPeer](https://github.com/SentryPeer/SentryPeer) `[2026-12]` - SIP honeypot for detecting and preventing VoIP fraud with peer-to-peer threat intelligence sharing. Also on [Codeberg](https://codeberg.org/SentryPeer/SentryPeer).
- [sip-honeypot](https://github.com/0xNslabs/sip-honeypot) `[2025-12]` - Low-interaction SIP honeypot in Python for monitoring VoIP scanning traffic.
- [Sni5Gect](https://github.com/asset-group/Sni5Gect-5GNR-sniffing-and-exploitation) `[2026-06]` - 5G NR sniffer and downlink injector framework with Wireshark support. From the 5Ghoul team.
- [LLFuzz](https://github.com/SysSec-KAIST/LLFuzz) `[2026-03]` - Over-the-air dynamic testing framework for cellular baseband lower layers (PDCP, RLC, MAC, PHY). Found 11 unknown memory corruptions. USENIX Security 2025. From KAIST.
- [CITesting](https://github.com/SysSec-KAIST/CITesting) `[2025-10]` - Systematic testing of context integrity violations in LTE core networks. ACM CCS '25 Distinguished Paper. From KAIST.
- [BaseBridge](https://github.com/FirmWire/BaseBridge) `[2025-05]` - FirmWire extension that bridges emulation and over-the-air testing by restoring connection state from physical phone memory dumps. Up to 5x fuzzing coverage boost.
- [ShannonLoader](https://github.com/FirmWire/ShannonLoader) `[2026-11]` - Ghidra plugin for reverse engineering Samsung Shannon baseband firmware.
- [5G_ciphered_NAS_decipher_tool](https://github.com/PentHertz/5G_ciphered_NAS_decipher_tool) `[2025-11]` - Python tool to decipher 5G ciphered NAS messages and export to Wireshark pcap. From PentHertz.
- [gea-implementation](https://github.com/P1sec/gea-implementation) `[2026-03]` - GEA-1 and GEA-2 (GPRS Encryption Algorithm) stream cipher implementations in C, Python, and Rust. From P1 Security.
- [BaseSpec](https://github.com/SysSec-KAIST/BaseSpec) `[2021-03]` - Comparing cellular L3 protocol messages between 3GPP spec documents and baseband firmware implementations. From the LTESniffer team at KAIST.
- [DoLTEst](https://github.com/SysSec-KAIST/DoLTEst) `[2022-08]` - Negative testing framework for finding non-standard-compliant bugs in LTE protocol implementations of UEs. From KAIST.
- [Mirage](https://github.com/PentHertz/mirage) `[2025-04]` - Powerful and modular framework for security analysis of wireless communications (Bluetooth, Wi-Fi, Zigbee, and more). From PentHertz.
- [WatchingTheWatchers](https://github.com/SysSec-KAIST/WatchingTheWatchers) `[2024-03]` - Tools for video identification on LTE networks. From KAIST.
- [FISSURE](https://sourceforge.net/projects/fissure.mirror/) - RF and reverse engineering framework for signal intelligence, protocol analysis, and attack detection. Hosted on **SourceForge**.
- ⚠️ [Daedalus](https://github.com/IQTLabs/Daedalus) `[2024-05]` - Defensive response options for securing a 5G core network. From IQT Labs.
- [CVE-2025-36911 exploit](https://github.com/PentHertz/CVE-2025-36911-exploit) `[2026-01]` - Exploit for CVE-2025-36911 in Python for security testing. From PentHertz.
- [DIKEUE](https://github.com/SyNSec-den/DIKEUE) `[2023-06]` - Automated testing framework for LTE/5G UE protocol noncompliance. USENIX Security 2021.
- [hermes-spec-to-fsm](https://github.com/SyNSec-den/hermes-spec-to-fsm) `[2024-10]` - Extract finite state machines from 3GPP spec prose for protocol verification and fuzzing.
- [simurai-usenixsec2024-ae](https://github.com/tomasz-lisowski/simurai-usenixsec2024-ae) `[2026-05]` - Artifact evaluation code for the SIMurai SIM fuzzer USENIX Security 2024 paper.
- [pqproto](https://github.com/ngkore/pqproto) `[2025-10]` - Practical framework for experimenting with post-quantum cryptography in security protocols.
- [security-intents](https://github.com/5GSEC/security-intents) `[2024-03]` - Repository of 5G security intent templates in standard format for automated policy enforcement.
- [blue-merle](https://github.com/srlabs/blue-merle) `[2026-10]` - Enhances anonymity and reduces forensic traceability of 4G mobile Wi-Fi routers (IMEI change, MAC randomization). From SRLabs.
- [5GC_API_Pentest](https://github.com/PentHertz/5GC_API_Pentest) `[2025-12]` - Burp Suite extension for 5G Core SBI security testing with automated NF discovery, IMSI enumeration, OAuth2 workflows, and OpenAPI fuzzing. Successor to 5GC_API_parse. From PentHertz.
- [shannon_modem_loader](https://github.com/alexander-pick/shannon_modem_loader) `[2025-01]` - Samsung Exynos/Shannon baseband firmware loader for IDA Pro 8.x/9.x. Enables reverse engineering of Shannon modem firmware.
- [URH-NG](https://github.com/PentHertz/urh-ng) `[2026-07]` - Universal Radio Hacker Next Generation. Investigate wireless protocols, demodulate/decode signals, and analyze RF communications. Successor to URH. From PentHertz.
- [sigover_gen_sample](https://github.com/SysSec-KAIST/sigover_gen_sample) `[2022-05]` - Signal overshadowing sample generator for LTE broadcast signals. Companion to sigover_injector. From KAIST.
- [5GBaseChecker](https://github.com/SyNSec-den/5GBaseChecker) `[2025-01]` - Differential-testing security analysis framework for the control plane of 5G basebands. Evaluated on 17 commercial 5G basebands and 2 open-source UEs; uncovered 22 issues. USENIX Security '24.
- [py5sig](https://github.com/ANSSI-FR/py5sig) `[2025-11]` - ANSSI-published Python tool that auto-builds 5G signalling messages and fuzzes the SBI interfaces of a 5G core.
- [5Greplay](https://github.com/Montimage/5Greplay) `[2026-03]` - Tool for modifying and replaying captured 5G protocol traffic, enabling attack injection and fuzzing of 5G core/RAN deployments. From Montimage.
- [FuzzyDoo](https://github.com/gabrielepongelli/FuzzyDoo) `[2026-01]` - Mutation-based, structure-aware fuzzer purpose-built for 5G core networks (NGAP/NAS/PFCP/SBI).
- [U-Fuzz](https://github.com/asset-group/U-Fuzz) `[2025-07]` - Universal fuzzing framework for IoT/wireless protocols from the ASSET group, targeting stateful protocol stacks across radio technologies.
- [ORANClaw](https://github.com/asset-group/ORANClaw-E2-MitM-Fuzzing) `[2026-05]` - Fuzzes the O-RAN E2 interface via a MitM setup between RIC and E2 nodes. From the ASSET group.
- [AirBugCatcher](https://github.com/asset-group/air-bug-catcher) `[2024-12]` - Detection of bugs in over-the-air wireless protocol implementations. From the ASSET group.
- [FirmKit](https://github.com/SysSec-KAIST/FirmKit) `[2022-07]` - IoT firmware vulnerability analysis tool based on binary code similarity (BCSA). From the KAIST group behind BaseSpec/LTESniffer.
- [extractor](https://github.com/srlabs/extractor) `[2025-11]` - SRLabs Android firmware image extraction tool. Companion utility to their baseband and modem research workflow.
- [SentryFlow](https://github.com/5GSEC/SentryFlow) `[2025-05]` - 5G API observability and security platform monitoring SBA/HTTP2 5GC API traffic for anomalies and abuse.
- [nimbus](https://github.com/5GSEC/nimbus) `[2025-08]` - Intent-driven security automation framework for 5G/cloud-native deployments from the 5GSEC group.
- [Loris](https://github.com/SyNSec-den/Loris) `[2026-08]` - Stateful fuzzing framework for commercial baseband firmware (analyzer + emulator + fuzzer). IEEE S&P 2025. From the SyNSec group at PSU.
- [InvaRAN](https://github.com/SyNSec-den/INVARAN) `[2026-03]` - Invariant-guided logical testing of O-RAN controllers. Trace instrumentation, Daikon-based invariant inference, and grammar-aware fuzzing for xApps. From the SyNSec group.
- [closed-loop-5g-resilience](https://github.com/Montimage/closed-loop-5g-resilience) `[2026-03]` - Research prototype of a closed-loop resilience framework for 5G core networks: monitoring, alert-driven mitigation, non-regression testing. From Montimage.
- [advisories](https://github.com/EnableSecurity/advisories) `[2026-11]` - Security advisories published by Enable Security
- [sniffmap](https://github.com/P1sec/sniffmap) `[2014-12]` - sniffmap: Map of probable Internet network interception
- [E2IBS-5G-Authentication](https://github.com/SyNSec-den/E2IBS-5G-Authentication)
- [5g-threat-detector](https://github.com/SyNSec-den/5g-threat-detector)
- [MobiDojo](https://github.com/5GSEC/MobiDojo) `[2025-09]` - Virtual security combat platform for 5G with one-click OAI-based deployment and a web GUI for protocol-level security testing, no RF hardware required. From the 5GSEC group.
- [sippts](https://github.com/Pepelux/sippts) `[2026-11]` - Set of tools to audit SIP-based VoIP systems (scanning, enumeration, brute-force, interception). Companion to SIPVicious.
- [OTABase](https://github.com/OTABase/OTABase) `[2025-09]` - Over-the-air testing framework for detecting memory crashes in commercial LTE basebands.
- [AppleC4000](https://github.com/nlitsme/AppleC4000) `[2025-11]` - Tools for reverse engineering the Apple C4000 baseband firmware.
- [LoraCraft](https://github.com/pinarsadioglu/loracraft) `[2026-08]` - Offensive security testing framework for LoRaWAN: protocol attacks, RF-layer testing and target fingerprinting.
- [shannon_S5400_S5540](https://github.com/ntpopgetdope/shannon_S5400_S5540) `[2025-08]` - Code skeleton for the Samsung S5400 5G baseband and S5540 RF transceiver as integrated on Google Tensor G5.
- [DeDECTive](https://github.com/SarahRoseLives/DeDECTive) `[2026-11]` - Cross-platform DECT scanner and voice decoder for HackRF One and SDRplay RSP, with GUI and CLI. No GNU Radio necessary.
- [Mr.SIP](https://github.com/meliht/Mr.SIP) `[2026-09]` - SIP security assessment framework for VoIP penetration testers: discovery, enumeration, flooding and spoofing modules.
- [bluebox](https://github.com/jesusprubio/bluebox) `[2026-12]` - Collection of exploits for VoIP products.
- [IMSIsting](https://github.com/yslxotwod/IMSIsting) `[2026-11]` - GTK4 cellular security toolkit for Linux built on Osmocom, covering GSM, UMTS, LTE and NR modules.
- [SIP2Shell](https://github.com/DeathShotXD/SIP2Shell) `[2026-11]` - Exploit, scanner and vulnerable/patched Docker lab for a FreeSWITCH remote command execution through a SIP MESSAGE.

### IMSI Catcher Detection

See also: [Diagnostics, Monitor mode](#diagnostics-monitor-mode).

- ⚠️ [CrocodileHunter](https://github.com/EFForg/crocodilehunter) `[2023-02]` - Crocodile Hunter is a tool to hunt fake eNodeBs, also known commonly as hailstorm, stingray, cell site simulators, or IMSI catchers. It works by listening for broadcast messages from all of the 4G stations in the area, inferring their location, and looking for unusual activity. From the EFF.
- [Rayhunter](https://github.com/EFForg/rayhunter) `[2026-12]` - Rust tool to detect cell site simulators (IMSI catchers) on an Orbic mobile hotspot, from the EFF.
- [IMSI-catcher](https://github.com/Oros42/IMSI-catcher) `[2026-06]` - Python tool using gr-gsm to display IMSI numbers of cellphones around you.
- [Android-IMSI-Catcher-Detector](https://github.com/CellularPrivacy/Android-IMSI-Catcher-Detector) `[2026-12]` - Android app to detect IMSI catchers, StingRays, and silent SMS.
- [SentryRadio](https://github.com/fzer0x/SentryRadio) `[2026-12]` - Android forensic tool (Xposed/Magisk/KSU) to detect IMSI catchers, cell site simulators, suspicious network downgrades and silent SMS.
- [IMSICatcherDetector (Marlin)](https://github.com/eylonK14/IMSICatcherDetector) `[2025-08]` - Detects IMSI-catchers/Stingrays via statistical analysis of identity-exposing messages, implementing the Marlin methodology from NDSS 2025 (claimed 99.9% detection rate).
- [Tower-Hunter](https://github.com/Ringmast4r/Tower-Hunter) `[2026-12]` - Cell tower logger and anomaly detector for Linux mobile devices. Logs tower data with GPS, monitors cellular connections, and flags suspicious base stations.
- [rayhunter-enhanced](https://github.com/drinkingc0ffee/rayhunter-enhanced-f1) `[2026-11]` - Enhanced fork of EFF Rayhunter for IMSI-catcher detection. Two active variants: [GPS correlation + advanced analysis](https://github.com/drinkingc0ffee/rayhunter-enhanced-f1) and an [Orbic hotspot build](https://github.com/drinkingc0ffee/rayhunter-enhanced-2).
- [raypager](https://github.com/tschakram/raypager) `[2026-05]` - Rayhunter port for the GL-E750V2 (Mudi V2) travel router, integrating OpenCelliD and Blue Merle as part of a Chasing-Your-Tail counter-surveillance ecosystem.
- [GSM-Cipher-Sensor](https://github.com/mclab-hbrs/GSM-Cipher-Sensor) `[2025-06]` - SDR-based sensor that captures GSM Cipher Mode Command messages to detect weak/absent A5 encryption (an IMSI-catcher indicator).
- [SS7-Diameter-ShadowCell](https://github.com/zencefilefendi/SS7-Diameter-ShadowCell) `[2026-05]` - Cellular network anomaly detection platform against SS7/Diameter tracking and IMSI catchers.
- ⚠️ [~~Norypt-IMSI-Catcher~~](https://github.com/norypt-prv/Norypt-IMSI-Catcher) `[2026-04]` - Passive cellular security monitor for the TP-Link M7350 hotspot detecting IMSI catchers, 2G downgrades, and null ciphers.
- [ICdetector](https://github.com/Alexisgordr/ICdetector) `[2026-11]` - Open-source Android cellular anomaly auditor for IMSI-catcher research, no root required.
- [argus-db](https://github.com/kevwillow/argus-db) `[2026-12]` - Provenance-tracked database of wireless identifiers for surveillance equipment, including cell site simulators, for use by detection tooling.
- [CASTNET](https://github.com/JulianBurns85/CASTNET) `[2026-06]` - Distributed IMSI catcher detection and trilateration network with a live map dashboard, built alongside Rayhunter.
- [rayhunter-mudi7](https://github.com/shark-fi/rayhunter-mudi7) `[2026-07]` - EFF Rayhunter IMSI-catcher detector ported to the GL.iNet GL-E5800 (Mudi 7) as an OpenWrt package.
- [canary](https://github.com/JulianBurns85/canary) `[2026-12]` - IMSI catcher detection utility for GrapheneOS analyzing Android CellInfo telemetry and baseband events.
- [argus-pager](https://github.com/tschakram/argus-pager) `[2026-04]` - Counter-surveillance and IMSI-catcher detector payload for the WiFi Pineapple Pager integrating Rayhunter.
- [CellGuard](https://github.com/seemoo-lab/CellGuard) `[2026-10]` - iOS research app that analyzes baseband packets to detect rogue base stations. From SEEMOO Lab.
- [radioguard](https://github.com/pushkarreddyy/radioguard) `[2026-10]` - Android service that detects IMSI catchers, 2G SMS blasters and 4G aLTEr attacks.
- [rfwatch](https://github.com/plusmalias/rfwatch) `[2026-12]` - Offline Android counter-surveillance app that detects IMSI catchers, trackers and skimmers with the phone's radios.

### Security Research & Reports

- [Positive Technologies Telecom Reports](https://www.ptsecurity.com/ww-en/analytics/telecom-attacks/) - In-depth reports on SS7, Diameter, and GTP vulnerabilities in mobile networks.
- [Mobilesecurity.be](https://www.yourdigitalresearch.be/research/) - Academic mobile security research and publications.
- [whatsapp-census](https://github.com/sbaresearch/whatsapp-census) `[2025-11]` - Artifacts from the SBA Research study enumerating WhatsApp accounts at scale via phone numbers, quantifying messenger metadata exposure.
- [pq-suci-5g](https://github.com/raj-atg/pq-suci-5g) `[2026-11]` - Post-quantum (ML-KEM) SUCI on a 5G standalone core with Open5GS and UERANSIM.
- [VulnWitness](https://github.com/Yuning-J/VulnWitness) `[2026-11]` - Telecom-focused CVE search with product/version queries and protocol threat context, via CLI, REST and MCP.

### Videos and papers

- [Exploiting Possible 5G Vulnerabilities](https://blog.3g4g.co.uk/2019/10/exploiting-possible-5g-vulnerabilities.html) a blog post on the 3G/4G blog about the latest HITB talk describing attack in 5G.
- [USENIX19 Hiding in Plain Signal:Physical Signal Overshadowing Attack on LTE](https://www.usenix.org/system/files/sec19-yang-hojoon.pdf) - SigOver - Overriding LTE broadcast message using signal capture effect and good enough time synchronization.
- [HITB talk : 4G LTE Man in the Middle Attack with a Hacked Femtocell](https://gsec.hitb.org/materials/sg2019/D2%20-%204G%20LTE%20Man%20in%20the%20Middle%20Attacks%20with%20a%20Hacked%20Femtocell%20-%20Xiaodong%20Zou.pdf) - high level talk on hacking 4G smallcell, sourcing, tools, opportunities including on S1 gateway.
- [Vulnerabilities in 5G](https://infosec.sintef.no/en/informasjonssikkerhet/2019/08/new-vulnerabilities-in-5g-security-architecture-countermeasures/) New vulnerabilities in 5G Security Architecture & Countermeasures.
- [QPSI-2019-LTEFuzz](https://www.youtube.com/watch?v=1ns46Uy1lM0&feature=youtu.be) - Security analysis of the LTE control plane with LTEFuzz, talk regarded at QPSI Product Security Summit.
- [LTEInspector: A Systematic Approach for Adversarial Testing of 4G LTE](https://www.youtube.com/watch?v=Cf6-O63vVdI) - Talk about LTE vulnerability research at NDSS 2018.
- [SS7: Locate. Track. Manipulate.](https://media.ccc.de/v/31c3_-_6249_-_en_-_saal_1_-_201412271715_-_ss7_locate_track_manipulate_-_tobias_engel) - Talk about SS7 vulnerability at 31C3.
- [SS7map : mapping vulnerability of the international mobile roaming infrastructure](https://media.ccc.de/v/31c3_-_6531_-_en_-_saal_6_-_201412272300_-_ss7map_mapping_vulnerability_of_the_international_mobile_roaming_infrastructure_-_laurent_ghigonis_-_alexandre_de_oliveira) - Talk about SS7 vulnerability and introduction to [SS7map](https://ss7map.p1sec.com/) at 31C3.
- [Advanced interconnect attacks](https://media.ccc.de/v/camp2015-6785-advanced_interconnect_attacks) - Talk about GTP interconnection security at Chaos Communication Camp 2015.
- [Mobile Data Interception from the Interconnection Link](https://media.ccc.de/v/34c3-8879-mobile_data_interception_from_the_interconnection_link) - Talk about Diameter interconnection security at 34C3.
- [On the Challenges of Automata Reconstruction in LTE Networks](https://www.syssec.ruhr-uni-bochum.de/media/emma/veroeffentlichungen/2021/06/02/LTE-Automata-WiSec21.pdf) - In this paper, the authors explore active automata learning for 4G/LTE protocol state machines. [video](https://www.youtube.com/watch?v=0OERPpdeJi8)
- [SS7 and SIGTRAN in 2G/3G networks](https://people.osmocom.org/tnt/osmodevcall/osmodevcall-20210514-laforge-ss7-sigtran_h264_420.mp4) - An introduction to SS7/SIGTRAN stack, including the history, use cases, roles of each layer, and how SS7-speaking equipment works.
- [Hiding in plain signal: Physical signal overshadowing attack on LTE](https://syssec.kaist.ac.kr/pub/2019/sec19-yang-hojoon.pdf) - n this paper, for the first time, we present a signal injection attack that exploits the funda- mental weaknesses of broadcast messages in LTE and mod- ifies a transmitted signal over the air.

### Writeups

- [GSM capture, analysis and decoding](http://domonkos.tomcsanyi.net/?p=418) - Four-post series on GSM cellular signal analysis.

## Learning Resources

### Documentation & Standards

- [ShareTechNote](http://www.sharetechnote.com/) - An impressive repository of knowledge for the cellular telco world. Highly recommended for beginners.
- [Techplayon](https://www.techplayon.com/) - Excellent 4G/5G tutorials with clear diagrams and explanations.
- [EventHelix](https://www.eventhelix.com/lte/) - Protocol sequence diagrams for LTE/5G signaling flows. See also the [5G NR connection lifecycle](https://www.eventhelix.com/5G/nr-connection-lifecycle/) walkthrough (registration, PDU session setup, mobility, release).
- [3GPP specs](http://www.3gpp.org/ftp/Specs/html-info/36-series.htm) - Official 3GPP specifications.
- [GSMA Specifications](https://www.gsma.com/solutions-and-impact/technologies/networks/gsma_resources/) - Official GSMA specs for eSIM, roaming, interconnect, and more.
- [Getsi](https://getsi.org/) - Easy search engine for 3GPP specs.
- [speX](https://spex.cor-net.org) - Accessible 3GPP specs (PDF, DOC, HTML), [can be self-hosted](https://github.com/CoRfr/spex-3gpp).
- [3gpp.guru](https://3gpp.guru) - Look up 3GPP abbreviations.
- [3GPP-overall-architecture](https://github.com/nickel0/3GPP-Overall-Architecture) `[2021-11]` - Very detailed, high-res PDF of the overall 3GPP architecture.
- [3GPP Architecture Explorer](https://github.com/nickel0/3gpp-architecture-explorer) `[2026-06]` - Interactive graph explorer for the complete 2G-5G 3GPP architecture, by the author of 3GPP-Overall-Architecture.
- [Wireless frequency bands](http://niviuk.free.fr/) - Come for the frequency calculator, stay for the other cellular resources.
- [RCS on iOS Support Tracker](https://cupboardunderscore.github.io/ios-rcs/) - Tracks which mobile carriers worldwide support RCS messaging on iOS devices, organized by country.
- [CNTT](https://cntt-n.github.io/CNTT/) - Reference specifications for NFVI from Vodafone, Telstra, Orange, and others.
- [tool3rd](https://github.com/proj3rd/tool3rd) `[2026-02]` - Assistant for 3GPP telecommunication development.
- [3gpp-citations](https://github.com/martisak/3gpp-citations) `[2023-11]` - 3GPP Bibtex entry generator.
- [SA5 MnS APIs](https://forge.3gpp.org/rep/sa5/MnS) - 3GPP SA5 Management and Orchestration OpenAPI specifications and YANG data models. Hosted on **3GPP Forge**.
- [Introduce to 5GC](https://github.com/ianchen0119/Introduce-to-5GC) `[2022-07]` - 5GC & Cloud Native handbook (Traditional Chinese).
- [specpilot](https://github.com/herlesupreeth/specpilot) `[2025-08]` - AI-powered 3GPP specification assistant. From the author of docker_open5gs.
- [3gpp-crawler](https://forge.3gpp.org/rep/reimes/3gpp-crawler) - CLI tool to crawl 3GPP FTP server, cache TDocs data, return structured JSON/YAML. Hosted on **3GPP Forge**.
- [5G_APIs](https://forge.3gpp.org/rep/all/5G_APIs) - Official 3GPP 5G API definitions (OpenAPI/Swagger). REL-20. Hosted on **3GPP Forge**.
- [3GPP Meeting Tools](https://github.com/telekom/3gpp-meeting-tools) `[2026-12]` - Deutsche Telekom-maintained tools for the day-to-day execution of 3GPP meetings (TDoc handling, agenda parsing). Useful for delegates.
- [MNO List](https://github.com/CursedHardware/mno-list) `[2026-03]` - Curated list of mobile network operators with metadata, broader than the canonical PLMN list. Useful for SIM/eSIM tooling.
- [Telco-Spaghetti](https://github.com/leecowdrey/Telco-Spaghetti) `[2026-07]` - SVG architecture posters illustrating real-world telco OSS/BSS and 4G/5G access/transport "spaghetti". Handy didactic reference.
- [SA3-LI formal language specifications](https://forge.3gpp.org/rep/sa3/li) - Authoritative repo for 3GPP SA3-LI lawful-interception XSD/JSON schemas and formal-language specs (TS 33.128 family). Hosted on **3GPP Forge**.
- [Private 5G Book](https://github.com/SystemsApproach/private5g) `[2025-11]` - Open-source book on private 5G networks from the Systems Approach series (Peterson, Sunay, Davie).
- [telco.wtf](https://github.com/FEEDFACE-COM/telco.wtf) `[2026-03]` - DNS zone, web service and CLI to look up telecom acronyms.
- [Carrier Lab](https://3gpp.cyyself.name) - Hands-on guide to build a private cellular network: Wi-Fi Calling with eSIMs you create, SIM-based Wi-Fi, LTE and VoLTE with Open5GS, and a DIY eUICC. Uses easyims, esp32-euicc and freersp. [Source](https://github.com/cyyself/3gpp.cyyself.name).

### Blogs

- [Nick vs Networking](https://nickvsnetworking.com/category/plmn/) - Telecommunications network engineering, from legacy to cutting-edge.
- [The 3G4G Blog](https://blog.3g4g.co.uk) - Latest news and information on 3G, 4G, 5G wireless technologies.
- [How LTE Stuff Works?](https://howltestuffworks.blogspot.com/) - In-depth blog on 4G/5G by a 3GPP Engineer.
- [Yoshiyuki Kurauchi](https://wmnsk.com/posts/) - Blog posts by a telecom/networking/security enthusiast.
- [Cloud Telco Hub](https://cloudtelcohub.com/posts/) - Blog by Hossein Yavari on mobile core and signaling: Diameter, SS7/SIGTRAN, IMS, 5G UPF and NTN, with code and benchmarks.
- [Frédéric Launay](http://blogs.univ-poitiers.fr/f-launay/) - 🇫🇷 French blog on 4G/5G mobile networks.
- [GTP-Guard articles](https://gtp-guard.org/articles/) - Design deep-dives on GTP-Guard and high-performance 5G UPF internals (XDP, PFCP, CPU scheduling) by the author of gtp-guard/keepalived. Notable posts:
  - [5G UPF: Smart Session Placement](https://gtp-guard.org/articles/5g-upf-smart-session-placement/) `[2026-04]` - Trend-based, multi-metric CPU scheduling using a Weighted Score Composite over sessions/load/bandwidth/PPS with constraint-based hard limits for SLA differentiation.
  - [5G UPF: From Flow Steering to Session Affinity](https://gtp-guard.org/articles/5g-upf-from-flow-steering-to-session-affinity/) `[2026-04]` - Integrates range partitioning into PFCP so session creation becomes a line-rate scheduling decision, aligning TEID, IP pool, and CPU resources via `range-partition`, `flow-steering-policy`, and `cpu-sched-group` objects.
  - [Per-Core CPU Load Measurement](https://gtp-guard.org/articles/cpu_load_measurement/) `[2026-04]` - Why `/proc` metrics miss inline XDP/NAPI softirq work, and how GTP-Guard uses `PERF_COUNT_HW_REF_CPU_CYCLES` hardware counters for accurate per-core load.
  - [5G UPF: Pump Up the Volume!](https://gtp-guard.org/articles/5g-upf-pump-up-the-volume/) `[2026-03]` - Hardware foundations for 800 Gbps UPF throughput: NIC queue pinning, IRQ affinity, and range-partitioning math over TEID/IP sub-prefixes.

### Presentations & Slides

- [Kubernetes networking in the telco space](https://wiki.lfnetworking.org/download/attachments/328197/KubernetesNetworkingInTheTelcoSpace-Csatari.pdf?version=1&modificationDate=1522083330000&api=v2)
- [How the CCC Camp 2019 LTE network works](http://people.osmocom.org/laforge/slides/cccamp2019-how_the_camp_lte_works.pdf) - Reusing commercial Ericsson 4G units.

### YouTube Channels

- [Penthertz](https://www.youtube.com/@Penthertz) - RF Hacking, Software-Defined Radio, tips and tricks.

## Organizations

Key organizations driving open source telecom development:

- [Osmocom](https://osmocom.org) - Umbrella for numerous open source mobile communications projects. Great presentations at [OsmoDevCon](https://osmocom.org/projects/osmo-dev-con/wiki/OsmoDevCon) and [OsmoDevCall](https://osmocom.org/projects/osmo-dev-con/wiki/OsmoDevCall).
- [Telecom Infra Project](https://www.telecominfraproject.com) - Facebook-initiated project, the OpenCompute of telecom.
- [3GPP Forge](https://forge.3gpp.org/rep/explore) - Official code forge for the 3GPP organization.
- [O-RAN Alliance](https://www.o-ran.org/) - Open Radio Access Network standards.
- [ETSI Forge](https://forge.etsi.org/) - Official ETSI code forge hosting test suites, APIs and reference implementations for telecom standards (NFV, MEC, TTCN-3). Hosted on **GitLab**.
- [ETSI Labs](https://labs.etsi.org/) - ETSI's development platform hosting open source implementations: TeraFlowSDN, OpenCAPIF, OpenSlice, OpenOP, and more. Hosted on **GitLab**.
- [Libre Space Foundation](https://libre.space/) - Non-profit for open source hardware and software in space, including SatNOGS ground station network and UPSat satellite.
- [CAMARA](https://github.com/camaraproject) - Linux Foundation project defining open, standardized telco network APIs such as Quality on Demand, Location, SIM Swap and Number Verification.

## Community

### Discord

- [Open5GS](https://discord.gg/M9ARcyvV) - Open5GS community chat.

### Reddit

- [r/cellulartechnology](https://reddit.com/r/cellulartechnology) - Community discussions on cellular technology and mobile networks.
- [r/RTLSDR](https://reddit.com/r/RTLSDR) - SDR community with cellular signal reception discussions.

### Slack

- [Magma](https://slack.magmacore.org/) - Magma project community.

### Mailing Lists

- [OpenBSC / Osmocom](https://lists.osmocom.org/mailman/listinfo/openbsc)
- [Osmocom Discourse Forum](https://discourse.osmocom.org/)
- [OAI-user](http://lists.eurecom.fr/sympa/arc/openair5g-user) / [OAI-devel](http://lists.eurecom.fr/sympa/arc/openair5g-devel)
- [OAI Core Network](http://lists.eurecom.fr/sympa/arc/openaircn-user)
- [Magma-dev](https://groups.google.com/forum/#!forum/magma-dev) / [Magma-announce](https://groups.google.com/forum/#!forum/magma-announce)

### Notable GitHub Issues & Discussions

- [SCTP Kubernetes support](https://github.com/kubernetes/community/pull/2276)
- [SRSENB: Add SIB7 (GERAN neighbor) support](https://github.com/srsLTE/srsLTE/pull/361)

## Related Lists

- [awesome-5g](https://github.com/calee0219/awesome-5g) `[2026-02]` - 5G-specific projects and resources.
- [awesome-rtc-hacking](https://github.com/EnableSecurity/awesome-rtc-hacking) `[2026-06]` - Curated list of VoIP, WebRTC, and VoLTE security resources. From the SIPVicious team.
- [awesome-ai-oran](https://github.com/LynchXLQ/awesome-ai-oran) `[2026-03]` - Curated list of AI/ML research papers and tools for O-RAN. Covers DRL, GNN, LLMs, and more applied to O-RAN.
- [Paper-with-Code (Wireless DL)](https://github.com/ML4Comm-Netw/Paper-with-Code-of-Wireless-communication-Based-on-DL) `[2023-07]` - Massive curated collection of deep learning papers with code for wireless communication.
- [RIS-Codes-Collection](https://github.com/ken0225/RIS-Codes-Collection) `[2026-10]` - Complete collection of codes for RIS/IRS research including DL/RL approaches for beamforming and channel estimation.
- [GNN-Communication-Networks](https://github.com/jwwthu/GNN-Communication-Networks) `[2026-10]` - Curated collection of GNN research for communication networks. Covers traffic prediction, routing, spectrum sensing.
- [Cellular-Security-Papers](https://github.com/onehouwong/Cellular-Security-Papers) `[2026-03]` - Collection of papers, repos, talks, and tools for cellular security and privacy.
- [Awesome-Cellular-Hacking](https://github.com/W00t3k/Awesome-Cellular-Hacking) `[2026-12]` - Curated list of cellular hacking resources: baseband research, signalling tools and radio hardware.

## Contributing

Contributions welcome! Please read the contribution guidelines first. Open a PR or issue to add new resources.

## License

[MIT](LICENSE)
