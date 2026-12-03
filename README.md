# EXPERIMENT--01-ALP-FOR-8086
Name : Megha S
Roll no :2122242230157
Date of experiment : 20/11/26





## Aim: To Write and execute ALP on fundamental arithmetic and logical operations
## Components required: 8086  emulator 
## Theory 
Running The Emulator (emu8086) Intro 8086 Microprocessor Emulator, also known as EMU8086, is an emulator of the program 8086 microprocessor. It is developed with a built-in 8086 assembler. This application is able to run programs on both PC desktops and laptops. This tool is primarily designed to copy or emulate hardware. These include the memory of a program, CPU, RAM, input and output devices, and even the display screen. There are instructions to follow when using this emulator. It can be executed into one of the two ways: backward or forward. There are also examples of assembly source code included. With this, it allows the programming of assembly language, reverse engineering, hardware architecture, and creating miniature operating system (OS). The user interface of 8086 Microprocessor Emulator is simple and easy to manage. There are five major buttons with icons and titles included. These are “Load”, “Reload”, “Step Back”, “Single Step”, and “Run”. Above those buttons is the menu that includes “File”, “View”, “Virtual Devices”, “Virtual Drive”, and “Help”. Below the buttons is a series of choices that are usually in numbers and codes. At the leftmost part is an area called “Registers” with an indication of either “H” or “L”. The other side is divided into two, which enables users to manually reset, debug, flag, etc. What is 8086 emulator emu8086 is an emulator of Intel 8086 (AMD compatible) microprocessor with integrated 8086 assembler and tutorials for beginners. Emulator runs programs like the real microprocessor in step-by-step mode. it shows registers, memory, stack, variables and flags.


 ## Running the Emulator :
1.	Download and install emu8086 (www.emu8086.com) It is usually installed in C:\EMU8086 subfolder in the “Windows” directory
2.	  Run  emu8086 icon (on the desktop or in the c:\EMU8086 folder of window) It has green color 
 
 
3.		write the code for the appropriate program for ADDITION,SUBTRACTION, MULTIPLICATION,  DIVISION operations 

4.	 Compile the program and check for the errors 
5.	Run (once there is no syntax error) 

6.	Click OK to see/view the output of your program on the Emulator screen. 


7.	After running the program, another menu screen will be displayed, where you have the option to “View” symbol table,
8.	 


![image](https://user-images.githubusercontent.com/36288975/189273263-d65baae9-4b8f-4723-afb3-c0ffa4052b04.png)











9.	Click on emulate to start emulation 








![image](https://user-images.githubusercontent.com/36288975/189273273-9bb36ec1-e2e8-4892-8d35-37707332bfdc.png)








10.	If no errors are found click on run the program and check the status of various flags in the flags tab as shown below 






![image](https://user-images.githubusercontent.com/36288975/189273277-113a2a33-4a40-4ff8-95a5-ecd3a1f504fe.png)







## Programs for arithmetic  operations

## Addition  of 8 bit ALP 
```
MOV AX,1234H
MOV BX,2345H
ADD AX,BX
HLT
```



## Output  
<img width="1919" height="1009" alt="image" src="https://github.com/user-attachments/assets/35f8d31d-62e3-47ab-afb7-b543e5afc638" />


 
## Subtraction   of 8 bit numbers  ALP 
```
MOV AX,5436H
MOV BX,8764H
SUB AX,BX
HLT
```
 
## Output  
<img width="1717" height="947" alt="image" src="https://github.com/user-attachments/assets/ad44a343-fb2f-495f-9b10-a59ce0bf7bcb" />

## Multiplication alp 
```
MOV AX,356CH
MOV BX,467DH
MUL BX
HLT
```
 ## Output  
<img width="1786" height="977" alt="image" src="https://github.com/user-attachments/assets/b2d33f3f-6fce-4ebe-87ee-5777241d2407" />


## Division alp 
```
MOV AX,5467H
MOV BX,2345H
DIV BX
HLT
```

## Output  
<img width="1810" height="992" alt="image" src="https://github.com/user-attachments/assets/29383b8e-5a06-4ad2-a0be-bd8a392161bb" />

## AND of 16 bit numbers ALP
```
MOV BX,3527H
MOV CX,2968H
AND BX,CX
RET
```
## OUTPUT
<img width="978" height="536" alt="image" src="https://github.com/user-attachments/assets/d3f20b78-8ff4-4e16-b4f5-e03ec72a0eb1" />

## NAND of 16 bit numbers ALP
```
MOV BX,3527H
MOV CX,2968H
AND BX,CX
NOT BX
RET
```
## OUTPUT
<img width="971" height="537" alt="image" src="https://github.com/user-attachments/assets/40d2cff9-a35c-4eae-baf4-713b1216bd29" />

## OR of 16 bit numbers ALP
```
MOV BX,3527H
MOV CX,2968H
OR BX,CX 
RET
```
## OUTPUT
<img width="962" height="536" alt="image" src="https://github.com/user-attachments/assets/6b703268-b213-4002-a933-9f89cb956add" />

## NOR of 16 bit numbers ALP
```
MOV BX,3527H
MOV CX,2968H
OR BX,CX
NOT BX
RET
```
## OUTPUT
<img width="965" height="537" alt="image" src="https://github.com/user-attachments/assets/d63198e6-848d-4c1f-97f2-9cadb6857f79" />

## XOR of 16 bit numbers ALP
```
MOV BX,3527H
MOV CX,2968H
XOR BX,CX
RET
```
## OUTPUT
<img width="977" height="540" alt="image" src="https://github.com/user-attachments/assets/328684c1-1336-42fc-ab77-351c18c780c4" />

## XNOR of 16 bit numbers ALP
```
MOV BX,3527H
MOV CX,2968H
XOR BX,CX
NOT BX
RET
```
## OUTPUT
<img width="952" height="523" alt="image" src="https://github.com/user-attachments/assets/d848ff3b-a81f-4d1c-a8cc-775cdadc0a16" />

## NOT of 16 bit numbers ALP
```
MOV AX,276DH
NOT AX
RET
```
## OUTPUT
<img width="950" height="521" alt="image" src="https://github.com/user-attachments/assets/d5f8d329-0e0c-4bb2-910b-1938727a11f2" />



## Result :
 
The execution of ALP on fundamental arithmetic and logical operations is successfully completed.







