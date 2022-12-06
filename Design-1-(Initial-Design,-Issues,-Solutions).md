**Original Project Requirements:**

![image](https://user-images.githubusercontent.com/89041447/206048685-9662d52f-e824-4154-b20d-d4c1e3c7041e.png)


![image](https://user-images.githubusercontent.com/89041447/206048928-a7866579-1000-40f3-b5b3-12c33bc8be6a.png)


![image](https://user-images.githubusercontent.com/89041447/206048996-1b9026be-c6d0-43cf-9900-18fef2eba152.png)
____________________________________________________________________________________________________________
**Issues with Design 1 and Solutions:**

Bluetooth module not fast enough to transmit sound
- MP3 module with sounds/music preloaded on SD card implemented

Arduino Nano Every not capable of processing analog waveforms 
- Cut audio visualization from scope, but is possibly achievable in the future

Battery was cut out of final design in order to simplify the scope
- Portability is still achievable if the user supplies a portable battery pack to the back of the device
____________________________________________________________________________________________________________

**Other Solutions considered that could be implemented by future users:**

Using a bigger Arduino (Uno)
- Not originally planned because the Arduino was meant to fit inside the hilt
- The Arduino Uno is capable of processing sound and could perform audio-visualization
- Would require PCB re-design and reprogramming of board layout/pins

Using a different Bluetooth module
- A higher-powered Bluetooth module might be able to transmit analog signals
- Would require a new library/reorganization of codebase
____________________________________________________________________________________________________________

**Updating our requirements for the final design:**
![image](https://user-images.githubusercontent.com/89041447/206050290-b011f777-b168-47a6-9c9b-241059586a9b.png)

