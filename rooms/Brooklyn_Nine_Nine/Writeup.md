# RECON

## NMAP

- Results : [nmapServices.txt](./Recon/nmapServices.txt)
- Check FTP for anon logins and further clues
- SSH comes in handy to get access on weaker password
- HTTP server is online

## GOBUSTER

- Since HTTP server is online we can perform a directory enumeration
- Results : [gobusterDE.txt](./Recon/gobusterDE.txt)
- We have index.html


# ACCESS

## FTP
- Allows anonymous login
- retrieved a file [note_to_jake.txt](./Recon/note_to_jake.txt)
- The note suggests easy password on jakes username

## HYDRA
- Since jake has a easy password use:
> hydra -l jake -P rockyou.txt ssh://MACHINE_IP


# USER FLAG
We have access to jake. poking around the available directories and files I found the user flag in /home/holt/user.txt

# PRIVILEGE ESCALATION

check for commands user is permitted to throough sudo
> sudo -l

Jake can run less as sudo without password

less can initialize its own child process with it command execution capability. Less any file as sudo and you can execute !/bin/sh as root

> sudo less .sudo_as_admin_successful

Then type !/bin/sh

#appears in the terminal


# ROOT FLAG

> # whoami 

to verify root

We traverse to the root home and we find root.txt


# CHALLENGES
- Couldnt figure out the privilege escalation path I digged into the http server and found a comment in the index.html "Have you heard of steganography?"
- Followed it and enumerated the image on the website using exiftool, strings, binwalk but found no leads


