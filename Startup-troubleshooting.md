# Hardware verification
1. Is the microSD fully seated
1. Are the power supply and battery connected to the Charger board
1. Is the power supply connected to a live outlet
1. Is the HAT's VIN 15V Max terminal block connected to the Charger board's 12V OUT and GND terminals
1. Is the polarity correct on the Charger board and the HAT
1. Is the RQ Terminal USB-to-FTDI connected to the GND, Tx, and Rx on the HAT's UART0 pins
1. Is the USB-to-FTDI connected to the RQ Terminal
    1. GND - GND
    1. Tx - Rx
    1. Rx - Tx

# Apply power
1. Start the terminal program on the RQ Terminal
    1. **minicom**
1. Arrange the robot so you can see the HAT UI display and reach the buttons
1. Close the rocker switch
1. Confirm the Charger board's EXTERNAL POWER and CHARGER STATE lamps light and remain illuminated
1. Confirm at least 12V on the HAT's VIN 15V Max terminal
1. Click the HAT POWER button
1. Verify the HAT's 5V and 3.3V lamps light immediately and remain illuminated
1. As soon as the HAT UI display shows screen 1
    1. Verify the HAT's PI 5V lamp lights within 5 seconds and remains illuminated
    1. Switch the HAT UI display to screen 4
1. Watch what's written to the HAT UI display screen 4
1. Watch the serial console output in the terminal window
    1. the OS requires at least 46 seconds to complete the boot process
    1. when the OS is online, the console will display **Debian GNU/Linux 11 rq-XXXX ttyS0**