go get github.com/megatilt/go-tilt
cd %GOPATH%/src/github.com/megatilt/go-tilt
go get ./...
go install ./...
cd %GOPATH%/bin

tiltnode account new
tiltnode init %GOPATH%/src/github.com/megatilt/go-tilt/cmd/tiltnode/tilt.json
   tiltnode --mine --minerthreads 1 --bootnodes enode://519f5130acbc3a5692f03cb8aedf8f494acfdc3e037cc53e1efa88a3f29179b1a77feacc4a513a0628c87ce5255381938a5822eaa9066d5d671ccfe7471acadc@96.126.108.90:20202

