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

# Step 1 - Doppelte Überprüfung auf canAccessPmm im Falle eines Kommentars weglassen
[Commit 8c29b94](https://github.com/atmaxinger/ep13/commit/8c29b94) 

```
346a1f5bce725194

 Performance counter stats for './scanner2 ../llinput' (5 runs):

        4233252376      cycles                                                        ( +-  0.03% )
        9205797692      instructions              #    2.17  insn per cycle                                              ( +-  0.00% )
           3967071      L1-dcache-load-misses                                         ( +-  0.88% )
   <not supported>      LLC-load-misses                                             
          56507348      branch-misses                                                 ( +-  0.07% )

       1.306881027 seconds time elapsed                                          ( +-  0.60% )
```

# Step 2 - Ausstieg aus Schleife wenn Token und Keyword nicht übereinstimmen
[Commit 8415468](https://github.com/atmaxinger/ep13/commit/8415468) 

```
346a1f5bce725194

 Performance counter stats for './scanner2 ../llinput' (5 runs):

        3350024878      cycles                                                        ( +-  0.04% )
        5936929008      instructions              #    1.77  insn per cycle                                              ( +-  0.00% )
           3872134      L1-dcache-load-misses                                         ( +-  0.92% )
   <not supported>      LLC-load-misses                                             
          57261586      branch-misses                                                 ( +-  0.07% )

       1.041368889 seconds time elapsed                                          ( +-  0.90% )
```


# Step 3 - Verwendung einer TRIE Datenstruktur für Keywords
[Commit 1809251](https://github.com/atmaxinger/ep13/commit/1809251335a53fab60657cd1d207fdae9d0d6e1a) 

![Trie](https://upload.wikimedia.org/wikipedia/commons/e/e2/Trie.svg)

```346a1f5bce725194

 Performance counter stats for './scanner2 ../llinput' (5 runs):

        3008719066      cycles                                                        ( +-  0.09% )
        4794510048      instructions              #    1.59  insn per cycle                                              ( +-  0.00% )
           4890346      L1-dcache-load-misses                                         ( +-  0.26% )
   <not supported>      LLC-load-misses                                             
          58776930      branch-misses                                                 ( +-  0.11% )

       0.909252600 seconds time elapsed                                          ( +-  1.30% )

```

# Step 4 - Verwendung einer TRIE Datenstruktur für Keywords
[Commit 1809251](https://github.com/atmaxinger/ep13/commit/1809251335a53fab60657cd1d207fdae9d0d6e1a) 


```
346a1f5bce725194

 Performance counter stats for './scanner2 ../llinput' (5 runs):

        2744485712      cycles                                                        ( +-  0.02% )
        4418862568      instructions              #    1.61  insn per cycle                                              ( +-  0.00% )
           5073026      L1-dcache-load-misses                                         ( +-  0.67% )
   <not supported>      LLC-load-misses                                             
          51944242      branch-misses                                                 ( +-  0.04% )

       0.840814880 seconds time elapsed                                          ( +-  1.67% )
```