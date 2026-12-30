# KVTM server list

The 2017 APK fetches this file at start-up to know where to connect.

Format: `HOST:PORT;HOST:PORT;` (one trailing newline).

| file | purpose |
| --- | --- |
| `sl.txt` | short path used by the patched APK (URL must stay <= 63 bytes) |
| `server_list.txt` | same content, human readable |

Raw URL used by the APK:
`http://cdn.jsdelivr.net/gh/Win98Plus/kvtm-serverlist@main/sl.txt`

Edit the file and the next game start uses the new server, no APK rebuild needed.
