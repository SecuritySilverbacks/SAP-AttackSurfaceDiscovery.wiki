This Section includes information and details about SAP Databases and Database Software used by SAP like SAP HANA, SAP ASE, etc.

# SAP HANA
The HANA Database SQL client port of the systems index server provides access to the SQL/MDX functionality of the database via JDBC/ODBC. Database clients for administration and development need access to this service. The encrypted communication can be configured using TLS. Wide exposure to administrative database services comes with inherent risks. Specifically weak passwords, insufficient TLS configuration, and hardening and patching of the HANA system can expose an attached surface for various exploit scenarios.

|Port | Used Tools| Additional Notes|
|:--------|:------------|:----------------|
|30015 | NMAP, NMAP erpscan|

If the initial scan has not identified any open ports for the HANA Database, you can try to scan with the below command specifying the HANA Database port if it is not the default one.

```bash
nmap -sV -R -p 30015 -Pn <target>
```

# SAP ASE (Sybase ASE)