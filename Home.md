Welcome to the ep13 wiki!


# g0

## 1. Original:

perf stat -e cycles -e instructions -e L1-dcache-load-misses -e LLC-load-misses -e branch-misses scanner /nfs/unsafe/httpd/ftp/pub/anton/lvas/effizienz-aufgabe13/llinput
```
346a1f5bce725194

 Performance counter stats for 'scanner /nfs/unsafe/httpd/ftp/pub/anton/lvas/effizienz-aufgabe13/llinput':

        4435705099      cycles                                                      
        6564638867      instructions              #    1.48  insn per cycle                                            
           1906366      L1-dcache-load-misses                                       
   <not supported>      LLC-load-misses                                             
          38905675      branch-misses                                               

       1.382290204 seconds time elapsed
```

## 2. flex --full
[Commit 1bbab28](https://github.com/atmaxinger/ep13/commit/1bbab28f310aefa9c7978030212e1c8f9f9f5ced)
Verwendung des Flag zur höchsten Optimierung.

Laufzeit: -34%

branch-misses: +6%

```
346a1f5bce725194

 Performance counter stats for './scanner1 /nfs/unsafe/httpd/ftp/pub/anton/lvas/effizienz-aufgabe13/llinput':

        2949612967      cycles                                                      
        3161623604      instructions              #    1.07  insn per cycle                                            
           2661836      L1-dcache-load-misses                                       
   <not supported>      LLC-load-misses                                             
          41367104      branch-misses                                               

       0.913950635 seconds time elapsed
```

## 3. Initialisierungsfunktion von YY_lex in main Methode verschoben
[Commit 4a219a4](https://github.com/atmaxinger/ep13/commit/4a219a4934b532c302323b75382c3189929c1d5e)
Reduziert branch-misses von 2. auf Level von 1.

Laufzeit: -3%

branch-misses: -9%

```
346a1f5bce725194

 Performance counter stats for './scanner1 /nfs/unsafe/httpd/ftp/pub/anton/lvas/effizienz-aufgabe13/llinput':

        2816702970      cycles                                                      
        3106841288      instructions              #    1.10  insn per cycle                                            
           2916784      L1-dcache-load-misses                                       
   <not supported>      LLC-load-misses                                             
          37309493      branch-misses                                               

       0.880321626 seconds time elapsed
``` 

## 4. Kompilieren mit -O3
[Commit a580c80](https://github.com/atmaxinger/ep13/commit/a580c80ff8431e131fdcaa3f91797de035f08377)

Laufzeit: -21%

branch-misses: -8%

```
346a1f5bce725194

 Performance counter stats for './scanner1 /nfs/unsafe/httpd/ftp/pub/anton/lvas/effizienz-aufgabe13/llinput' (5 runs):

        2121153471      cycles                                                        ( +-  0.47% )
        2686289966      instructions              #    1.27  insn per cycle                                              ( +-  0.00% )
           2923593      L1-dcache-load-misses                                         ( +-  0.51% )
   <not supported>      LLC-load-misses                                             
          34032998      branch-misses                                                 ( +-  0.81% )

       0.691527938 seconds time elapsed                                          ( +-  3.15% )
```


## 5. while mit do-while in yylex ersetzen
[Commit c89d4f1](https://github.com/atmaxinger/ep13/commit/c89d4f1c14833551fa44c88eda3007f49acdfeba)

Laufzeit: -7%

branch-misses: -1%

```
346a1f5bce725194

 Performance counter stats for './scanner1 /nfs/unsafe/httpd/ftp/pub/anton/lvas/effizienz-aufgabe13/llinput' (5 runs):

        2112783382      cycles                                                        ( +-  0.44% )
        2689254823      instructions              #    1.27  insn per cycle                                              ( +-  0.04% )
           2973402      L1-dcache-load-misses                                         ( +-  2.99% )
   <not supported>      LLC-load-misses                                             
          33669709      branch-misses                                                 ( +-  0.67% )

       0.647227327 seconds time elapsed                                          ( +-  0.47% )
```

## 6. Read from mmap instead of from file
[Commit cd2f55a](https://github.com/atmaxinger/ep13/commit/cd2f55a7fb8e2d063d1d9b16ee3585822195c763)

Laufzeit: -6%

branch-misses: -10%

```
346a1f5bce725194

 Performance counter stats for './scanner1 ../llinput' (5 runs):

        1972237155      cycles                                                        ( +-  0.02% )
        2641177238      instructions              #    1.34  insn per cycle                                              ( +-  0.00% )
           2123682      L1-dcache-load-misses                                         ( +-  0.39% )
   <not supported>      LLC-load-misses                                             
          30327394      branch-misses                                                 ( +-  0.03% )

       0.605874076 seconds time elapsed                                          ( +-  2.29% )
```

## 6. Reorder elements of the switch in yylex
[Commit]()

Laufzeit: -%

branch-misses: -%

```
346a1f5bce725194

 Performance counter stats for './scanner1 ../llinput' (5 runs):

        1972226619      cycles                                                        ( +-  0.02% )
        2641153283      instructions              #    1.34  insn per cycle                                              ( +-  0.00% )
           2125049      L1-dcache-load-misses                                         ( +-  0.60% )
   <not supported>      LLC-load-misses                                             
          30329089      branch-misses                                                 ( +-  0.06% )

       0.594117990 seconds time elapsed                                          ( +-  1.78% )
```