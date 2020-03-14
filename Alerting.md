## E-Mail

```
$ ./bin/dnsmonitor -domain google.com --mail
```

Configuration:
```
This application is configured via the environment. The following environment
variables can be used:

KEY	TYPE	DEFAULT	REQUIRED	DESCRIPTION
DNSMONITOR_MAIL_HOST	String	127.0.0.1		
DNSMONITOR_MAIL_PORT	Integer	25		
DNSMONITOR_MAIL_USERNAME	String		true	
DNSMONITOR_MAIL_PASSWORD	String		true	
DNSMONITOR_MAIL_FROM	String		true	
DNSMONITOR_MAIL_TO	String		true	
```

## SMS

### Messagebird

https://www.messagebird.com/en/

```
$ ./bin/dnsmonitor -domain google.com -sms -vendor messagebird
```

Configuration:
```
This application is configured via the environment. The following environment
variables can be used:

KEY	TYPE	DEFAULT	REQUIRED	DESCRIPTION
DNSMONITOR_MESSAGEBIRD_ACCESSKEY	String		true	
DNSMONITOR_MESSAGEBIRD_SENDER	String		true	
DNSMONITOR_MESSAGEBIRD_RECEIPIENTS	Comma-separated list of String		true
```


### SMS77

https://www.sms77.io/en/

```
$ ./bin/dnsmonitor -domain google.com -sms -vendor sms77
```


```
KEY	TYPE	DEFAULT	REQUIRED	DESCRIPTION
DNSMONITOR_SMS77_APIKEY	String		true	
DNSMONITOR_SMS77_SENDER	String		true	
DNSMONITOR_SMS77_RECIPIENT	String		true	
DNSMONITOR_SMS77_DEBUG	True or False	false	false	
```