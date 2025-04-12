# Lab - Networking #2
Screenshot of vlc.exe streaming in TCPView:     


<img width="502" alt="Screenshot 2025-04-12 at 4 46 41 PM" src="https://github.com/user-attachments/assets/ef7a558d-9bf0-4c7a-a098-f20ba0f60532" />


What protocols does it look like VLC is using to stream?
	TCP.    


Which ports is VLC using?    

	Local ports: 49966-49968
	Remote Ports: 49967, 49966, 443

Investigating traffic
Youtube
 
<img width="437" alt="Screenshot 2025-04-12 at 4 47 13 PM" src="https://github.com/user-attachments/assets/086f5c88-fc62-4d8d-ba28-d0e702ccdbc1" />


Google.com search bar
 
<img width="456" alt="Screenshot 2025-04-12 at 4 47 23 PM" src="https://github.com/user-attachments/assets/d2e1cab1-c43f-4247-a30b-9c829bcb87d0" />


Compare the use of protocols. Does one site rely more on TCP or UDP? 
	Youtube seems to rely more on UDP. The green and red bars seemed to only happen down in the UDP section while the video was playing. Google.com seemed to rely more on TCP. When I was hanging out in the search bar, and when I typed in the search bar. The red and green bars were up in the TCP section.

Snip Adobe connections that opened:
 
<img width="473" alt="Screenshot 2025-04-12 at 4 47 35 PM" src="https://github.com/user-attachments/assets/9b038820-b6c6-4648-8d8f-3b48d5819b8b" />
