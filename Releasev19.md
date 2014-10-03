Notes for the v1.9
=====

Timeline
-----

* Mid December (12/17/14) master branched to 1.9.0
* March (3/10/15) 1.9.0 feature complete
* June (6/8/15) release of 1.9.0 

Must Have Features
-----

* Thread safety (MPI_THREAD_MULTIPLE) support for important BTLs (TCP, SM, VADER?, IBVERBS)
* Support for thread-based asynchronous progress for BTLs
* Switch to using OMPI I/O as default
* Switch to vader as default for shared memory BTL (contingent on thread safety of vader, doesn't pass thread safety tests as of 9/22/14)
* PMIx features
* relevant [MPI-3 Errata Items](https://svn.mpi-forum.org/trac/mpi-forum-web/report/2)
  - 438,  MPI_WIN_BASE attribute for shared memory windows
  - 437,434,435 - active target sync for shared memory  - need to check that ompi is okay with this one?
  - 428 - non-profile-able mpi routines
  - 419 - neighborhood coll can’t handle non-symmetric general graphs, improve error checking
  - 424 - check fortran9X/F08 interface for MPI_IMPROBE
  - 415, 345, 388,3 90 more fortran interface stuff
* relevant [MPI-3.1 Compliance](https://svn.mpi-forum.org/trac/mpi-forum-web/report/2)
  - Ticket 349 (MPI_Aint_add) - 1.8.4 candidate
  - Ticket 369 (same_disp_info key for MPI_Win_create) - 1.8.4 candidate, maybe
  - Ticket 273 (non blocking coll I/O, non trivial).  Edgar says they have this functioning but it requires changes to libnbc.
  - Ticket 404 (MPI_Aint_diff) - 1.8.4 candidate
  - Ticket 357 (MPI_Initialized, MPI_Query_thread, MPI_Thread_is_main) always thread safe (probably just verify with a test to see this is true now for ompi thread models)
* ROMIO refresh - talked with Rob Latham about this.  He recommends going to ROMIO in MPICH 3.2.

Must Have Architecture Specific Features
-----

* Rationalized configuration for Cray XE/XC
* Scaling features, maintainability work for Cray uGNI BTL
* usNIC stuff: libusd, .. etc.
* ---whatever else others add here...

Nice to Have Features
-----

* cleanup of command line arguments for ompi commands (mpirun, orte_info, etc.): deprecate all single-dash options except for the sacrosanct ones (-np, etc.)
* libfabric support (at least an MTL)
* MPI 4 features
  - endpoints proposal
  - ULMF?

Terminating support
-----
* Cray XT legacy items (ESS alps component, etc.)
* MX
  - what other BTLs do delete?
* Clean up README, if we can't test it, don't say we support it
* Other code cleanup, e.g. coll hierarch component.

Testing
-----

* What do we want to test?
  - More threadsafety tests
  - OMPI I/O tests, refresh from HDF group?


Stale code check - Opal
-----

The *status* column indicates how active the component is: m == maintenance, i == inactive, a == active.

|      |  Framework   |  Component     | include in 1.9 |  status |  Org.  |
|---|---|---|:-:|:-:|:-:|
| opal | allocator    | basic          | yes |      m |    NVIDIA |
| opal | allocator    | bucket         | yes |    m |      NVIDIA |
| opal | backtrace    | execinfo       | yes  |   m |         SNL |
| opal | backtrace    | none           | yes  |   m |         SNL |
| opal | backtrace    | printstack     | yes  |   m |         SNL |
| opal | btl          | openib         | yes  |   m |      Mellanox/ LANL |
| opal | btl          | portals4       | yes  |   a      |         SNL |
| opal | btl          | scif           | yes |   m |         LANL |
| opal | btl          | self           | yes  |   m |          UTK |
| opal | btl          | sm             | yes  |   m|         LANL |
| opal | btl          | smcuda         | yes  |   a     |       NVIDIA |
| opal | btl          | tcp            | yes  |   a      |          UTK |
| opal | btl          | template       | ?    |   m |           ?  |
| opal | btl          | ugni           | yes  |   a     |         LANL |
| opal | btl          | usnic          | yes  |   a      |        Cisco |
| opal | btl          | vader          | yes  |   a      |         LANL |
| opal | common       | cuda           | yes  |   a      |       NVIDIA |
| opal | common       | ofacm          | no | o | nobody   |
| opal | common       | sm             | yes  |   m |         LANL |
| opal | common       | ugni           | yes  |   a      |         LANL |
| opal | common       | openib          | yes  |   m |  Mellanox/LANL |
| opal | compress     | bzip           | yes  |   m |           IU? |
| opal | compress     | gzip           | yes  |   m |           IU? |
| opal | crs          | blcr           | yes  |   i |          UTK |
| opal | crs          | criu           |  yes   |   a     |      Cisco |
| opal | crs          | dmtcp          |  ?   |       ?       | UTK |
| opal | crs          | none           | yes  |   i    |           UTK |
| opal | crs          | self           | yes  |   i    |  UTK |
| opal | event        | external       | yes  |   a | Cisco |
| opal | event        | libevent2021   | yes  |   a      | Intel |
| opal | hwloc        | external       | yes  |   m |         Cisco |
| opal | hwloc        | hwloc191       | yes  |   m |         Intel |
| opal | if           | bsdx_ipv4      | yes  |   m |         Intel |
| opal | if           | bsdx_ipv6      | yes  |   m |           Intel |
| opal | if           | linux_ipv6     | yes  |   m |           Intel |
| opal | if           | posix_ipv4     | yes  |   m |           Intel |
| opal | if           | solaris_ipv6   | no | i | Oracle |
| opal | if           | windows        | no(1) | i | HLRS |
| opal | installdirs  | config         | yes | m |  SNL |
| opal | installdirs  | env            | yes | m |  SNL |
| opal | installdirs  | windows        | ?   | ? |  SNL? |
| opal | memchecker   | valgrind       | yes | i |  HLRS? |
| opal | memory       | linux          | yes | a | Mellanox/Cisco |
| opal | memory       | malloc_solaris | no | i  | Oracle |
| opal | mpool        | gpusm          | yes | a | NVIDIA |
| opal | mpool        | grdma          | yes | m |   LANL |
| opal | mpool        | rgpusm         | yes | a | NVIDIA |
| opal | mpool        | sm             | yes | m |   LANL |
| opal | mpool        | udreg          | yes | a |   LANL |
| opal | pstat        | linux          | yes | m |   Intel |
| opal | pstat        | test           | yes | m |   Intel |
| opal | rcache       | vma            | yes | a |    LANL |
| opal | shmem        | mmap           | yes | m |   Oracle/LANL |
| opal | shmem        | posix          | yes | m |    LANL |
| opal | shmem        | sysv           | yes | m |    LANL |
| opal | shmem        | windows        | no | i |    HLRS? |
| opal | timer        | aix            | ? | i |     IBM? |
| opal | timer        | altix          | no | i |     SNL? |
| opal | timer        | catamount      | no | i |      SNL |
| opal | timer        | darwin         | yes | m |     SNL |
| opal | timer        | linux          | yes | m |     SNL |
| opal | timer        | solaris        | no | i |   Oracle? |
| opal | timer        | windows        | no | i | HLRS? |

Notes:
(1) - this component may be needed for cygwin?

Stale code check - ORTE
-----

|      |  Framework   |  Component     | Include in 1.9 |  Org  |
|---|---|---|:-:|:-:|:-:|
| orte | errmgr       | default_app    | yes| Intel |
| orte | errmgr       | default_hnp    | yes| Intel |
| orte | errmgr       | default_orted  | yes | Intel |
| orte | errmgr       | default_tool   | yes | Intel |
| orte | ess          | env            | yes | Intel |
| orte | ess          | hnp            | yes | Intel |
| orte | ess          | lsf            | yes | Intel |
| orte | ess          | pmi            | yes | Intel |
| orte | ess          | singleton      | yes | Intel |
| orte | ess          | slurm          | yes | Intel |
| orte | ess          | tm             | yes | Intel |
| orte | ess          | tool           | yes | Intel |
| orte | filem        | raw            | yes | Intel |
| orte | grpcomm      | brks           | yes | Intel |
| orte | grpcomm      | direct         | yes | Intel |
| orte | grpcomm      | rcd            | yes | Intel |
| orte | iof          | hnp            | yes |Intel |
| orte | iof          | mr_hnp         | yes | Intel |
| orte | iof          | mr_orted       | yes | Intel |
| orte | iof          | orted          | yes | Intel |
| orte | iof          | tool           | yes | Intel |
| orte | odls         | default        | yes | Intel |
| orte | oob          | tcp            | yes | Intel|
| orte | oob          | ud             | ? | LANL |
| orte | plm          | alps           | yes | LANL |
| orte | plm          | isolated       | yes | Intel |
| orte | plm          | lsf            | yes | Intel |
| orte | plm          | rsh            | yes | Intel |
| orte | plm          | slurm          | yes | Intel|
| orte | plm          | tm             | yes | Intel |
| orte | ras          | alps           | yes | LANL |
| orte | ras          | gridengine     | yes | Oracle? |
| orte | ras          | loadleveler    | ? | IBM? |
| orte | ras          | lsf            | yes | Intel |
| orte | ras          | simulator      | yes | Intel |
| orte | ras          | slurm          | yes | Intel |
| orte | ras          | tm             | yes | Intel |
| orte | rmaps        | lama           | ?  | ? |
| orte | rmaps        | mindist        | ?  | ? |
| orte | rmaps        | ppr            | yes | Intel |
| orte | rmaps        | rank_file      | yes | Intel |
| orte | rmaps        | resilient      | yes | Intel |
| orte | rmaps        | round_robin    | yes | Intel |
| orte | rmaps        | seq            | yes | Intel |
| orte | rmaps        | staged         | yes | Intel |
| orte | rml          | ftrm           | ? | IU? |
| orte | rml          | oob            | yes | Intel |
| orte | routed       | binomial       | yes | Intel |
| orte | routed       | debruijn       | yes(1)| LANL |
| orte | routed       | direct         | yes | Intel |
| orte | routed       | radix          | yes | Intel |
| orte | snapc        | full           | yes | IU? |
| orte | sstore       | central        | yes | IU? |
| orte | sstore       | stage          | yes | IU? |
| orte | state        | app            | yes | Intel |
| orte | state        | hnp            | yes | Intel |
| orte | state        | orted          | yes | Intel |
| orte | state        | staged_hnp     | yes | Intel |
| orte | state        | staged_orte    | yes | Intel |
| orte | state        | tool           | yes | Intel |

Notes (1) - de Bruijn doesn't work as of 10/3/14.

Stale code check - OMPI
-----

|      |  Framework   |  Component     |  Include in 1.9 | Org.  |
|---|---|---|:-:|:-:|
| ompi | bml          | r2             | yes | SNL |
| ompi | coll         | basic          | yes | UH |
| ompi | coll         | cuda           | yes | NVIDIA |
| ompi | coll         | demo           | ? | ? |
| ompi | coll         | fca            | yes | Mellanox |
| ompi | coll         | hcoll          | no | ?  |
| ompi | coll         | hierarch       | ? | UH |
| ompi | coll         | inter          | yes | UH |
| ompi | coll         | libnbc         | yes | ?  |
| ompi | coll         | ml             | yes(1) | ORNL?  |
| ompi | coll         | portals4       | yes | SNL |
| ompi | coll         | self           | yes | Cisco |
| ompi | coll         | sm             | yes | LANL |
| ompi | coll         | tuned          | yes | UTK |
| ompi | coll         | libnbc         | yes | SNL |
| ompi | crcp         | bkmrk          | yes? | IU? |
| ompi | dpm          | orte           | yes | Intel |
| ompi | fbtl         | posix          | yes | UH |
| ompi | fbtl         | plfs           | yes | ? |
| ompi | fbtl         | pvfs2          | yes | UH |
| ompi | fcoll        | dynamic        | yes | UH |
| ompi | fcoll        | individual     | yes | UH |
| ompi | fcoll        | static         | yes | UH |
| ompi | fcoll        | two_phase      | yes | UH |
| ompi | fs           | lustre         | UH |
| ompi | fs           | plfs           | yes | ?  |
| ompi | fs           | pvfs2          | yes | UH |
| ompi | fs           | ufs            | yes | UH |
| ompi | io           | ompio          | yes | UH |
| ompi | io           | romio          | yes(2) | LANL/Cisco |
| ompi | mtl          | mxm            | yes | Mellanox |
| ompi | mtl          | portals4       | yes | SNL |
| ompi | mtl          | psm            | yes | SNL/Intel |
| ompi | op           | example        | ? | Cisco |
| ompi | op           | x86            | yes | Cisco  |
| ompi | osc          | portals4       | yes | SNL |
| ompi | osc          | rdma           | yes | SNL |
| ompi | osc          | sm             | yes | ? |
| ompi | pml          | bfo            | no? | Oracle? |
| ompi | pml          | cm             | yes | SNL |
| ompi | pml          | crcpw          | ? | IU |
| ompi | pml          | example        | ? | ? |
| ompi | pml          | ob1            | yes | LANL |
| ompi | pml          | v              | yes | UTK |
| ompi | pubsub       | orte           | yes | Intel |
| ompi | pubsub       | pmi            | yes | Intel |
| ompi | sharedfp     | addproc        | yes | UH |
| ompi | sharedfp     | individual     | yes | UH |
| ompi | sharedfp     | lockedfile     | yes | UH |
| ompi | sharedfp     | sm             | yes | UH |
| ompi | vprotocol    | example        | yes | UTK |
| ompi | vprotocol    | pessimist      | yes | UTK |

notes
* (1)ml is very buggy and needs work
* (2)refreshing with MPICH 3.2