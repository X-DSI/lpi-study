## Command Reference Guide

| Item                                                                                     | Exact form               | Note                                                                               |
| ---------------------------------------------------------------------------------------- | ------------------------ | ---------------------------------------------------------------------------------- |
| List all the files in the currect directory                                              | 'ls'                     | This is stored as a binary code or part of a Syntax                                |
| List all the connected through PCI                                                       | 'lspci'                  | This listed all the things that are connected through the PCI interface            |
| Parameter to lspci to show more details about a specific device with it's address        | 'lspci -s "Address" -v'  | This parameter should be run with the address of the specific pci device           |
| To Verify which kernel module is in use for the specific device use option -k            | 'lspci -s "Address" -k   | Kernel driver in use and Kernel modules will be listed for the specific pci device |
| List all USB devices                                                                     | 'lsusb'                  | This lists all the things that is connected to through the USB port                |
| Parameter to show more details of the USB device                                         | 'lsusb -v'               | This give more information of all the listed USBs                                  |
| Parameter to show more details of a specific USB device                                  | 'lsusb -v -d "ID"'       | gives more information of the specific USB device                                  |
| Option -t is used with lsusb to show as a hierarchical tree                              | 'lsusb -t'               |                                                                                    |
| To verify which device is using a specific module use option -s with Bus and Dev numbers | 'lsusb -s BUS:DEV'       | Example: lsusb -s 001:040                                                          |
| List all the Modules                                                                     | 'lsmod'                  | This list all the Modules that are currently being used                            |
| lsmod outputs 3 columns, which are module, Size and used by                              | -                        |                                                                                    |
| to load and unload a module                                                              | modprobe -r "Modulename" | Example: modprobe -r snd-hda-intel                                                 |
| To get all the info about a module                                                       | modinfo "Modulename"     | Example: modinfo nouveau                                                           |
| Option -p for modprobe will list all the parameters and ignore the other information     | 'modinfo -p "Modulename" | Example: modinfo -p nouveau                                                        |
