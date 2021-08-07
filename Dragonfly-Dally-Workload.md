## Measuring Bandwidth and Latency for QoS and Flow Control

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

### Traffic Patterns
```c
enum TRAFFIC
{
    UNIFORM = 1, /* sends message to a randomly selected node */
    RAND_PERM = 2,
    NEAREST_GROUP = 3, /* sends message to the node connected to the neighboring router */
    NEAREST_GROUP2 = 30, /* sends message to the node connected to the neighboring router */
    NEAREST_NEIGHBOR = 4, /* sends message to the next node (potentially connected to the same router) */
    RANDOM_OTHER_GROUP = 5,
    COLLECTIVE = 10,       /* Have an all to all between select nodes */
    SINGLE_SAME_ROUTER = 800,       /* Single src-dst on same router */
    SINGLE_NEXT_ROUTER = 801,       /* Single src-dst on different routers in the same group */
    SINGLE_NEXT_GROUP = 802,        /* Single src-dst in different groups */
    QOS_NEXT_ROUTER = 900,        /* QoS test mini-workload */
    QOS_NEXT_GROUP_PER_ROUTER = 901,        /* QoS multiple traffic in <=4 classes sending from group 0 -> 1. CN sharing switch send the same data. */
};
```