List of error codes and responses used by formide-drivers:

| Error code | Description | Function |
| :-------------: | :-------------: | :-----:|
| 400 | Could not activate Driver Emitter | Start() |
| 400 | Could not resume print | ResumePrint() |
| 401 | Printer is not online | SendCommand() |
| 402 | Printer is not ready yet | SendCommand() | 
| 403 | Could not send gcode | SendCommand() |
| 404 | Printer is busy | SendCommand() |
| 405 | Serial port is not open | SendCommand() |
| 406 | Printer is not online | SendCommand() |
| 701 | Could not get printer list | GetPrinterList() |
| 601 | Printer not found | GetPrinterInfo() |
| 602 | Printer not connected | GetPrinterInfo() |
| 501 | Printer is not online | PrintFile() |
| 502 | Printer is not ready yet | PrintFile() |
| 503 | Could not send gcode | PrintFile() |
| 504 | Printer is busy | PrintFile() |
| 505 | Serial port is not open |PrintFile()|
| 506 | Printer is not online | PrintFile()` |
| 507 | File not found | PrintFile() |

Here are several error response from formide-drivers: 

- Start():
```
{ code: 400, msg: 'Could not activate Driver Emitter' }
```

- ResumePrint():
```
{ code: 400,
  msg: 'Could not resume print',
  port: '/dev/ttyACM0' }
```

- SendCommand(): 
```
{ code: 406, msg: 'Printer is not online', port: 'undefined' }
```

- PrintFile(): 
```
{ code: 504, msg: 'Printer is busy', port: '/dev/ttyUSB0' }
```
```
{ code: 507, msg: 'File not found', port: '/dev/ttyUSB0' }
```

- GetPrinterInfo(): 
```
{ code: 602,
  msg: 'printer not connected or not found',
  port: 'undefined' }
```