It is very important to differentiate the several components of this project. These are the main components explained:

# Formidriver.cpp

Is the Main function of Formide Drivers and is a C++ Node add-on. The application is developed to be compiled with `node-gyp`. It exposes an API with the following functions:

```c++
void init(Handle<Object> exports)
{
	NODE_SET_METHOD(exports, "start", Start);
	NODE_SET_METHOD(exports, "sendGcode", SendCommand);
	NODE_SET_METHOD(exports, "sendTuneGcode", SendTuneCommand);
	NODE_SET_METHOD(exports, "getPrinterList", GetPrinterList);
	NODE_SET_METHOD(exports, "getPrinterInfo", GetPrinterInfo);
	NODE_SET_METHOD(exports, "printFile", PrintFile);
	NODE_SET_METHOD(exports, "pausePrint", PausePrint);
	NODE_SET_METHOD(exports, "resumePrint", ResumePrint);
	NODE_SET_METHOD(exports, "stopPrint", StopPrint);
}

NODE_MODULE(Formidriver, init)
```
`Formidriver` (module_name) must match the filename of the final binary.

# FormiThread.h/cpp
Implements all the functions that are run in new threads, to not interfere with the main thread (Formidriver).


# DeviceCenter.h/cpp
There is only one instance of this class running in Formide-drivers.

This class manages all different printer drivers (MarlinDriver), and Printer Status classes (PrinterData).

Features:

- Creates a driver for each printer. So multiple printers means multiple driver instances (MarlinDriver), but just one instance of DeviceCenter.
- Removes a driver when a printer is disconnected.
- Updates printer status when this is reported by the driver.
- Stores printer status information so it can be retrieved by the API endpoints.
- Stores callback function when drivers are started, so it can be called when events happen. Those events are called when printers are connected/disconnected/online/finished/etc.
- Write/read baud rate for specific printer in file system.
- Can retrieve communication logs for specific printer from file system.


# MarlinDriver.h/cpp
This class implements the logic to control Marlin and Repetier Firmwares.

Features:
- Full support RepRap printers (Marlin/Repetier).
- Sends events when Repetier reports errors.
- Resend protocol.
- Unknown command / Format error logic.
- Connection/Reconnect/Switch baud rate logics.
- GCodeBuffer for GCode files and RawLineBuffer for raw commands + tune commands.


# ChecksumControl.h/cpp
Dependency of MarlinDriver. This class that implements sequence line number and checksum logic. It saves the position of commands that are sent to RepRap 3D printers (Marlin/Repetier).

- It keeps track of Line number / Sequence number used.
- Adds checksum to commands.
- Stores previously sent commands to be retrieved if necessary.

Also, it allows the drivers to modify some of those commands (e.g. Format error).


# Structure Map


[[https://github.com/PRINTR3D/formide-drivers/blob/feature-rewrite/img/GlobalOverview.png|GlobalOverview]]