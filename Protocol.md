The game looks to be using an RPC protocol to communicate client and server data. The library utilized is Raksha (SpaceApe.Rpc and SpaceApe.Network both give this away)

EndPointConfig(host, port name) contains two entries (Mock and LocalHost)
- EndPointConfig(host: "mock", port: 64, name: "mock");
- EndPointConfig(host: "127.0.0.1", port: 64, name: "local");