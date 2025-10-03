# CVE-2024-9264: Grafana SQL Expressions allow for remote code execution

## Identification

- CVE-2024-9264 was first seen in [18/10/2024][1] and it only works if the duckdb binary is present in Grafana's path.
- Allowed users with permissions viewer or higher to execute SQL Queries that weren't sanitized, leading to file inclusion and command injection.
- [All Versions 11][2] of Grafana were affected by this exploit.

## Catalog

- The CVE was found in [26/09/2024 at 15:54][2] by internal staff.
- CVSS Score: [9.9][1]
- Current EPSS score: [92.23%][1]

## Exploit

- [Public exploits][3] use Python scripts to automate file reading or command execution through SQL injection in DuckDB within Grafana dashboards.
- Exploitation typically involves [modifying HTTP requests][4] to use the vulnerable "sql" expression type with DuckDB queries.
- Attackers can automate arbitrary file access or environment variable extraction without the need for a visible dashboard, only valid permissions.

## Attacks

- Open-source security researchers have [demonstrated successful attacks][5] in test environments using public proof-of-concept exploits, including file extraction and command execution.
- Simulation attacks achieved remote code execution without user interaction, requiring only Viewer-level access.

## Correction

- Patch: [Update Grafana][2] to 11.0.5+security-01, 11.1.6+security-01, 11.2.1+security-01 or newer. The patch eliminates SQL Expressions, fully preventing exploitation.
- Workaround: [Remove DuckDB binary][2] from PATH or system; it is unnecessary for Grafana’s normal functionality.
- Mitigation: Restrict Viewer+ permissions, remove DuckDB, apply patch, and deploy Web Application Firewall to [block suspicious SQL commands][7].
- Post-fix verification: Test with dashboard using “sql” expression [attempting file read or command execution][2]; confirm it fails.

[1]: https://www.cvedetails.com/cve/CVE-2024-9264/
[2]: https://grafana.com/blog/2024/10/17/grafana-security-release-critical-severity-fix-for-cve-2024-9264/
[3]: https://github.com/nollium/CVE-2024-9264
[4]: https://dev.to/carrie_luo1/poc-of-grafana-post-auth-duckdb-sql-injection-file-read-cve-2024-9264-1pnm
[5]: https://github.com/z3k0sec/File-Read-CVE-2024-9264/
[7]: https://www.indusface.com/blog/cve-2024-9264-grafanas-sql-expressions-vulnerability/
