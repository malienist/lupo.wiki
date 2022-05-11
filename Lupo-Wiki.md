Welcome to the lupo wiki!

<img width="534" alt="image" src="https://user-images.githubusercontent.com/23622082/167902958-c2b31080-872e-48d8-aec7-df96590e1620.png">


# Download
Download all the DLLs from this repo. You also need all the VC++ dependencies, the easiest way to do that is to install Visual Studio (Community version works) and select all the C++ components.

# Installation
Once you have downloaded the DLLs, copy them over to the 'winext' folder of the debugger you are using (x86 or x64). 

`Note: Make sure you download the correct DLL version, x86 is the one for 32-bit WinDbg and x64 is the one for 64-bit WinDbg. `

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

3. Click on the extension name to see all the available **modules**:

<img width="725" alt="image" src="https://user-images.githubusercontent.com/23622082/167764123-deff994b-ed82-4aca-b863-ed103817142b.png">

<img width="350" alt="image" src="https://user-images.githubusercontent.com/23622082/167764169-38cc4ee3-e215-46b6-b411-95b550efcc46.png">

4. Run any of the modules as a commandline argument: 
`!lupo.gnet`

<img width="428" alt="image" src="https://user-images.githubusercontent.com/23622082/167764430-59ebd2eb-9e04-45c6-8917-24df33485bbe.png">

5. The tool should now run and extract IOC based on the module selected. 

# Results
Once the module is running, the results will be displayed on the screen and also written to a file. 

## On-Screen results:

<img width="448" alt="image" src="https://user-images.githubusercontent.com/23622082/167765090-cf8f2d54-d464-4280-a06b-d505995c2822.png">

## TXT File written to  disk:

<img width="278" alt="image" src="https://user-images.githubusercontent.com/23622082/167785520-008a027b-1370-4ebc-8159-f295bfbca574.png">

This txt file should have the same info as displayed on the screen. 

<img width="380" alt="image" src="https://user-images.githubusercontent.com/23622082/167785889-719bd9d8-f5a3-48eb-9394-8b637062f134.png">


