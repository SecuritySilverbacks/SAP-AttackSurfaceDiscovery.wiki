This Section includes information and details about independent SAP Services like SAPRouter, SAP Cloud Connector, etc.

# SAPRouter
[SAPRouter](https://support.sap.com/en/tools/connectivity-tools/saprouter.html) is a reverse proxy for the SAP proprietary RFC protocol. An insecurely configured SAProuter can allow an attacker to discover SAP installations behind the reverse proxy and force unencrypted communication. Unpatched versions are known to be vulnerable to denial of service attacks and compromise of configuration [CVE overview](https://cve.mitre.org/cgi-bin/cvekey.cgi?keyword=SAProuter).

### Used Network Ports
- `3299/tcp`

## Discovery
### Shodan queries
- `port:3299 !HTTP Network packet too big`
- `port:3299 product:"SAProuter"`

### Hunter.how queries
- `ip.port=="3299"&&protocol=="saprouter"`

### Nmap
> Replace the `<Target Address(es)/Domain Name>` with the IP addresses e.g. discovered via Shodan
```bash
nmap -sSVC -n -Pn -p3299 <Target Address(es)/Domain Name>
```

### Nuclei
- Only service discovery
> Replace the <Target Address/Domain Name> with the IP addresses. Alternative, specify a list of Domains/IP Addresses using option -l
```bash
nuclei -t nuclei-sap-templates/saprouter/sap-router.yaml -u <Target Address/Domain Name>
```
![Nuclei example of SAPRouter discovery](https://github.com/SecuritySilverbacks/SAP-AttackSurfaceDiscovery/assets/68017536/d7e65f7a-50f3-4927-b8ae-f2069feae74a)
- Check for *SAPROUTTAB Connection Table* leak
> Replace the <Target Address/Domain Name> with the IP addresses. Alternative, specify a list of Domains/IP Addresses using option -l
```bash
nuclei -t nuclei-sap-templates/saprouter/sap-router-info-leak.yaml -u <Target Address/Domain Name>
```
![Nuclei example of SAPRouter Connection table dump](https://github.com/SecuritySilverbacks/SAP-AttackSurfaceDiscovery/assets/68017536/bf93da1c-7173-4be4-945b-7d181aef95d3)
- Use Nuclei workflow to combine above scans for bulk scanning
> Replace the <Target Address/Domain Name> with the IP addresses. Alternative, specify a list of Domains/IP Addresses using option -l
```bash
nuclei -w nuclei-sap-templates/workflow-saprouter.yaml -u <Target Address/Domain Name>
```

## Background
In order to manually test if the service on the given port is an SAPRouter, the following command can help:
> Replace the <Target Address/Domain Name> with the IP addresses.
```bash
ncat <Target Address/Domain Name> 3299
```
This will result in returning some encoded data including strings like "NI (network interface)" or "SAProuter 38.9 on 'sandbox'". Only using this information, you can conclude the following:
- validate that the service is SAPRouter
- SAPRouter Version
- Hostname of the System running SAPRouter

![ncat to connect to SAPRouter port](https://github.com/SecuritySilverbacks/SAP-AttackSurfaceDiscovery/assets/68017536/269c90d9-35b3-483c-b1a5-64273aba35ae)

In order to further test the SAPRouter and determine whether access is allowed or denied, you will require to download the SAPRouter utilities from the SAP download manager using your S-USER. (The S-USER is given to organizations that have deployed or is currently implementing any SAP applications)

In order to determine whether access is allowed or not, use the below command.

> Replace the <Target Address/Domain Name> with the IP addresses.
```bash
saprouter -L -H <Target Address/Domain Name>
```
Example if **Access is denied**:

![saprouter_access_denied](https://github.com/SecuritySilverbacks/SAP-AttackSurfaceDiscovery/assets/68017536/e887933b-86a1-4f2b-a670-f472ce811f4b)

Example if **Access is allowed**:

![saprouter_insecure](https://github.com/SecuritySilverbacks/SAP-AttackSurfaceDiscovery/assets/68017536/0367033c-faa0-4269-9e46-45c78a20e425)

The above reply shows the SAProuter connection list, this information can be very critical as it may allow routing from the internet to the internal local network, this information is usually available in and can be retrieved from the SAPROUTTAB file.

## Additional Information & Tools

### Metasploit Framework Modules
- `auxiliary/scanner/sap/sap_router_info_request`
- `auxiliary/scanner/sap/sap_router_portscanner`

# SAP Cloud Connector

The [SAP Cloud Connector](https://help.sap.com/docs/connectivity/sap-btp-connectivity-cf/cloud-connector) is a component of the SAP Business Technology Platform (BTP) that enables secure connectivity between on-premises systems and various cloud services and applications within the SAP BTP ecosystem. It plays a crucial role in integrating and extending on-premises business processes with cloud-based solutions and services while ensuring data security and compliance. This includes to allow to access sensitive information from within SAP BTP which are stored within the e.g. on-prem SAP System.
Due to the sensitivity and criticality of the information, it is important to protect the SAP Cloud Connector in particular from unauthorized access.

### Used Network Ports
- `8443/tcp` (HTTPs)

## Discovery
### Shodan queries
- `title:"Login" port:8443 product:"Apache Tomcat/Coyote JSP engine" http.component:"OpenUI5"`
- `title:"Login" port:8443 product:"Apache Tomcat/Coyote JSP engine" http.favicon.hash:-425273705`

### Hunter.how queries
- `web.title="Login" and protocol=="https" and web.body="sccLogin" and ip.port=="8443"`

### Nmap
> Replace the `<Target Address(es)/Domain Name>` with the IP addresses e.g. discovered via Shodan
```bash
nmap -sSVC -n -Pn -p8443 <Target Address(es)/Domain Name>
```
![Screenshot from 2023-09-13 08-39-48](https://github.com/SecuritySilverbacks/SAP-AttackSurfaceDiscovery/assets/68017536/805342f0-6b15-4d79-a0ca-6448dddf063f)

### Nuclei
- Only service discovery
> Replace the <Target Address/Domain Name> with the IP addresses. Alternative, specify a list of Domains/IP Addresses using option -l
> There is no need to specify the Port but it is required to provide an URL as input e.g. https://<IP/Hostname>
```bash
nuclei -t nuclei-sap-templates/sap_cloud_connector/sap-cloud-connector-detection.yaml -u <Target URL>
```
![Screenshot from 2023-09-13 08-59-50](https://github.com/SecuritySilverbacks/SAP-AttackSurfaceDiscovery/assets/68017536/71c3ee18-c8ea-4905-b8e9-defd79f2c839)

- Check for use of the default Credentials (`Administrator` / `manage`)
> Replace the <Target Address/Domain Name> with the IP addresses. Alternative, specify a list of Domains/IP Addresses using option -l
> It is required to provide an URL including the port as input e.g. https://<IP/Hostname>:8443
```bash
nuclei -t nuclei-sap-templates/sap_cloud_connector/sap-cc-default-credentials.yaml -u <Target URL with Port>
```
![Screenshot from 2023-09-13 09-05-26](https://github.com/SecuritySilverbacks/SAP-AttackSurfaceDiscovery/assets/68017536/416ff216-cdc2-4312-a98d-f90769d96096)
- Use Nuclei workflow to combine above scans for bulk scanning
> Replace the <Target Address/Domain Name> with the IP addresses. Alternative, specify a list of Domains/IP Addresses using option -l
> It is required to provide an URL including the port as input e.g. https://<IP/Hostname>:8443
```bash
nuclei -w nuclei-sap-templates/workflow-sap-cc.yaml -u <Target URL>
```

## Additional Information & Tools
- [Cloud Connector, explained in simple terms](https://blogs.sap.com/2022/02/03/cloud-connector-explained-in-simple-terms/)
- [Cloud Connector Security Guide](https://help.sap.com/docs/connectivity/sap-btp-connectivity-cf/cloud-connector-security)

# SAP Web Dispatcher

The [SAP Web Dispatcher](https://help.sap.com/docs/ABAP_PLATFORM_NEW/683d6a1797a34730a6e005d1e8de6f22/488fe37933114e6fe10000000a421937.html?locale=en-US) is a reverse proxy solution from SAP. It is commonly located between the Isternet and the SAP Systems. SAP Web Dispatcher allows to loadbalance incomming http traffic between multiple SAP Application server, includes capabilities to filter for specific url paths and allow or reject session in general.
The http access logging contains more details compared to the SAP Internet Communication Manager (ICM) itself.

SAP Web Dispatcher provides it's own administrative http portal which can be a hughe security risk when exposed to the broad internet.

### Used Network Ports

 SAP Web Dispatcher allows to configure the ports and has no static predefined ports. See below examples of common and often used http/s ports used with SAP.

- `80/tcp`
- `443/tcp`
- `8000/tcp`
- `any other potential port which hosts a webservice`

If SAP Web Dispatcher is used together with SAP HANA, the following ports are used by the service.

> xx = Instance Number of the correlating SAP Instance Number
- `80xx/tcp` (as part of SAP HANA)
- `43xx/tcp` (as part of SAP HANA)


## Discovery
### Shodan queries
- `"server: Web Dispatcher"`

### Hunter.how queries
- `web.body="SAP Web Dispatcher"&&header="sap"`
- `header="Server: Web Dispatcher"` (newer releases > 7.77)

### Nmap
> Replace the `<Target Address(es)/Domain Name>` with the IP addresses e.g. discovered via Shodan/Hunter.how and `<Port>` with the identified port or just do a generic without the `-p` option.
```bash
nmap -sSVC -n -Pn -p<Port> <Target Address(es)/Domain Name>
```
![Screenshot from 2023-12-24 15-47-04](https://github.com/SecuritySilverbacks/SAP-AttackSurfaceDiscovery/assets/68017536/2f3901e2-9293-4c5b-937d-604357b6114d)

### Nuclei
- Only service discovery
> Replace the <Target Address/Domain Name> with the IP addresses. Alternatively, specify a list of Domains/IP Addresses using option -l
> There is no need to specify the Port but it is required to provide a URL as input e.g. https://<IP/Hostname>
```bash
nuclei -t nuclei-sap-templates/sap_web_dispatcher/sap-web-dispatcher-detection.yaml -u <Target URL>
```
![Screenshot 2024-01-10 at 14 15 50](https://github.com/SecuritySilverbacks/SAP-AttackSurfaceDiscovery/assets/68017536/e17e9f4f-5fa3-4140-8ec4-411aa8a5ba75)


- Discovery of Admin Web interface
> Replace the <Target Address/Domain Name> with the IP addresses. Alternatively, specify a list of Domains/IP Addresses using option -l
> There is no need to specify the Port but it is required to provide a URL as input e.g. https://<IP/Hostname>
```bash
nuclei -t nuclei-sap-templates/sap_web_dispatcher/sap-web-dispatcher-admin-portal.yaml -u <Target URL>
```
![Screenshot 2024-01-10 at 14 10 16](https://github.com/SecuritySilverbacks/SAP-AttackSurfaceDiscovery/assets/68017536/80df5aa6-1a8d-49dc-af2a-3a0850c1ba84)

- Use Nuclei workflow to combine above scans for bulk scanning
> Replace the <Target Address/Domain Name> with the IP addresses. Alternative, specify a list of Domains/IP Addresses using option -l
> It is required to provide an URL including the port as input e.g. https://<IP/Hostname>:8443
```bash
nuclei -w nuclei-sap-templates/workflow-sap-web-dispatcher.yaml -u <Target URL>
```

- scan for CVE-2022-22536 vulnerability
> Replace the <Target Address/Domain Name> with the IP addresses. Alternative, specify a list of Domains/IP Addresses using option -l
> It is required to provide an URL including the port as input e.g. https://<IP/Hostname>:8443
```bash
nuclei -t https://raw.githubusercontent.com/projectdiscovery/nuclei-templates/main/http/cves/2022/CVE-2022-22536.yaml -u <Target URL>
```


## Additional Information & Tools
- [CVE-2022-22536 - Request smuggling and request concatenation in SAP NetWeaver, SAP Content Server and SAP Web Dispatcher](https://blogs.sap.com/2022/02/11/remediation-of-cve-2022-22536-request-smuggling-and-request-concatenation-in-sap-netweaver-sap-content-server-and-sap-web-dispatcher/)
- [CVE-2022-22536 scanner](https://github.com/Onapsis/onapsis_icmad_scanner)
- [CVE-2022-222536 nuclei template](https://raw.githubusercontent.com/projectdiscovery/nuclei-templates/main/http/cves/2022/CVE-2022-22536.yaml)