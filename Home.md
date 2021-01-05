# Autonomous driving framework

![](https://user-images.githubusercontent.com/25290947/99592546-59ad8080-29be-11eb-9808-5178145785a4.png)

### States
The state of the Greenbot is indicated by a byte, which will be modified based on the QR code that was read by the side camera. The following outlines the possible states for the Greenbot:

-2: Halt
-1: Stand by  
1: Found white QR code; state: beginning of row; command: drive forward  
2: Found green QR code; state: in row; command: take image then drive forward  
3: Found black QR code; state: at the end of row; command: turn corner and find the next row  
4: Found red QR code; state: found the next  row; command: turn into row  
5: Found pink QR code; state: at the end of row; command: turn around to take images of other side of the row  
6: Found blue QR code; state: end of operations; command: stand by  

# IP addresses
This is simply for note taking purposes. These would change when connected to a different network, and when the DHCP lease expires.

Udoo: 172.30.145.226  
Control Station: 129.100.228.211