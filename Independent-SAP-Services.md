This Section includes information and details about independent SAP Services like SAPRouter, SAP Cloud Connector, etc.

# SAPRouter
[SAPRouter](https://support.sap.com/en/tools/connectivity-tools/saprouter.html) is a reverse proxy for the SAP proprietary RFC protocol. An insecurely configured SAProuter can allow an attacker to discover SAP installations behind the reverse proxy and force unencrypted communication. Unpatched versions are known to be vulnerable to denial of service attacks and compromise of configuration [CVE overview](https://cve.mitre.org/cgi-bin/cvekey.cgi?keyword=SAProuter).

- **Use Network Ports**
  - `3299/tcp`

## Discovery
- **Shodan queries**
  - `port:3299 !HTTP Network packet too big`
  - `port:3299 product:"SAProuter"`

- **Nmap**
```bash
nmap -sSVC -n -Pn -p3299 <Target Address(es)/Domain Name>
```
> Replace the `<Target Address(es)/Domain Name>` with the IP addresses e.g. discovered via Shodan

- **Nuclei**
  - Only service discovery
  ```bash
  # Replace the <Target Address/Domain Name> with the IP addresses. Alternative, specify a list of Domains/IP Addresses using option -l

  nuclei -t nuclei-templates/saprouter/sap-router.yaml -u <Target Address/Domain Name>
  ```
  ![Nuclei example of SAPRouter discovery](https://github.com/NO-MONKEY/SAP-AttackSurfaceDiscovery/assets/68017536/d7e65f7a-50f3-4927-b8ae-f2069feae74a)
  - Check for *SAPROUTTAB Connection Table* leak
  ```bash
  # Replace the <Target Address/Domain Name> with the IP addresses. Alternative, specify a list of Domains/IP Addresses using option -l
  
  nuclei -t nuclei-templates/saprouter/sap-router-info-leak.yaml -u <Target Address/Domain Name>
  ```
  ![Nuclei example of SAPRouter Connection table dump](https://github.com/NO-MONKEY/SAP-AttackSurfaceDiscovery/assets/68017536/bf93da1c-7173-4be4-945b-7d181aef95d3)
  - Use Nuclei workflow to combine above scans for bulk scanning
  ```bash
  # Replace the <Target Address/Domain Name> with the IP addresses. Alternative, specify a list of Domains/IP Addresses using option -l
  
  nuclei -w nuclei-templates/workflow-saprouter.yaml -u <Target Address/Domain Name>
  ```

# Background
In order to manually test if the service on the given port is an SAPRouter, the following command can help:
```bash
ncat <Target Address/Domain Name> 3299
```
This will result in returning some encoded data including strings like "NI (network interface)" or "SAProuter 38.9 on 'sandbox'". Only using this information, you can conclude the following:
- validate that the service is SAPRouter
- SAPRouter Version
- Hostname of the System running SAPRouter


![ncat to connect to SAPRouter port](https://github.com/NO-MONKEY/SAP-AttackSurfaceDiscovery/assets/68017536/269c90d9-35b3-483c-b1a5-64273aba35ae)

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

## Additional Information & Tools

- **Metasploit Framework Modules**
  - `auxiliary/scanner/sap/sap_router_info_request`
  - `auxiliary/scanner/sap/sap_router_portscanner`

# SAP Cloud Connector
--Work in progress--