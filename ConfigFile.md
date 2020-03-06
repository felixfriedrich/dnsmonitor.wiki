NAME can be any arbitrary name accepted by the yml format.

| key  | comment | mandatory? | default |
| ---- | ------- | ---------- | ------- |
| checks.NAME.domains | List of domains to check  | yes | - |
| checks.NAME.dns | DNS server to use for check  | no | 8.8.8.8 |
| checks.NAME.interval | Interval in seconds between checks | no | 300 |
| checks.NAME.mail | Send an E-Mail in case a DNS record changes | no | False |
| checks.NAME.sms | Send a SMS in case a DNS record changes | no | False |
| checks.NAME.silent | Don't output anything | no | False |

