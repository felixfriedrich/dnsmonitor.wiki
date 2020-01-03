## Mail

```
$ go run cmd/integration_test/main.go --mail
```

After setting the needed environment variables (the above command shows you which), a successful run looks like this:

```
$ go run cmd/integration_test/main.go --mail
Sending mail via smtp.fastmail.com
OK
```

## SMS

```
$ go run cmd/integration_test/main.go --vendor
flag needs an argument: -vendor
Usage of /tmp/go-build871334738/b001/exe/main:
  -vendor value
    	alerting vendor, e.g. 'messagebird'.
exit status 2
```

Choose a vendor for SMS sending:
```
$ go run cmd/integration_test/main.go --vendor messagebird
```
The above command will show you the environment variables needed. MessageBird actually provides a access key for testing.