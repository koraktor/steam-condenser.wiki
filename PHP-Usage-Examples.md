**Querying game servers**
`Querying a GoldSrc game server listening on IP 192.168.0.114 and port 27016`
```php5
$serverIp = new InetAddress("192.168.0.114");
$server = new GoldSrcServer($serverIp, 27016);
$server->initialize();
echo $server->getPlayers();
```

**Querying master servers**
`Querying the GoldSrc master server and getting a random GoldSrc server`
```php5
$master = new MasterServer(MasterServer::GOLDSRC_MASTER_SERVER);
$servers = $master->getServers();
$randomServer = $servers[array_rand($servers)];
$server = new GoldSrcServer(new InetAddress($randomServer[0],
  $randomServer[1]))
```

**Controlling game servers using RCON**
`Executing the command status on a local Source server and displaying the output`
```php5
$serverIp = new InetAddress('127.0.0.1');
$server = new SourceServer($serverIp);
try {
  $server->rconAuth('passw0rd');
  echo $server->rconExec('status');
}
catch(RCONNoAuthException $e) {
  trigger_error('Could not authenticate with the game server.',
    E_USER_ERROR);
}
```

**Getting information from the Steam Community**
`Getting the Steam Community profile of Valve's Adrian Finol and his TF2 achievements`
```php5
$id = new SteamId('demomenz');
$stats = $id->getGameStats('tf2');
$achievements = $stats->getAchievements();
```