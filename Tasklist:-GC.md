gms, the default generational collector is stable and bug-free, but not the fastest.

## Current TODO Items

Fix ms, ms2 and inf for strings. See the `t/stress/gc.t` tests.

## Wishlist Items and Proposals

### Copying/Compacting GC

Parrot might like to have a copying/compacting GC at some point. See https://github.com/parrot/parrot/issues/632 for background information.

### Ordered Destruction

I.e. separate .destroy from .finalize VTABLE entries
See https://github.com/parrot/parrot/issues/625 for more details.

### Sweep-Free GC

https://github.com/parrot/parrot/issues/686
http://trac.parrot.org/parrot/wiki/GCSweepFreeImplementation

### Real-Time GC for embedded and real-time systems

Parrot works on RTEMS. For a real-time system the GC needs to be incremental. 
Stop after it's allowed timeframe, save it's state and resume from there with
the next GC cycle.

Other links:
http://leto.net/dukeleto.pl/2009/11/realtime-embedded-parrots.html
http://developers.sun.com/learning/javaoneonline/2007/pdf/TS-2901.pdf
http://www.computer.org/portal/web/csdl/doi/10.1109/ISORC.2005.45
http://www.research.ibm.com/people/d/dfb/papers/Bacon03Realtime.pdf
http://www.cs.wustl.edu/~mdeters/doc/slides/rtgc-history.pdf
Any changes to the GC API should take into account that a realtime GC algorithm should be possible.

See https://github.com/parrot/parrot/issues/377 for more details.