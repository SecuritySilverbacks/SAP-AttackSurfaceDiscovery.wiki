# Tools & Environment used

We have conducted our tests using __Ubuntu 22.04__ and __Windows OS__, were necessary, but the tools installation can be done on any Linux distribution, macOS or Windows OS (installation steps on Windows & macOS are not mentioned)


|Tool Name| Installation| Additional Notes|
|:--------|:------------|:----------------|
|NMAP     |`sudo apt install nmap` |Scan tool. Good for smaller subnets|
|SAPROUTER Utilities|SAP Download Manager|Need an S-User to download the utilities|
|GIT   |`sudo apt install git`|Content tracker|
|Python   |`sudo apt install python`|Can be used for automating detection mechanisms|
|Go | `sudo apt install golang-go` | Used by tools like nuclei and others |
|nuclei |`go install -v github.com/projectdiscovery/nuclei/v2/cmd/nuclei@latest`| Open Source Security scanner which can be easily customized and extended. |
|Metasploit Framework |`curl https://raw.githubusercontent.com/rapid7/metasploit-omnibus/master/config/templates/metasploit-framework-wrappers/msfupdate.erb > msfinstall && chmod 755 msfinstall && ./msfinstall`| Metasploit is a framework which contains tools, exploits, scanners and capabitlies which are helpfull for security professions. More can be found on their [Gihub Repository](https://github.com/rapid7/metasploit-framework) |

# Quickstart
To provide an fast and easy way to setup all the tools, scripts and environments explained and described in this Project, a "ready to run" Conatiner images is provided. This includes all the tools and scripts already pre installed. In addtion can it be used as a sandbox environment which does not effect the underlaying operating system.

This section will provide an overview on how the Container is structured and how to get started with the environment. 

## About the Container


## Reqirements

## Getting started with the Container

# Preparing the Environment
## Setup NMAP ERPscan probes

After installing the appropriate tools, we start by detecting SAP services that can present a risk to your organization if misused or misconfigured.

Use NMAP-ERPSCAN service probes to find open SAP services for your organization. (External and internal testing is recommended)
```bash
git clone git://github.com/gelim/nmap-erpscan
cd nmap-erpscan
nmap -n --open --datadir . -sV -p $(./sap_ports.py) $TARGET
# Changing the data directory (--datadir) helps to better identify
# SAP services as they are not added to the default data directory of NMAP
```

## Setup nuclei custom SAP templates
To make use of the workflows and templates of nuclei, also clone the SAP Internet Research repository as this includes the necessary files within the `nuclei-sap-templates` folder.
```bash
git clone https://github.com/NO-MONKEY/SAP-Internet-Research
```

## Install Nuclei

Nuclei is based on the `go` programming language. As of this, go version 1.20 is required to allow Nuclei to work properly.
After installing go language, install Nuclei using the following command:

```bash
go install -v github.com/projectdiscovery/nuclei/v2/cmd/nuclei@latest
```

To use Homebrew (macOS) or Docker, follow the [installation guide](https://github.com/projectdiscovery/nuclei#install-nuclei)

For a detailed guide on how to use Nuclei, the [Documentation](https://docs.nuclei.sh/getting-started/overview) provides detailed insights

### Nuclei Quick Start
Nuclei is higly customizeable and allows to be configured through a hughe ammount of command line flags.
In this section, some will be highlighted which are important for the use in combination with the provided templates.

|Commandline Parameter | Description
|:-------------------|:-------------|
|`-t / -templates` | specify template / path to templates folder|
|`-u / -target` | specify target url/host|
|`-l / -list` | specify a list of target urls/hosts|
|`-o / -output`|output file to write found issues/vulnerabilities|
|`-v / -vv / ...`|verbose output; the more 'v', the more verbose|
|`-w / -workflows`|provide a workflow instead of a template|
|`-p / -proxy`|list of http/socks5 proxy to use|

### Nuclei input schema
The provided nuclei templates expect the following schema for targets:
- `<IP address>:<Port>`
- `<IP address>`
- `<FQDN>:<Port>`
- `<FQDN>`

> There is no need to specify schemas like `http://` or `https://`. If necessary, the template includes the schema by default.

> For a successfull service identification, it is required that the related port is specified togeter with the IP address/FQDN in the target list. To identify multiple services with a single list, the same IP Address/FQDN needs to be added for each IP/FQDN:Service pair.

Example of a list of targets`
```
example.com
ex4mpl3.com:8443
1.1.1.1
2.2.2.2:8101
```