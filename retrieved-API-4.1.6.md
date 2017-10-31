# retrieved API List

| API name | Description |
| -------- | ----------- |
| search   | Search mails |
| page     | Get searching result with paging |
| get-meta | Get mail metadata |
| get-raw  | Get mail rawdata |

# AFS API List

| API name | Description |
| -------- | ----------- |
| list-store   | Explore the file tree in [[Archive File System]]  |
| list-device  | Explore storages in [[Archive File System]]  |
| list-policy  | Explore life-management polices in [Archive File System]  |
| copy         | Copy files from a store to another  |
| move         | Move files from a store to another  |
| delete       | Delete files  |


# Flag List
## Mail Flags

以參數_flag_傳入
* Direction flags such as: INBOUND, OUTBOUND, LOCAL, RELAY
* Mail flags such as: ~~SPAM~~, ~~HAM~~
, BCC, VRFY, SECURE,INBOX,OUTBOX, MARK
* Reported flags such as: REPORT_SOLVED, REPORTED, CANT_REPORT, REPORT_OVERDUE, REPORT_USER_SETTING
* Audit flags such as: HANDLING, PENDING, REJECTED, DROPPED, RELEASED
* Crypto flags such as: SENC, HENC, CENC (依序代表SMIME, HTTPS和user-defined)

## Protocol Flags
# Mail ID Format
# Error Handling
# Parameters for all APIs
# API
## search
