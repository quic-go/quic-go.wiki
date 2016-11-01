## Running it on a server

It is necessary to bind it correctly:
```sh
go run example/main.go -bind "0.0.0.0:6121"
```

## Watching

```sh
ginkgo watch -r -skipPackage integrationtests -skipMeasurements
```

## Profiling

On OS X:

```sh
go build example/main.go && ./main -www ~/Downloads
# Start a download
sudo dtrace -x ustackframes=1000 -n 'profile-99 /execname == "main" && arg1/ { @[ustack()] = count(); } tick-60s { exit(0); }' -o out.dtrace
# Ctrl+C after some time
~/src/FlameGraph/stackcollapse.pl out.dtrace > folded.dtrace && sed 's|github.com/lucas-clemente/quic-go.||g' folded.dtrace > stripped.dtrace && ~/src/FlameGraph/flamegraph.pl --minwidth 1 stripped.dtrace > dtrace.svg && open dtrace.svg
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
writer = bufio.NewWriter(f)

utils.SetLogWriter(writer)
utils.SetLogLevel(utils.LogLevelDebug)
```