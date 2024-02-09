# Enumeration 
cursorily  
***
A simple http page, no entry forums, no obvious admin pages or information leaks
<img width="1282" alt="image" src="https://github.com/Netex135/netex_ctf_writeups/assets/39178516/5fc85128-8bb7-4711-8363-5ed2bc8a43e7">
***
NMAP 
a simple NMAP scan gave two open ports
port 80 => http page
port 22 => ssh port
GOBUSTER
nothing interesting pages found only static pages linked on the website
<img width="668" alt="image" src="https://github.com/Netex135/netex_ctf_writeups/assets/39178516/a6ea1c94-dd07-4bd6-ac19-3529cc901ec1">
but I checked out /pricing/ and found a note
*** 
<img width="561" alt="image" src="https://github.com/Netex135/netex_ctf_writeups/assets/39178516/205062c4-4735-4170-8add-f98b23ef2ae5">
***
which lead me to enumerate the other pages: /pricing and /static, within static I noticed that /static/00 looks out of place due to its size 
***
<img width="434" alt="image" src="https://github.com/Netex135/netex_ctf_writeups/assets/39178516/0a3d02ac-54fa-4a96-bb4b-3fcc337301c4">
***
by filtering for HTML post forms I had gotten another login form
<img width="190" alt="image" src="https://github.com/Netex135/netex_ctf_writeups/assets/39178516/580899fc-c5ec-4485-9de5-d7ab9ebf329f">
***