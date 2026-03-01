🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/1_Home) / User Guide / Main interface / Others / [Log Stream](https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---1_Main-interface---8_Others---11_Log-Stream)
***

The log_stream is a Redis stream that stores logs from the game server in sequential order on a transient basis (they are not persisted to the database and are cleared on service startup) to support pushing new logs to external tools through a websocket endpoint.

Parameters :  
- `stream_size` : The number of logs the stream will retain before discarding the oldest logs.
- `startup_since_mins` : The number of minutes of logs to request from the game service when the service starts up
- `refresh_frequency_sec` : The poll rate for asking for new logs from the game server
- `refresh_since_mins` : The number of minutes of logs to request from the game service each loop

See [Streaming Logs](https://github.com/MarechJ/hll_rcon_tool/wiki/6_Developer-Guides---6_Streaming-Logs) for a detailed description.

```json
{
  "enabled": false,
  "stream_size": 1000,
  "startup_since_mins": 2,
  "refresh_frequency_sec": 1,
  "refresh_since_mins": 2
}
```