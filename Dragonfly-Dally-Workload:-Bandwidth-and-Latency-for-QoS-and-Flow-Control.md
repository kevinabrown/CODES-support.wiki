### Compile workload
```console
$ ls ./
kbarrays.h
model-net-synthetic-dragonfly-all.c

## Using CODES without SWM
$ mpicc -o model-net-synthetic-dragonfly-all model-net-synthetic-dragonfly-all.c -lcodes -lROSS -std=c99 -lm

## Or, using CODES with SWM
$ mpicc -o model-net-synthetic-dragonfly-all model-net-synthetic-dragonfly-all.c -labt -lswm -lcodes -lROSS -std=c99 -lm
```

### Run and view data
```console
$ ../model-net-synthetic-dragonfly-all --num_messages=5 --synch=1 --traffic=800 --lp-io-dir=riodir --lp-io-use-suffix=1 --payload_sz=16 --arrival_time=1  -- ../conf/dfd1k_min.conf &> single1-rval-800; tail single1-rval-800   
$ grep S_S single1-rval-800 | less
```