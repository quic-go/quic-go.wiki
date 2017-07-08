## Running it on a server

It is necessary to bind it correctly:
```sh
go run example/main.go -bind "0.0.0.0:6121"
```

## Running the tests

Watching (recursively):
```sh
ginkgo watch -r -skipPackage integrationtests -skipMeasurements
```