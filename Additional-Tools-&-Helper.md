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

# SAP Remote Function Module (RFM) enumeration report

This ABAP report can be used to enumerate all Remote Function Modules (RFM) in a SAP system.
The report will list all RFMs which do not respond with a Authentication error. The source code can be found below.
Credits: [Joris van de Vis (@kloris)](https://github.com/kloris)

## Setup
1. Setup a new RFC Destination of `Type 3` in Transaction `SM59` with the name of `Z_TEST`. Provide only the port and ip address/hostname of the system to scan but no username/password.
<img width="434" alt="image" src="https://github.com/user-attachments/assets/9b6715f7-5386-48a9-83d8-17011c334de4">
<img width="829" alt="image" src="https://github.com/user-attachments/assets/b2b366ce-0449-4f3a-9d1d-a4be4b7bc6c1">

2. Create a new ABAP Report using Transaction `SE38`
<img width="576" alt="image" src="https://github.com/user-attachments/assets/982ec77a-78e1-49c9-8229-fce393fea0aa">
<img width="694" alt="image" src="https://github.com/user-attachments/assets/a09362a0-2bbd-43ef-af68-2116c70c6ab0">

3. When it asks to create a `Object Directory entry` you can choose `Local Object`
<img width="519" alt="image" src="https://github.com/user-attachments/assets/1548c000-936e-4881-8e5c-096964b8d4bc">

4. Copy the below code and overwrite the existing content in the Window.
<img width="810" alt="image" src="https://github.com/user-attachments/assets/18d17936-5f64-4a62-9940-8c8369de8833">

5. Save and Activate the report





## Usage
1. Return to the intial screen of Transaction `SA38` and execute the program
<img width="572" alt="image" src="https://github.com/user-attachments/assets/94106ca8-a667-415a-b605-b9f7edcf77d6">

2. Make sure that the previous added RFC destination is selected. The execute the program in the background
<img width="602" alt="image" src="https://github.com/user-attachments/assets/33f68865-8dfb-4a6f-9308-a6272b63e6d7">

3. It can take about 1h after the report has finished. The results can be viewed in the spool output via Transaction `SP01`
![image](https://github.com/user-attachments/assets/88ff19b3-ee1b-4655-bb72-7317331f3247)

> To scan another System, just change the connection information within the RFC destination added previous.

## ABAP Code
This code is also avail as document within the [tools](https://github.com/SecuritySilverbacks/SAP-AttackSurfaceDiscovery/tree/master/tools) folder in the Container/Repository.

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
