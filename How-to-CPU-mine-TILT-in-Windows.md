**Building from source code (This assumes you have golang already)**  
  
**Build the binaries:**  
  
`go get github.com/megatilt/go-tilt`  
`cd %GOPATH%/src/github.com/megatilt/go-tilt`  
`go get ./...`  
`go install ./...`  
`cd %GOPATH%/bin`  

**Create a new account**  
The new account will receive your mining rewards  
`tiltnode account new`  
  
Initialize the genesis block  
`tiltnode init %GOPATH%/src/github.com/megatilt/go-tilt/cmd/tiltnode/tilt.json`  

Start mining  
`tiltnode --mine --minerthreads 1 --bootnodes enode://519f5130acbc3a5692f03cb8aedf8f494acfdc3e037cc53e1efa88a3f29179b1a77feacc4a513a0628c87ce5255381938a5822eaa9066d5d671ccfe7471acadc@96.126.108.90:20202`  

**If you don't want to build from the source code:**  
  
**Download the binaries from here**  
`https://github.com/megatilt/go-tilt/releases/download/1.0.0/tilt.zip`  
  
**Create a new account**  
`tiltnode account new`  
The new account will receive the mining rewards  
  
**Initialize the genesis block**  
`tiltnode init tilt.json`  
  
**Start mining**  
`tiltnode --mine --minerthreads 1 --bootnodes enode://519f5130acbc3a5692f03cb8aedf8f494acfdc3e037cc53e1efa88a3f29179b1a77feacc4a513a0628c87ce5255381938a5822eaa9066d5d671ccfe7471acadc@96.126.108.90:20202`  
