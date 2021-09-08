## How to use "minicom" to connect to a console to a switch - in particular:
### How to setup minicom defaults
### How to connect using the minicom command

    > Minicom can be installed sudo apt-get install minicom, then you run the command: 
        > "sudo minicom -s"

    > In this command, the -s brings up the default settings which we can adjust see how below:
        > Press "A" to setup which serial port to use.  For our CentOS systems, it should be /dev/ttyUSB0  
        > Press "E" to change baud rate to 9600
        > Escape back and press F to turn off hardware flow control
        > "Save Setup to dfl"
        > From here, you can exit make sure all your settings are saved.
