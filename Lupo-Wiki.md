Welcome to the lupo wiki!

# Download
Download all the DLLs from this repo. You also need all the VC++ dependencies, the easiest way to do that is to install Visual Studio (Community version works) and select all the C++ components.

# Installation
Once you have downloaded the DLLs, copy them over to the 'winext' folder of the debugger you are using (x86 or x64). 
### Note:
Make sure you download the correct DLL version, x86 is the one for 32-bit WinDbg and x64 is the one for 64-bit WinDbg. 

### x86
Path: C:\Program Files (x86)\Windows Kits\10\Debuggers\x86\winext\

### x64
Path: C:\Program Files (x86)\Windows Kits\10\Debuggers\x64\winext\

That's it! You are ready to use the tool. 

# Usage
In order to use the tool, you need to start the WinDbg session and then attach the process you are planning to debug. Once that has been done, you can start using the tool by following these steps:

1. Load the main extension into the debugger by using this command in WinDbg:
`.load lupo`

<img width="435" alt="image" src="https://user-images.githubusercontent.com/23622082/167758556-6294bd4d-560c-4d2b-b8b7-e350c7514b9b.png">

2. Check if the extension has loaded as intended by using this command: 
`.chain`

<img width="613" alt="image" src="https://user-images.githubusercontent.com/23622082/167758966-295e38d4-790f-46a2-82d9-7cfb808febfb.png">

