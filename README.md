# threat-hunting-queries

SIEM hunt queries for Splunk (SPL) and Microsoft Sentinel (KQL), organized by MITRE ATT&CK technique.

## Coverage
| Technique | Name | Platform |
|---|---|---|
| T1059.001 | PowerShell (encoded command) | Splunk, Sentinel |
| T1078 | Valid Accounts (off-hours logon) | Sentinel |

## Usage
- Splunk: paste the `.spl` query into Search and adjust the index and sourcetype to your data.
- Sentinel: paste the `.kql` query into Logs and adjust the table names if needed.

## Data note
Queries are generic and written for common field names. No environment-specific data is included.
