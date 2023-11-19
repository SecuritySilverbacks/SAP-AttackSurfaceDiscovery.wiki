# `nmap2nuclei-targets.py`

This script will take the xml results of a nmap scan and convert it into a list of `ip/hostname`:`service port` pairs which can be used by tools like nuclei.
If a hostname is used instead of an ip address, the script will prefere the hostname over the ip address

Location of the script: [/tools/nmap2nuclei-targets.py](https://github.com/SecuritySilverbacks/SAP-AttackSurfaceDiscovery/blob/master/tools/nmap2nuclei-targets.py)

## Setup
Install the requirements manually or use the `requirements.txt` which can be found within the `/tools` next to the script
```bash
python3 -m pip install -r requirements.txt 
```

## Usage
- create a nmap xml result by using the option `-oX <output file name>`
```bash
nmap -sSVC -oX scanresult.xml scanme.nmap.org
```
- use the script by provide the input and output filename
```bash
python3 nmap2nuclei-targets.py -i scanresult.xml -o target-list.txt
```

> by using the flag `-v`, the target list will be also printed on the screen.

## Example:
![image](https://github.com/SecuritySilverbacks/SAP-AttackSurfaceDiscovery/assets/68017536/7c5ce2e2-de2a-4c85-9d33-75e279b24b84)
