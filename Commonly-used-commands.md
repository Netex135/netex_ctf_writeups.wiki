# Enumeration
***
website enumeration 
`gobuster dir -u http://10.10.222.49/static -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
`
# Hydra 
***
hydra -L users.txt -P /usr/share/wordlists/rockyou.txt 1010.137.76 ssh
l = single username 
L = username wordlist
same for p and P
***
# Helper Commands 
HTTP server 
`python -m http.server`
NC listener 
`nc -nvlp #port`