## Running it on a server

It is necessary to bind it correctly:
```sh
go run example/main.go -bind "0.0.0.0:6121"
```

## Watching

```sh
ginkgo watch -r -skipPackage integrationtests -skipMeasurements
```

## Enable logging in a test

Launch with env `QUIC_GO_LOG_LEVEL=x` set, with x:

- 1 for Debug
- 2 for Info
- 3 for Error
- 4 for no logging (default)

To write the logs to a file:

```go
f, err := os.Create("./log.txt")
defer f.Close()
if err != nil {
	panic(err)
}

log.SetOutput(f)
```

or with a buffered Writer:
```go
f, err := os.Create("./log.txt")
defer f.Close()
if err != nil {
	panic(err)
}
writer := bufio.NewWriter(f)

log.SetOutput(writer)
```