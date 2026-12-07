# RECON PHASE

## NMAP

- Start off with Nmap to check the service version number for possible outdated web server software

### Results

- Nmap result in [nmapHTTP.txt](./Recon/nmapHTTP.txt) file
- Nothing interesting about the web server


## WHATWEB

- Whatweb for further tech enumeration

### Results 

- Results in [whatweb.txt](./Recon/whatweb.txt) file
- Nothing interesting about the tech stack


## GOBUSTER

- Using this tool for a directory enumeration of the http server

### Results

- Results in [gobusterDE.txt](./Recon/gobusterDE.txt)
- This reveals that the websites version control is accessible through the webserver
- This provides a possible attack-surface

# ASSET RECOVERY

## git-dumper
- A python tool to recover a usable git repo from export .git

> git-dumper http://MACHINE_IP:8080/.git ./Assets/recovered

- We have the git repo which we will comb through for flag or any other leads

> grep -rnw './Assets/recovered/' -e 'THM'

- The Flag has been retrieved <details><summary> FLAG </summary>THM{byt3_l0tus_n3v3r_f0rg3ts}</details>
