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

## Example
![image](https://github.com/SecuritySilverbacks/SAP-AttackSurfaceDiscovery/assets/68017536/7c5ce2e2-de2a-4c85-9d33-75e279b24b84)

# SAP RFM enumeration report

This ABAP report can be used to enumerate all Remote Function Modules (RFM) in a SAP system.
The report will list all RFMs which do not respond with a Authentication error. The source code can be found below.
Credits: [Joris van de Vis (@kloris)](https://github.com/kloris)

## Setup


## Usage


## ABAP Code
```abap
*&---------------------------------------------------------------------*
*& Report ZZ_ENUMERATE_REMOTE_FUNCMODS
*&---------------------------------------------------------------------*
*& Author Joris van de Vis (@kloris)
*&---------------------------------------------------------------------*
REPORT ZZ_ENUMERATE_REMOTE_FUNCMODS.
 
PARAMETERS: P_RFCDES LIKE RFCDES-RFCDEST DEFAULT 'Z_TEST'.                   "This is a RFC dest in SM59 pointing to another SAP system with no user/pw in it
 
TYPES: BEGIN OF T_ITAB,
         FUNCNAME LIKE TFDIR-FUNCNAME,
       END OF T_ITAB.
 
DATA: LT_ITAB TYPE TABLE OF T_ITAB,
      LS_ITAB LIKE LINE OF LT_ITAB.
 
* Retreive remote enabled function modules from table TFDIR
SELECT FUNCNAME FROM TFDIR
INTO LS_ITAB
WHERE FMODE = 'R'.
* and put in itab
  APPEND LS_ITAB TO LT_ITAB.
ENDSELECT.
 
* Loop over itab
LOOP AT LT_ITAB INTO LS_ITAB.
* Call remote function in other SAP system and check if it is authenticated or not
  CALL FUNCTION LS_ITAB-FUNCNAME DESTINATION P_RFCDES
    EXCEPTIONS
      OTHERS = 2.
 
  IF SY-SUBRC <> 2.
* Implement suitable error handling here
    WRITE: / 'Unauthentcated RFC Enabled Function Module found:', LS_ITAB-FUNCNAME.
 
  ENDIF.
ENDLOOP.
```
