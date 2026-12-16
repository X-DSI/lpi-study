----
## 2026-06-01 · Monday · W0S0 · [Setting up LPI Journal and Folder Structure]

**Objectives touched: Nothing yet**
**Time: 3hrs**

### What I learned

- I have setup a jornaling template, that can load for each day and then I can journal in it.
- The bach script only appends to the (lpi-journal.md) file.

### Commands I ran

| Command | What it does |
|---------|--------------|
|  |  |

### Struggled with / questions

-

### Checkpoint status

- [ ]

---

## 2026-06-02 · Tuesday · W0S1 · [Changes on the plan]

**Objectives touched: 0.1**
**Time: .30 mins**

### What I learned

- Have setup ubuntu machine on UTM for lab work.

### Commands I ran

| Command | What it does |
| ------- | ------------ |
|         |              |

### Struggled with / questions

- Do a step/bash script for opening the journal with just one command like, #lpi-journal

### Checkpoint status

- [ ]

---

## 2026-07-01 · Wednesday · W1S1 · [Linux evolution, distros & FOSS]

**Objectives touched: 1.1**
**Time: 1.5 hours**

### What I learned

- About the evolution of Linux
- Different distros and how it's maintained
- FOSS and it's benifits and advantages over counterpart

### Commands I ran

| Command | What it does |
| ------- | ------------ |
|         |              |

### Struggled with / questions

-

### Checkpoint status

- [ ]

---

## 2026-11-18 · Wednesday · W1S1 · [101.1 Determine and configure hardware settings]

**Objectives touched:101.1**
**Time:1 hour**

### What I learned

- There needs to be a standard for instruction sets and device communication
- Until mid 2000s, it was BIOS (Basic Input/Output System)
- since the first decade of 2000s, it has been UEFI (Unified Extensible Firmware Interface)
- Both are used interchangeble since they fulfill the same basic purpose
- Devices (PCs) have a device activation key assigned by the manufacturers like F2 or F12 or Del.
- Two ways to identify hardware resources in Linux
  - to use specialized Commands
  - to read specific files inside special filesystems
-

### Commands I ran

| Command                             | What it does                                                                                |
| ----------------------------------- | ------------------------------------------------------------------------------------------- |
| lspci                               | This cmd shows all the devices connected to the PCI (Peripheral Component Interconnect) bus |
| lspci -s specific device address -v | This cmd shows specific device details                                                      |

### Struggled with / questions

-

### Checkpoint status

- [ ]

---

## 2026-12-15 · Tuesday · W_S_ · [session title here]

**Objectives touched:**
**Time:**

### What I learned

- Commands to inspect hardware: lspci and lsusb
- Commands to manage kernel modules: lsmod and modprobe
- Hardware related files and found in the pesudo-filesystem: /proc and /sys
- Storage device related file are mounted to as the storage decive mount to: /dev

### Commands I ran

| Command                  | What it does                                                              |
| ------------------------ | ------------------------------------------------------------------------- |
| lspci                    | list all the pci Peripheral devices                                       |
| lspci -s "Address" -k    | shows kernel modules that are in use with this pci device                 |
| lsusb                    | list all the usb devices and ports that are available and connected       |
| lsusb -v -d "ID"         | Gives more information about a specific usb device                        |
| lsusb -t                 | shows the details as a hierarchial tree                                   |
| lsmod                    | list all the loaded modules                                               |
| modprobe -r "Modulename" | loads and unloads the modulename mentioned                                |
| modinfo "Modulename"     | shows all the details about the module                                    |
| modinfo -p "Modulename"  | Shows only the parameters and hide all other information about the Module |

### Struggled with / questions

-

### Checkpoint status

- [ ]

---
