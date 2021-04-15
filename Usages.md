Below is a list of usage pages and their usage ids.
This list in currently incomplete and may also be incorrect in places.
Usages marked with a '?' are either completely unknown or a best effort guess.

### Usage Page 0x000c (Consumer)

Usage ID | Setting                  
---------|--------------
0x00e0   | Volume                  

### Usage Page 0x0082 (VESA Virtual Control)

Usage ID | Setting
---------|-----------------
0x0010   | Brightness  
0x0012   | Contrast      
0x0016   | Gain Red      
0x0018   | Gain Green     
0x001A   | Gain Blue     
0x00B0   | Settings      

### Usage Page 0xFF00

Usage ID | Setting                  | Description
---------|--------------------------|------------------                                  
0x0007   | Temperature              | Get or set the temperature (4000K..10000k)
0x000F   | Identify                 | Show or hide a OSD popup with information.
0x0015   | Profile                  | Switch profiles User1/2 Movie etc...
0x0030   | ?                        | 0..0x3fff with report 7 value 0.<br>0x4000..0xffff with report 7 value 1.
0x0031   | EEP Data                 | EEP (Eizo Eco Products) data value (Not sure what it does)
0x0032   | ?                        | 0..0xffffffff
0x0033   | ?                        | 
0x0034   | ?                        | Causes the monitor to switch off with flashing power LED<br>Might have unknown side effects so probably ignore.
0x0037   | Usage Time               | Get or set the user usage time in hours and minutes.<br>This does not actually change total usage time.
0x0066   | Gamma                    | Get or set the gamma value 1.8 - 2.4
0x007C   | ?                        | 
0x0089   | ?                        |
0x008A   | ?                        |
0x008B   | ?                        |
0x008C   | ?                        |
0x00A5   | Picture Expansion        | Get or set the picture expansion mode.<br>Auto, Fullscreen, or Dot by dot
0x00B3   | Saturation               | Get or set the saturation<br>0..100 (-50..+50)
0x00B4   | Hue                      | Get or set the hue<br>0..100 (-50..+50)
0x00B8   | Power                    | Put the monitor into power saving mode or wake it up. Cannot wake up if usb standby is off.
0x00B9   | Auto EcoView             | Enable or disable automatic monitor adjustment using the ecoview sensor
0x00C3   | Model String             | Fetch a space padded model string
0x00C5   | ?                        |
0x00C9   | ?                        | Get some state about the monitor, is 1 when on and 2 when in low power mode.
0x00CA   | Horizontal Resolution    | Get the horizontal resolution of the input video signal
0x00CB   | Vertical Resolution      | Get the vertical resolution of the input signal
0x00D8   | ?                        |
0x00E1   | ?                        |

### Usage Page 0xFF01

Usage ID | Setting                  | Description
---------|--------------------------|------------------                                  
0x0007   | ?                        | 0/1
0x000C   | EcoView Sensor           | Read the value from the light sensor. 0..0xffff
0x003D   | Button                   | Simulate pressing buttons on the monitor.<br>Also sent as input interrupt reports when monitor buttons are pressed.<br>Value is a bit field where each bit represents a button.
0x0040   | Picture by Picture       | Enable picture by picture mode. 0/1.<br>May have more values for monitors with 3 modes.
0x0044   | Lock OSD                 | Lock different parts of the OSD menu. 0/1/2 
0x0045   | Disable OSD              | Fully disable the OSD menu. 0/1
0x0048   | Input Signal             | Select the input video signal (use 'screen' as well if using picpypic)
0x004A   | Overdrive                | Pixel overdrive 0/1/2 (off/standard/enhanced)
0x0053   | ?                        | 0 or 1
0x0054   | Power Save               | Enable or disable power saving mode. 0/1<br>This puts the display to sleep when it detects no active signal.
0x0058   | ?                        | Fetch 4 bytes of data
0x0059   | ?                        | Fetch unknown and different data each time 
0x005A   | ?                        | 
0x005B   | Super Resolution         | Change super resolution value. 0/1/2
0x0078   | ?                        | Fetch 8 bytes of data
0x00A0   | ?                        |
0x00A1   | Factory Reset            | Reset back to factory settings. 0/1 (non persistent value)
0x00EB   | EcoView Optimizer 2      | Change EcoView Optimizer value. 0/1
0x00F1   | ?                        |
0x00F2   | ?                        | 0..0xffff
0x00F9   | Select Screen            | Select which screen is controlled by input selection.<br>Has no effect when not in picture by picture mode.
0x00FA   | ?                        | 
0x00FC   | ?                        |
0x00FE   | USB Standb               | Enable or disable USB active standby when in low power mode. When 1 the usb device will remain active when in low power mode and receive reports, and when 0 the usb device and hub and all attached devices will disconnect, and not accept reports
0x00FF   | OSD Rotation             | Change the rotation of the OSD menu.<br> 0,1,2 (0,90,270)
0x010D   | ?                        | 0..0x1fffff
0x010E   | ?                        | Fetch 32 bytes of unknown data 
0x0111   | Diagonal Frequency       | Get the diagonal frequency of the input video signal

### Usage Page 0xFF02

Usage ID | Setting                  | Description
---------|--------------------------|------------------
0x0006   | Debug Mode               | Switch into an alternate mode with debugging and calibration options.<br>Changing settings in the mode may be potentially dangerous
0x000D   | ?                        |
0x001A   | ?                        |
0x0029   | ?                        |
0x0033   | ?                        |
0x0034   | ?                        |
0x0035   | ?                        |
0x0036   | Serial Number            | Fetch a null padded serial number string
0x0037   | ?                        |
0x0039   | ?                        |
0x0044   | ?                        |
0x0050   | ?                        |
0x0055   | ?                        |
0x0058   | ?                        |
0x0059   | ?                        |
0x0060   | ?                        |
0x00DC   | ?                        |
0x00DD   | ?                        |
0x0100   | Model String             | Fetch a null padded model string
0x0101   | ?                        |
0x0102   | ?                        |
0x0105   | ?                        |