Once Formidriver is started, all the endpoints can be called from Node. This is how the API functions are exported:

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
	NODE_SET_METHOD(exports, "getCommunicationLogs", GetCommunicationLogs);
        
}
```

## Start

When running Formidriver, the first endpoint that should be called is `start()`. Since this initializes the driver, searches for new printers and will send events to your application when a printer is connected, becomes online, or when it is disconnected. If everything works, this should return immediately: 200. Server started. 

``` js
Formidriver.start(function(err,result,event)
{
	if(err)
	{
		//your error handler
	}
	if(result)
	{
		//your handler
	}
	if(event)
	{
		//Your event handler
	}
});
```
To check the flow of this function click [here](https://github.com/PRINTR3D/formide-drivers/wiki/Start).

## Send GCode (raw)
This function allows you to send a raw GCode command to a 3D printer, and it will return the (raw) response directly from the printer. Useful for setting temperatures and control a printer before starting printing, or for custom printer commands.

``` js
Formidriver.sendGcode(gcodeCommand, serialPortPath, function(err,result)
{
	if(err)
	{
		//your error handler
	}
	if(result)
	{
		// your handler
	}
});
```

To check the flow of this function click [here](https://github.com/PRINTR3D/formide-drivers/wiki/SendCommand).

## Send Tune GCode (raw)
This function allows you to send a raw GCode command to a 3D printer in the middle of the print. For example, you can change print speeds, activate/deactivate the fan. Or even move the printer. It will not return the direct raw response from the printer since each printer parses gcode lines in a different way with different buffer sizes, and it is currently not possible to detect which response belongs to which gcode sent.

``` js
Formidriver.sendTuneGcode(gcodeCommand, serialPortPath, function(err,result)
{
	if(err)
	{
		//your error handler
	}
	if(result)
	{
		// your handler
	}
});
```

To check the flow of this function click [here](https://github.com/PRINTR3D/formide-drivers/wiki/sendTuneCommand).

## Get Printer List
This function will return a list of printers that are connected.

``` js
Formidriver.getPrinterList(function(err,result)
{
	if(err)
	{
		//your error handler
	}
	if(result)
	{
		//your handler
	}
});
```

To check the flow of this function click [here](https://github.com/PRINTR3D/formide-drivers/wiki/GetPrinterList).

## Get Printer Info
This function will return useful information about the printer, like status, temperatures, target temperatures, printing progress, printjob, and more.

``` js
Formidriver.getPrinterInfo(serialPortPath, function(err,result)
{
	if(err)
	{
		//your error handler
	}
	if(result)
	{
		//your handler
	}
});
```

To check the flow of this function click [here](https://github.com/PRINTR3D/formide-drivers/wiki/GetPrinterInfo).

## Print File
This function allows you to send a GCode file to print and set the printjobId for the current printer status.

``` js
Formidriver.printFile(fileName, printJobID, serialPortPath, function(err,result)
{
	if(err)
	{
		//your error handler
	}
	if(result)
	{
		//your handler
	}
});
```

To check the flow of this function click [here](https://github.com/PRINTR3D/formide-drivers/wiki/PrintFile).

## Pause Print
This function allows you to pause your print.

``` js
Formidriver.pausePrint(serialPortPath, function(err,result)
{
	if(err)
	{
		//your error handler
	}
	if(result)
	{
		//your handler
	}
});
```

To check the flow of this function click [here](https://github.com/PRINTR3D/formide-drivers/wiki/PausePrint).

## Resume Print
This function allows you to resume your print, in case it's paused.

``` js
Formidriver.resumePrint(serialPortPath, function(err,result)
{
	if(err)
	{
		//your error handler
	}
	if(result)
	{
		//your handler
	}
});
```

To check the flow of this function click [here](https://github.com/PRINTR3D/formide-drivers/wiki/ResumePrint).

## Stop Print
This function allows you to stop your print. And send stop GCode (i.e. cool down GCode commands).

``` js
Formidriver.stopPrint(serialPortPath, stopGcode, function(err,result)
{
	if(err)
	{
		//your error handler
	}
	if(result)
	{
		//your handler
	}
});
```

To check the flow of this function click [here](https://github.com/PRINTR3D/formide-drivers/wiki/StopPrint).


## Get Communication Logs
Retrieves communication logs: sent and received messages between drivers and 3D printer firmware. 

Implementation of this function can be done like this:

``` js

// line count: number of latest communication lines to retrieve 
// skip count: number of lines to skip
getCommunicationLogs(serialPortPath, lineCount, skipCount, callback(err,result)
{
	if(err)
	{
		//your error handler
	}
	if(result)
	{
		//your handler
	}
});
```