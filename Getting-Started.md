### Configuring a Tower Controller
Each tower requires a controller, this controller is responsible for communicating with and programming the attached ESP-01 modules. Our design is suited for and tested with a Raspberry Pi 3 Model B+.

Step 1: Install Raspbian to a micro SD card
Install Raspbian as per the Raspberry Pi documentation ([here](https://www.raspberrypi.org/documentation/installation/installing-images/))

When you start your Raspberry Pi for the first time, the Welcome to Raspberry Pi application will pop up and guide you through the initial setup.
* Click Next to start the setup.
* Set your Country, Language, and Timezone, then click Next again.
* Enter a new password for your Raspberry Pi and click Next.
* Skip the connect to WiFi network stage, we will be hard wiring the Towers to the network.
* Skip the Raspbian update stage
* Select Reboot

Step 2: Initialise Raspbian
It's vital to configure the correct System and Interface settings if this step isn't followed correctly the Pi script won't function correctly. Under Menu -> Preferences select the Raspberry Pi Configuration settings.

In System, change the following settings:
* Change the Hostname to something unique. In our prototype environment, we used the relevant tower number ie. "Tower1", "Tower2"
* Resolution: 1920 x 1080 (Helpful for VNC Debugging)

In Interfaces, change the following settings:
* SSH: Enable (For Debugging)
* VNC: Enable (For Debugging)
* Serial Port: Enable (IMPORTANT)
* Serial Console: Disable (IMPORTANT)

Reboot the Raspberry Pi

Step 3: Configure Network Settings
As the ESP-01 modules can be used for Wifi testing it is recommended that the Towers are hardwired to the Managment network. 
Step 4: Edit the Raspberry Pi Configurator

Step 5: Install Python dependencies

Step 6: Git Clone ESP-Testbed