# Welcome to the DNS_From_QRadar wiki!

# Usage

The usage and function of this program are rather simple.  All you need to do is run the Python script.  When prompted paste in the Base64 payload from a QRadar flow record.  The script uses dnslib to then output the DNS payload in a readable manner.

This is useful for incident response and forensics.

## Example

![Sample Output](http://i.imgur.com/M4XPUm3.png)

$ python DNS_Decode_Qradar.py 
Paste the base64 DNS payload here:  EsYAEAABAAAAAAABCXJ0Yi1jc3luYw1zbWFydGFkc2VydmVyA2NvbQAAAQABAAApEAAAAAAAAAA=
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 4806
;; flags: ; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 1
;; QUESTION SECTION:
;rtb-csync.smartadserver.com.   IN      A
;; ADDITIONAL SECTION:
;OPT PSEUDOSECTION
;EDNS: version: 0, flags: ; udp: 4096
# Future Features

Currently the script is very simple.  Down the road I'll allow multiple Base64 inputs from a file.