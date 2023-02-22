1.编译官方原版filecoin-ffi

CGO_ENABLED=1 GOOS=windows GOARCH=amd64 CC=/opt/local/bin/x86_64-w64-mingw32-gcc go build