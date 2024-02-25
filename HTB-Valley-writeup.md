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
`
valley@valley:~$ find / -group valleyAdmin -type f 2>/dev/null
/usr/lib/python3.8/base64.py
valley@valley:~$ cat /etc/crontab 
# /etc/crontab: system-wide crontab
# Unlike any other crontab you don't have to run the `crontab'
# command to install the new version when you edit this file
# and files in /etc/cron.d. These files also have username fields,
# that none of the other crontabs do.

SHELL=/bin/sh
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin

# Example of job definition:
# .---------------- minute (0 - 59)
# |  .------------- hour (0 - 23)
# |  |  .---------- day of month (1 - 31)
# |  |  |  .------- month (1 - 12) OR jan,feb,mar,apr ...
# |  |  |  |  .---- day of week (0 - 6) (Sunday=0 or 7) OR sun,mon,tue,wed,thu,fri,sat
# |  |  |  |  |
# *  *  *  *  * user-name command to be executed
17 *    * * *   root    cd / && run-parts --report /etc/cron.hourly
25 6    * * *   root    test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.daily )
47 6    * * 7   root    test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.weekly )
52 6    1 * *   root    test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.monthly )
1  *    * * *   root    python3 /photos/script/photosEncrypt.py

`

`
valley@valley:~$ ls -l /bin/bash
-rwsr-xr-x 1 root root 1183448 Apr 18  2022 /bin/bash
valley@valley:~$ bash 
`
<img width="171" alt="image" src="https://github.com/Netex135/netex_ctf_writeups/assets/39178516/a25f3ed2-37e5-45ee-a04b-51a76e994f3e">
