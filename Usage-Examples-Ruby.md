**Querying game servers**
`Querying a GoldSrc game server listening on IP 192.168.0.114 and port 27016`
```rb
server_ip = IPAddr.new("192.168.0.114")
server = GoldSrcServer.new(server_ip, 27016)
server.init
puts server.get_players
```

**Querying master servers**
`Querying the GoldSrc master server and getting a random GoldSrc server`
```rb
master = MasterServer.new(*MasterServer::GOLDSRC_MASTER_SERVER)
servers = master.get_servers
random_server = servers[rand(servers.length)]
server = GoldSrcServer.new(*random_server)
```

**Controlling game servers using RCON**
`Executing the command status on a local Source server and displaying the output`
```rb
server_ip = IPAddr.new('127.0.0.1')
server = SourceServer.new(server_ip)
begin
  server.rcon_auth('passw0rd')
  puts server.rcon_exec('status')
rescue RCONNoAuthException
  warn 'Could not authenticate with the game server.'
end
```

**Getting information from the Steam Community**
`Getting the Steam Community profile of Valve's Adrian Finol and his TF2 achievements`
```rb
id = SteamId.new('demomenz')
stats = id.game_stats('tf2')
achievements = stats.achievements
```