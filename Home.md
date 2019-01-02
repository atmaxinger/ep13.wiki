Welcome to the ep13 wiki!


# g0

Original:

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

Use highest optimization for speed of flex

flex --full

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
