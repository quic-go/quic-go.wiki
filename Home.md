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

```go
f, err := os.Create("./log.txt")
defer f.Close()
if err != nil {
	panic(err)
}

utils.SetLogWriter(f)
utils.SetLogLevel(utils.LogLevelDebug)
```

or with a buffered Writer:
```go
f, err := os.Create("./log.txt")
defer f.Close()
if err != nil {
	panic(err)
}
writer := bufio.NewWriter(f)

utils.SetLogWriter(writer)
utils.SetLogLevel(utils.LogLevelDebug)
```