> Omitting `g_tw_lookahead`, `tw_rand_unif()`, and `codes_local_latency()`

Forward time: time to move message from local queue to remote queue
```
* router delay   
* injection delay   
* propagation delay   
```

Backward time: time to send credit from remote to local node and update local `vc_occupancy`
```
* credit delay (for the specific type of channel)
```