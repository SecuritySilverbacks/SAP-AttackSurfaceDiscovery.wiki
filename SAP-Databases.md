This Section includes information and details about SAP Databases and Database Software used by SAP like SAP HANA, SAP ASE, etc.

# SAP HANA
The HANA Database SQL client port of the systems index server provides access to the SQL/MDX functionality of the database via JDBC/ODBC. Database clients for administration and development need access to this service. The encrypted communication can be configured using TLS. Wide exposure to administrative database services comes with inherent risks. Specifically weak passwords, insufficient TLS configuration, and hardening and patching of the HANA system can expose an attached surface for various exploit scenarios.

### Used Network Ports

- `30015`

## Discovery
### Shodan queries
- ``

### Hunter.how queries
- ``

### Nmap

- Scan for SAP HANA ports
```bash
nmap -sV -R -p30015 -Pn <Target Address(es)/Domain Name>
```
- Scan all potential ports using [NMAP ERPscan probes](https://github.com/SecuritySilverbacks/SAP-AttackSurfaceDiscovery/wiki/Getting-Started#setup-nmap-erpscan-probes) service probes
```bash
nmap -sSVC -n -Pn -p30015 --datadir . <Target Address(es)/Domain Name>
```

# SAP ASE (Sybase ASE)

### Used Network Ports

- `4901` - `4999`

## Discovery
### Shodan queries
> At the time of writing the section, Shodan does not scan ports that are used by this service. Therefore, no information/queries are available.

### Hunter.how queries
- `protocol=="ase-adaptive" or protocol=="ase-backup"`

### Nmap

- Scan for SAP ASE Dataserver & Backupserver ports
```bash
nmap -sV -R -p34901-4999 -Pn <Target Address(es)/Domain Name>
```
- Scan all potential ports using [NMAP ERPscan probes](https://github.com/SecuritySilverbacks/SAP-AttackSurfaceDiscovery/wiki/Getting-Started#setup-nmap-erpscan-probes) service probes
```bash
nmap -sSVC -n -Pn -p4901-4999 --datadir . <Target Address(es)/Domain Name>
```