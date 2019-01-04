# Original Version
```
346a1f5bce725194

 Performance counter stats for './scanner2 ../llinput' (5 runs):

        4518840264      cycles                                                        ( +-  0.03% )
        9138228324      instructions              #    2.02  insn per cycle                                              ( +-  0.00% )
           1825637      L1-dcache-load-misses                                         ( +-  0.13% )
   <not supported>      LLC-load-misses                                             
          56554719      branch-misses                                                 ( +-  0.10% )

       1.404000479 seconds time elapsed                                          ( +-  0.23% )
```

# Step 0.5 - is_whitespace und is_lexchar als Makros definieren
[Commit 37544a5](https://github.com/atmaxinger/ep13/commit/37544a530f83318f4288e34954551d0e49487875) Auf der lokalen Maschine hat das eine Zeitersparnis von 0,1s gebracht, auf der g0 jedoch verlängerte es die Laufzeit um 0,16s.

```
346a1f5bce725194

 Performance counter stats for './scanner2 ../llinput' (5 runs):

        5096487555      cycles                                                        ( +-  0.02% )
       10298557635      instructions              #    2.02  insn per cycle                                              ( +-  0.00% )
           3942815      L1-dcache-load-misses                                         ( +-  0.25% )
   <not supported>      LLC-load-misses                                             
          58468519      branch-misses                                                 ( +-  0.13% )

       1.546460901 seconds time elapsed                                          ( +-  0.93% )
```