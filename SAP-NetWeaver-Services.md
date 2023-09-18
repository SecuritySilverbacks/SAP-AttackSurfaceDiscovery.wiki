This Section includes information and details about Services provided by SAP NetWeaver deployments. This includes Services like SAP RFC Gateway, SAP Message Server, SAP Internet Communication Manager, etc.

# SAP RFC Gateway
SAP RFC Gateway is a gateway service which standalone, or as part of an SAP ABAP system provides service for the proprietary RFC protocol. Unpatched, or misconfigured installations can yield to full system compromise. Up to unauthenticated remote code execution vulnerabilities. By default, the RFC protocol is not encrypted. Communication encryption has to be set up by the use of [SNC](https://help.sap.com/viewer/e73bba71770e4c0ca5fb2a3c17e8e229/LATEST/en-US/e656f466e99a11d1a5b00000e835363f.html).

|Port | Used Tools| Additional Notes|
|:--------|:------------|:----------------|
|3300 | NMAP, NMAP erpscan|

If the initial scan has not identified any open ports for the SAP Gateway, you can try to scan with the below command specifying the SAP Gateway port if it is not the default one.
```bash
nmap -sV -R -p 3300 -Pn <target>
```
To automate the process for better detection you can use the files found in the 3300 zip file found [here](SAP_Research_Tools). Using the Python script found in the files, read the SAP info where possible (from a Windows machine and adjust in script sysnr=XX to correct system number):
```bash
py.exe SAPinfo_WIN_v2.py <filename_with_ip_addresses>
```
To check whether the gateway is vulnerable use the Gateway_Scanner_RESEARCH_V0.1.py file found [here](SAP_Research_Tools)
```bash
py.exe Gateway_Scanner_RESEARCH_V0.1.py <filename_with_ip_addresses>
```

# SAP Internet Graphic Server (IGS)
SAP Internet Graphic Server (IGS) provides services to generate web graphics. It can run standalone or intergrated in an SAP system. When certain patches are missing the IGS can be vulnerable to various [attacks](https://cve.mitre.org/cgi-bin/cvekey.cgi?keyword=SAP+IGS) yielding for example to arbitrary remote file manipulation or denial of service.

|Port | Used Tools| Additional Notes|
|:--------|:------------|:----------------|
|40080 | NMAP, NMAP erpscan|

If the initial scan has not identified any open ports for the SAP Internet Graphic Server, you can try to scan with the below command specifying the SAP Internet Graphic Server port if it is not the default one.
```bash
nmap -sV -R -p 40080 -Pn <target>
```

# SAP Message Server
## Internal Port
SAP Message Server Internal Port provides cluster management services between the application servers of an SAP system cluster. When exposed to malicious actors it can be [misused](https://github.com/gelim/sap_ms) to bypass protection configurations of the SAP RFC Gateway to allow full system compromise even when the gateway is properly configured.

|Port | Used Tools| Additional Notes|
|:--------|:------------|:----------------|
|3900 | NMAP, NMAP erpscan|

If the initial scan has not identified any open ports for the SAP Message Server Internal, you can try to scan with the below command specifying the SAP Message Server Internal port if it is not the default one.
```bash
nmap -sV -R -p 3900 -Pn <target>
```

## External Port
--Work in progress--

# SAP Internet Communication Manager (ICM)
--Work in progress--

# SAP Start Service

### Used Network Ports
- `5xx13/tcp` (HTTP)
- `5xx14/tcp` (HTTPs)
> xx = Instance Number of the correlating SAP Instance Number


--Work in progress--