Hi there,
In this tutorial, I am going to tell very simple steps to work with SoftDevice.

What is SoftDevice
According to [NordicSemi](https://www.nordicsemi.com/), A SoftDevice is a precompiled and linked binary software implementing a wireless protocol developed by Nordic Semiconductor.

Most of the time SoftDevice needed for BLE related application. As it is precompiled source, so you have to only include this `.hex` file before running main application code.

For including SoftDevice into Microcontroller NordicSemi provide *nRFgo Studio* software. You can download this software from [here](https://www.nordicsemi.com/chi/node_176/2.4GHz-RF/nRFgo-Studio).

## Steps for flashing SoftDevice Code
 *nRFgo Studio* 
Step 1. Connect nRF52832 DK to your computer  
Step 2. Open *nRFgo Studio* software  
Step 3. In **Device Manager** select you DK. The name will be like **Segger [your DK serial number]**   
Step 4. Click on **Segger [your DK serial number]**, the details will open  
Step 5. Click on **Program SoftDevice** tab.  
Step 6. Browse you SoftDevice `.hex` file form your SDK. SoftDevice will be in `<SDK root directory>\components\softdevice`
Here you will see list of the directory. For details information (visit)[http://infocenter.nordicsemi.com/index.jsp?topic=%2Fcom.nordic.infocenter.softdevices51%2Fdita%2Fnrf51%2Fsoftdevices.html]  
For example, select `.hex` file from `<SDK root directory>\components\softdevice\s132\hex\s132_nrf52_6.1.0_softdevice.hex`   
Step 7. Now it's time to program SoftDevice. Click on the `Program` button and wait for complete.  