# GOAL
Control the [Hiwonder miniArm](https://www.hiwonder.com/products/miniarm) programmatically via bluetooth from a Raspberrry Pi.  No app, no extra wires.

## What worked
The following steps are the shortest possible path to success, without the hours of troubelshooting I spent.

### Install tools and scan for Hiwonder BLE
CRITICAL - after powering on the miniArm, hold the yellow and red buttons until the LED turns green.
```bash
#!/bin/bash
# 1. create and activate a python venv
python3 -m venv .venv
source .venv/bin/activate

# 2. install ble-serial
pip install ble-serial

# 3. search for Hiwonder bluetooth
ble-scan
# make note of the MAC address so we can use it later
# doing a 'export hiwonder="48:87:2D:7A:62:54"' may be a good idea here.
# use the MAC address of your Hiwonder BLE device above.
```

The output from ble-scan should look like this:
```sh
$ ble-scan
Started general BLE scan

48:87:2D:7A:62:54 (rssi=-61): Hiwonder
```
If you don't see the Hiwonder BLE device, press the red and yellow buttons on the miniArm at the same time and wait for the beeps and the LED to turn green.  From button-press to green LED should take about 2 seconds.  

### Patch the BLE code
```bash
# 4. Hiwonder uses two CHARACTERISTICS that both have write, which ble-serial does not like, so fix the code.
sed '87,88s/^/# /' -i .venv/lib/python3.13/site-packages/ble_serial/bluetooth/ble_client.py
```
The command above comments out the following two lines in `ble_client.py`.  If `ble_client.py` is updated in the future and line numbers change, the code above will not work and you will need to manually comment out the assert lines.
```python
        assert len(results) == 1, \
            f'Multiple matching {name} characteristics found, please specify one'
```
The Hiwonder BLE publishes multiple CHARACTERISTICs with the "write-without-response", we need to work around that by making ble-serial work around that.  Without the patch above, you will likely see the following error:
```
$ ble-serial -d 48:87:2D:7A:62:54
15:25:55.396 | INFO | linux_pty.py: Port endpoint created on /tmp/ttyBLE -> /dev/pts/3
15:25:55.397 | INFO | ble_client.py: Receiver set up
15:25:56.051 | INFO | ble_client.py: Trying to connect with 48:87:2D:7A:62:54: Hiwonder
15:25:58.203 | INFO | ble_client.py: Device 48:87:2D:7A:62:54 connected
15:25:58.204 | ERROR | main.py: Multiple matching write-without-response characteristics found, please specify one
Traceback (most recent call last):
  File "/home/aaron/Documents/robot_arm_bt_remote/.venv/lib/python3.13/site-packages/ble_serial/main.py", line 53, in _run
    await self.bt.setup_chars(args.write_uuid, args.read_uuid, args.mode, args.write_with_response)
  File "/home/aaron/Documents/robot_arm_bt_remote/.venv/lib/python3.13/site-packages/ble_serial/bluetooth/ble_client.py", line 44, in setup_chars
    self.write_char = self.find_char(write_uuid, write_cap)
                      ~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/aaron/Documents/robot_arm_bt_remote/.venv/lib/python3.13/site-packages/ble_serial/bluetooth/ble_client.py", line 87, in find_char
    assert len(results) == 1, \
           ^^^^^^^^^^^^^^^^^
AssertionError: Multiple matching write-without-response characteristics found, please specify one
15:25:58.210 | WARNING | main.py: Shutdown initiated
15:25:58.211 | INFO | linux_pty.py: Serial reader and symlink removed
15:26:00.020 | WARNING | ble_client.py: Device 48:87:2D:7A:62:54 disconnected
15:26:00.020 | INFO | ble_client.py: Stopping Bluetooth event loop
15:26:00.022 | INFO | ble_client.py: Bluetooth disconnected
15:26:00.022 | INFO | main.py: Shutdown complete.
```
### Connect to Hiwonder miniArm via bluetooth
```bash
# 5. connect to Hiwonder bluetooth
ble-serial -d 48:87:2D:7A:62:54
# If you don't see "14:00:35.016 | INFO | main.py: Running main loop!" here, the connection did not work.
```
### Test basic remote controls
Open a new terminal or use screen/tmux to keep the `ble-serial` connection running while you do the following.
```bash
#!/bin/bash
# reset all servo values so arm is straight up and claw closed.
echo -n 'A90$B90$C90$D90$E90$' > /tmp/ttyBLE
# The arm does need time to react, so if you run this as a script, you will need to use the sleep statements
sleep 1

# Set the claw to fully open
echo -n 'A0$' > /tmp/ttyBLE
sleep 1
# Set the claw to fully closed
echo -n 'A90$' > /tmp/ttyBLE
sleep 1

# Control the claw and wrist with one command
# claw fully open, wrist at right angle to arm
echo -n 'A0$B0$' > /tmp/ttyBLE
sleep 1
# claw fully closed, wrist straight
echo -n 'A90$B90$' > /tmp/ttyBLE
sleep 1

# Reset all positions
echo -n 'A90$B90$C90$D90$E90$' > /tmp/ttyBLE
```

### Servo identification and ranges


| Joint         | ID | Range | Commands & Positions |
| ---           | --- | --- | --- |
| **CLAW**      | A | 0-90  | **A0$**: fully open <BR>  **A90$**: fully closed |
| **WRIST**     | B | 0-180 | **B0$**: forward<br> **B90$**: straight up<br> **B180$**: back |
| **ELBOW**     | C | 0-180 | **C0$**: back<br> **C90$**: straight up<br> **C180**: forward |
| **SHOULDER**  | D | 0-180 | **D0$**: back<br> **D90$**: straight up<br> **D180**: forward |
| **BASE**      | E | 0-180 | **E0$**: rotate right (clockwise)<br> **E90$**: facing forward<br> **E180**: rotate left (counter-clockwise) |


## What did NOT work

### Control servos with Raspberry Pi 4
Lots of servo jitter because the Pi doesn't run a real-time operating system (RTOS), so the pulse width modulation (PWM) is noisy.  Use the microcontroller (no OS) for smooth servo operation.

### Direct serial interface
Not wireless, tethered the Pi to the arm.  I admit I didn't go too far down this route since BLE is preferred over a wired serial connection.

## How did I find the serial communication?
I lucked out in three ways:
1. The bluetooth to serial adapter on the miniArm is removeable
1. I had a FT232RL USB to serial adapter laying around
1. I also had the other random accessories (breadboard, jumper wires, USB cables) on hand

I removed the bluetooth to serial adapter from the miniArm and wired it up to a breadboard.  I verified with the app that everything still worked (it did).  I then connected the ground and RX pins from my FT232RL to the MCU_RX pins to see what the MCU received from the Android app.  
![breadboard](./breadboard.png)

For the serial client, I use PuTTY with 9600 8N1 and XON/XOFF flow control.  This is a screenshot of what the PuTTY terminal looks like when using the app to control the miniArm.  
![putty screenshot](./putty_screenshot.png) 
<BR> It's interesting that the reset button in the app doesn't just issue a target angle command; instead it goes through every angle (with a step of 2 for the claw and step 1 for other servos) on the way back to the starting position.

## What exactly does the Hiwonder BLE publish?
You can find this info by performing a deep scan of the device, see below.
```
$ ble-scan -d 48:87:2D:7A:62:54
Started general BLE scan

48:87:2D:7A:62:54 (rssi=-45): Hiwonder

Finished general BLE scan

Started deep scan of 48:87:2D:7A:62:54

Found device 48:87:2D:7A:62:54: Hiwonder (out of 1)
SERVICE 00001800-0000-1000-8000-00805f9b34fb (Handle: 1): Generic Access Profile
     CHARACTERISTIC 00002a00-0000-1000-8000-00805f9b34fb (Handle: 2): Device Name ['read']
     CHARACTERISTIC 00002a01-0000-1000-8000-00805f9b34fb (Handle: 4): Appearance ['read']
SERVICE 0000fff0-0000-1000-8000-00805f9b34fb (Handle: 23): Vendor specific
     CHARACTERISTIC 0000ffe2-0000-1000-8000-00805f9b34fb (Handle: 28): Vendor specific ['write-without-response', 'write']
         DESCRIPTOR 00002901-0000-1000-8000-00805f9b34fb (Handle: 30): Characteristic User Description
     CHARACTERISTIC 0000ffe1-0000-1000-8000-00805f9b34fb (Handle: 24): Vendor specific ['read', 'write-without-response', 'write', 'notify']
         DESCRIPTOR 00002902-0000-1000-8000-00805f9b34fb (Handle: 26): Client Characteristic Configuration
         DESCRIPTOR 00002901-0000-1000-8000-00805f9b34fb (Handle: 27): Characteristic User Description
SERVICE 0000180a-0000-1000-8000-00805f9b34fb (Handle: 10): Device Information
     CHARACTERISTIC 00002a24-0000-1000-8000-00805f9b34fb (Handle: 13): Model Number String ['read']
     CHARACTERISTIC 00002a23-0000-1000-8000-00805f9b34fb (Handle: 19): System ID ['read']
     CHARACTERISTIC 00002a28-0000-1000-8000-00805f9b34fb (Handle: 17): Software Revision String ['read']
     CHARACTERISTIC 00002a26-0000-1000-8000-00805f9b34fb (Handle: 15): Firmware Revision String ['read']
     CHARACTERISTIC 00002a29-0000-1000-8000-00805f9b34fb (Handle: 11): Manufacturer Name String ['read']
     CHARACTERISTIC 00002a50-0000-1000-8000-00805f9b34fb (Handle: 21): PnP ID ['read']
SERVICE 0000ffe0-0000-1000-8000-00805f9b34fb (Handle: 31): Vendor specific
     CHARACTERISTIC 0000ffe1-0000-1000-8000-00805f9b34fb (Handle: 32): Vendor specific ['read', 'write-without-response', 'write', 'notify']
         DESCRIPTOR 00002901-0000-1000-8000-00805f9b34fb (Handle: 35): Characteristic User Description
         DESCRIPTOR 00002902-0000-1000-8000-00805f9b34fb (Handle: 34): Client Characteristic Configuration
SERVICE 00001801-0000-1000-8000-00805f9b34fb (Handle: 6): Generic Attribute Profile
     CHARACTERISTIC 00002a05-0000-1000-8000-00805f9b34fb (Handle: 7): Service Changed ['read', 'indicate']
         DESCRIPTOR 00002902-0000-1000-8000-00805f9b34fb (Handle: 9): Client Characteristic Configuration

Completed deep scan of 48:87:2D:7A:62:54
```


## Reference URLs
* Hiwonder miniArm on Amazon: https://www.amazon.com/dp/B0D478M8G8
* FT232RL Mini USB to TTL Serial Converter FTDI Adapter https://www.amazon.com/dp/B0CS3K6ZLS
* Hiwonder miniArm serial communication docs: https://docs.hiwonder.com/projects/miniArm/en/latest/docs/9.serial_communication_instruction.html#
* Jake's ble-serial repo: https://github.com/Jakeler/ble-serial

