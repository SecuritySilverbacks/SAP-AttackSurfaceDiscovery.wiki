This Section includes information and details about independent SAP Services like SAPRouter, SAP Cloud Connector, etc.

# SAPRouter
SAPouter [product info](https://support.sap.com/en/tools/connectivity-tools/saprouter.html) is a reverse proxy for the SAP proprietary RFC protocol. An insecurely configured SAProuter can allow an attacker to discover SAP installations behind the reverse proxy and force unencrypted communication. Unpatched versions are known to be vulnerable to denial of service attacks and compromise of configuration [CVEs](https://cve.mitre.org/cgi-bin/cvekey.cgi?keyword=SAProuter)

|Port | Used Tools| Additional Notes|
|:--------|:------------|:----------------|
|3299 | NMAP, SAPRouter Utilities|

If the initial scan has not identified any open ports for the SAPRouter, you can try to scan with below command specifying the SAPRouter port if it is not the default one.

```bash
nmap -sV -n -p 3299 -Pn $TARGET -oX output_nmap_3299.txt
```
Identifying SAPRouter. *Red circle is shown in the image below*
<img width="1195" alt="saprouter_identify" src="https://github.com/NO-MONKEY/SAP-Internet-Research/assets/68017536/89605d44-4b6a-4820-b6b9-9dcaa8e340be">

In order to further test the SAPRouter and determine whether access is allowed or denied, you will require to download the SAPRouter utilities from the SAP download manager using your S-USER. (The S-USER is given to organizations that have deployed or is currently implementing any SAP applications)

In order to determine whether access is allowed or not, use the below command.

```bash
saprouter -L -H <target>
```
- Access denied
<img width="1174" alt="saprouter_denied" src="https://github.com/NO-MONKEY/SAP-Internet-Research/assets/68017536/8b60e757-18ef-45fd-ba00-786e90d7143a">

- Access allowed
<img width="983" alt="saprouter_allowed" src="https://github.com/NO-MONKEY/SAP-Internet-Research/assets/68017536/9993b7f9-9247-475a-b652-bd1ac3eab203">

The above reply shows the SAProuter connection list, this information can be very critical as it may allow routing from the internet to the internal local network, this information is usually available in and can be retrieved from the SAPROUTTAB file.


To automate the process for better detection you can use the python script *inforequest_saprouter_WIN.py* found [here](SAP_Research_Tools).

To run the script use the below syntax:

```bash
python inforequest_saprouter_WIN.py <filename_with_ip_addresses>
```

# SAP Cloud Connector
--Work in progress--