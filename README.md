webrpci
=======

interactive tui webrpc client for your service


## Usage

`go run github.com/webrpc/webrpci -s ./proto/api.gen.json -u http://localhost:3333`

where api.gen.json is made with `webrpc-gen -schema=api.ridl -target=json -out=./api.gen.json`

lots of further updates and improvements can still be made, but its pretty good!


## TODO

1. we can likely just pass the .ridl instead of passing the json, either will be able to work since webrpc-gen will translate ridl to json anyways, so no need for someone to manually do this step
2. cli flags will change still to remove -s and -u, no need for those
3. the overall controls can be improved
4. bunch of stuff like history / handling auth headers etc
5. would be nice in a project to have something like api/.webrpc.json where we list the methods and arguments in examples, so when we load webrpci it can load those to pre-fill common commands to run, etc. and can be committed to git, so common commands can be easily referenced etc etc

