List of succesful codes and responses used by formide-drivers:

| Succesful code | Description | Function |
| :-------------: | :-------------: | :-----:|
| 200 | Server started | Start() |
| 200 | Raw response | SendCommand() |
| 200 | Raw response | SendTuneCommand() |
| 200 | Printer List | GetPrinterList() |
| 200 | Printer Status | GetPrinterInfo() |
| 200 | File sent and printing | PrintFile() | 
| 200 | Print Paused | PausePrint() |
| 200 | Print Resumed | ResumePrint() |
| 200 | Print Stopped | StopPrint() | 

Here are several succesful response from formide-drivers: 

- Start():
```
{ code: 200, msg: 'Driver started' }
```

- SendCommand():
```
{ code: 200, rawResponse: '', port: '/dev/ttyACM0' }
```

- SendTuneCommand(): 
```
{ code: 200, port: '/dev/ttyUSB0' }
```

- GetPrinterList():
```
[ '/dev/ttyUSB0' ]
```

- GetPrinterInfo():
```
{ 
  extruders: [],
  bed: { temp: 0, targetTemp: 0 },
  port: '/dev/ttyUSB0',
  status: 'online',
  timeStarted: '',
  timeNow: '2017-03-24.16:32:25',
  baudrate: 250000,
  queueItemId: 0,
  progress: 0,
  currentLine: 0,
  totalLines: 0,
  printingTime: 0,
  remainingPrintingTime: 0,
  ratio: 0,
  coordinates: { x: 0, y: 0, z: 0 },
  firmware: { name: '', filament: '', printingTime: '' },
  fanSpeed: 100,
  flowRate: 100,
  speedMultiplier: 100 
}
```
```
{ 
  extruders:
  [{ id: 0, temp: 82, targetTemp: 185 },
  { id: 1, temp: 80, targetTemp: 185 }],
  bed: { temp: 20, targetTemp: 0 },
  port: '/dev/ttyUSB0',
  status: 'printing',
  timeStarted: '2017-03-24.17:23:12',
  timeNow: '2017-03-24.17:23:15',
  baudrate: 250000,
  queueItemId: 6,
  progress: 0,
  currentLine: 4,
  totalLines: 2029,
  printingTime: 1052,
  remainingPrintingTime: 1052,
  ratio: 0,
  coordinates: { x: 0, y: 0, z: 5 },
  firmware:
   { name: 'Repetier_0.92.8',
     filament: '1408.17m',
     printingTime: '34 days 22 hours 7 min' },
  currentlyPrinting: '',
  printSpeed: 33,
  materialAmount: 0,
  fanSpeed: 100,
  flowRate: 100,
  speedMultiplier: 100 
}
```
```
{ 
  extruders:
  [{ id: 0, temp: 184, targetTemp: 200 },
   { id: 1, temp: 184, targetTemp: 0 } ],
  bed: { temp: 20, targetTemp: 0 },
  port: '/dev/ttyUSB0',
  status: 'heating',
  timeStarted: '2017-03-24.17:23:12',
  timeNow: '2017-03-24.17:24:42',
  baudrate: 250000,
  queueItemId: 6,
  progress: 0,
  currentLine: 8,
  totalLines: 2029,
  printingTime: 1052,
  remainingPrintingTime: 1052,
  ratio: 0,
  coordinates: { x: 0, y: 244, z: 10 },
  firmware:
   { name: 'Repetier_0.92.8',
     filament: '1408.17m',
     printingTime: '34 days 22 hours 7 min' },
  fanSpeed: 100,
  flowRate: 100,
  speedMultiplier: 100 
}
```

- PausePrint():
```
{ code: 200, msg: 'Print paused', port: '/dev/ttyUSB0' }
```

- StopPrint():
```
{ code: 200, msg: 'Print stopped', port: '/dev/ttyUSB0' }
```

- Events:

```
{ type: 'printerOnline', port: '/dev/ttyUSB0' }
```

```
{ type: 'printerDisconnected', port: '/dev/ttyUSB0' }
```