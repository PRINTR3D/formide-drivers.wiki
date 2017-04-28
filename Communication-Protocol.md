The way Formide-drivers (from now on: "host") communicate with a 3D printer firmware (Marlin/Repetier) (from now on: "firmware") is by opening a serial connection with the correct printer port.

- Each command sent should end with the character `\n`. 
- These lines are acknowledged by the firmware, which sends `ok` messages back to the host.
- After a `ok` message is received, a new GCode line can be sent.


### Host messages

An example of Gcode command is: `N1 G28 *45` (sequence number, gcode, checksum).

- Each Gcode line must have the character `N`, followed by a number which orders a message. This number increases after each message.
- The middle string is the actual GCode command that needs to be sent to the firmware.
- Also, each Gcode line must have the character `*` followed by the checksum calculation of the previous string. The checksum calculation can be done this way, as this is the formula Marlin / Repetier firmwares use:

```
int cs = 0;
for(i = 0; cmd[i] != '*' && cmd[i] != NULL; i++){
   cs = cs ^ cmd[i];
}
cs &= 0xff; 
```

### Firmware messages

The firmware can send multiple messages back to the host, and they are always followed by another message `ok`. The most common ones are:

- `Resend: x`: Being `x` a number of a message previously sent. Meaning that a message needs to be resent, either because it was never sent (a higher sequence number was received), or because it was wrongly sent (for example, checksum didn't match).
- `skip`: Skip is sent back to the host when a command has been received out of order by the firmware, so that message will not be processed.
- `Unknown command`: When a command was unknown.

When the firmware sends those messages (and many others) back to the host, it also sends a `ok` message right after. The host should never send a message back to the firmware until the `ok` is received.

**Exception:** In the case of a `ok` message has been received after a `skip` message, the host should not send the next message to the firmware. A new message can be sent after the next `ok` is received. Example:
1. Firmware sends `skip`. 
(Host does nothing)
2. Firmware sends `ok`.
(Host does nothing, skipping message)
3. Firmware sends `ok`
(Host sends next message ✓)

# Buffering

Formide-drivers implements two buffers to store commands. One of them is the class `GCodeBuffer` and the other one is `rawLineBuffer` which is a `std::vector`.

### GCodeBuffer
This class is used to store GCode files and extract lines to be sent to the printer. 

When a file needs to be printed, it is read in parts and appended in GCodeBuffer. The host reads parts of the file as previous ones are being acknowledged by the firmware (see `Formithread.cpp` implementation).

### Raw line buffer
This buffer (`std::vector` type) is used to store single GCode commands that need to be sent to the printer. These commands can come from different ways, for example:

- Temperature/firmware commands (`M105`/`M114`).
- Send Command endpoint.
- Send Tune Command endpoint.
- Queued commands if printer is busy.

When a `ok` is received, the first command in `rawLineBuffer` is sent.
This buffer has priority and it needs to be emptied before sending any command from `GCodeBuffer`.

### Firmware buffering
Some firmwares store commands in a buffer internally for execution. This means that there is no (appreciable) delay while a command is acknowledged and the next transmitted.

This can be seen after stopping a print. The printer will perform all movements left in the buffer, meaning that stopping a print is not an immediate action.


## Communication example

The best way to understand how messages are exchanged between the host and the firmware is with an [example](https://github.com/PRINTR3D/formide-drivers/wiki/Example/).