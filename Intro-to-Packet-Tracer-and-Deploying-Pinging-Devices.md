Practice using the Device-Type Selection Box: 
-Point at the top row of icons to view category names. 
-Point at the bottom row icons to view subcategory names. 
-Click on the "Switches" icon in the lower row to display switch options. 

Deploy PCs: 
-Click on the "End Device" category in the Device-Type Selection Box. 
-Select PC

Connect PCs to switches: 
-Click on the "Connections" category. (looks like a lightening bolt)
-Select the Copper Straight-Through cable type. 
-Connect PC0 to Switch0's FastEthernet0/1. 
-Connect other PCs to switches based on the provided connections. 

Connect switches together: 
-Select a Copper Cross-Over cable. 
-Connect Switch0's Gigabit0/1 to Switch1's Gigabit0/1. 

Pinging in Packet Tracer

1) Select PC0 in the Packet Tracer workspace. 
2) Choose the Config tab in the window that appears after clicking on PC0. 
3) In the left table, select 'FastEthernet0'. Enter the IP Address and Subnet Mask
4) Repeat the process for PC1
5) Go back to the PC0 window. Click on the Desktop tab. 
6) Click the 'Command Prompt' button on the PC0 Desktop tab. 
7) In the command-line terminal window that appears, type the following command: ping 192.168.3.200 (Hit Enter to send 4 packets from PC0 to attempt a connection with PC1.)
8) Check the terminal for replies from PC1, indicating a successful connection.