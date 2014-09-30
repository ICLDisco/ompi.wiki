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
* relevant [[MPI-3 Errata Items|MPIConformance#MPI2.2]]
* relevant [[MPI-3.1 Compliance|MPIConformance#MPI3.0]]
* ROMIO refresh

Must Have Architecture Specific Features
-----

* Rationalized configuration for Cray XE/XC
* Scaling features, maintainability work for Cray uGNI BTL
* usNIC stuff: libusd, .. etc.
* ---whatever else others add here...

Nice to Have Features
-----

* cleanup of command line arguments for ompi commands (mpirun, orte_info, etc.): deprecate all single-dash options except for the sacrosanct ones (-np, etc.)
* support for MLNX DC protocol in ibverbs BTL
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

|      |  Framework   |  Component     | include in 1.9 |  status |  Responsible Organization  |
|---|---|---|---| --- | ---- |
| opal | allocator    | basic          | yes |    maintenance |      NVIDIA |
| opal | allocator    | bucket         | yes |    maintenance |      NVIDIA |
| opal | backtrace    | execinfo       | yes  |   maintenance |         SNL |
| opal | backtrace    | none           | yes  |   maintenance |         SNL |
| opal | backtrace    | printstack     | yes  |   maintenance |         SNL |
| opal | btl          | openib         | yes  |   maintenance |      Mellanox ? / LANL |
| opal | btl          | portals4       | yes  |   active      |         SNL |
| opal | btl          | scif           | yes? |   maintenance |         LANL |
| opal | btl          | self           | yes  |   maintenance |          UTK |
| opal | btl          | sm             | yes  |   maintenance |         LANL |
| opal | btl          | smcuda         | yes  |   active      |       NVIDIA |
| opal | btl          | tcp            | yes  |   active      |          UTK |
| opal | btl          | template       | ?    |   maintenance |           ?  |
| opal | btl          | ugni           | yes  |   active      |         LANL |
| opal | btl          | usnic          | yes  |   active      |        Cisco |
| opal | btl          | vader          | yes  |   active      |         LANL |
| opal | common       | cuda           | yes  |   active      |       NVIDIA |
| opal | common       | ofacm          | likely no | obsolete |          ?   |
| opal | common       | sm             | yes  |   maintenance |         LANL |
| opal | common       | ugni           | yes  |   active      |         LANL |
| opal | common       | verbs          | yes  |   maintenance |  Mellanox/LANL? |
| opal | compress     | bzip           | yes  |   maintenance |           IU? |
| opal | compress     | gzip           | yes  |   maintenance |           IU? |
| opal | crs          | blcr           | yes  |   inactive  ? |          UTK |
| opal | crs          | criu           |  ?   |   active?     |      Cisco, kind of |
| opal | crs          | dmtcp          |  ?   |       ?       | UTK |
| opal | crs          | none           | yes  |   inactive    |           UTK |
| opal | crs          | self           | yes  |   inactive    |  UTK |
| opal | event        | libevent2019   | yes  |   active      |  rhc |
| opal | hwloc        | external       | yes  |   maintenance |         Cisco |
| opal | hwloc        | hwloc172       | no   |   obsolete    |         Cisco |
| opal | hwloc        | hwloc191       | yes  |   maintenance |         Intel |
| opal | if           | bsdx_ipv4      | yes  |   maintenance |           rhc |
| opal | if           | bsdx_ipv6      | yes  |   maintenance |           rhc |
| opal | if           | linux_ipv6     | yes  |   maintenance |           rhc |
| opal | if           | posix_ipv4     | yes  |   maintenance |           rhc |
| opal | if           | solaris_ipv6   | ? | inactive | Oracle |
| opal | if           | windows        | ? (may need for cygwin) | inactive | HLRS |
| opal | installdirs  | config         | yes | maintenance |  SNL? |
| opal | installdirs  | env            | yes | maintenance |  SNL? |
| opal | installdirs  | windows        | ?   | ? |  SNL? |
| opal | memchecker   | valgrind       | yes | maintenance | HLRS? |
| opal | memory       | linux          | yes | active | Mellanox |
| opal | memory       | malloc_solaris | ? | inactive  | Oracle |
| opal | mpool        | gpusm          | yes | active | NVIDIA |
| opal | mpool        | grdma          | yes | maintenance |   LANL |
| opal | mpool        | rgpusm         | yes | active | NVIDIA |
| opal | mpool        | sm             | yes | maintenance |   LANL |
| opal | mpool        | udreg          | yes | active |   LANL |
| opal | pstat        | linux          | yes | maintenance |    rhc |
| opal | pstat        | test           | yes | maintenance |    rhc |
| opal | rcache       | vma            | yes | active |    LANL |
| opal | shmem        | mmap           | yes | maintenance |   Oracle/LANL |
| opal | shmem        | posix          | yes | maintenance |    LANL |
| opal | shmem        | sysv           | yes | maintenance |    LANL |
| opal | shmem        | windows        | ? | inactive |    HLRS? |
| opal | timer        | aix            | ? | inactive |     IBM? |
| opal | timer        | altix          | no | inactive |     SNL? |
| opal | timer        | catamount      | no | inactive |      SNL - this should go |
| opal | timer        | darwin         | yes | maintenance |     SNL |
| opal | timer        | linux          | yes | maintenance |     SNL |
| opal | timer        | solaris        | no | inactive |   Oracle? |
| opal | timer        | windows        | no | inactive | HLRS? |

Stale code check - ORTE
-----

|      |  Framework   |  Component     |  Responsible Organization  |
|---|---|---|---|
| orte | errmgr       | default_app    | rhc |
| orte | errmgr       | default_hnp    | rhc |
| orte | errmgr       | default_orted  | rhc |
| orte | errmgr       | default_tool   | rhc |
| orte | ess          | alps           | LANL |
| orte | ess          | env            | rhc |
| orte | ess          | hnp            | rhc |
| orte | ess          | lsf            | rhc |
| orte | ess          | pmi            | rhc |
| orte | ess          | singleton      | rhc |
| orte | ess          | slurm          | rhc |
| orte | ess          | tm             | rhc |
| orte | ess          | tool           | rhc |
| orte | filem        | raw            | ? |
| orte | grpcomm      | bad            | rhc |
| orte | grpcomm      | brks           | rhc |
| orte | grpcomm      | direct         | rhc |
| orte | grpcomm      | pmi            | rhc |
| orte | grpcomm      | rcd            | rhc |
| orte | iof          | hnp            | rhc |
| orte | iof          | mr_hnp         | rhc |
| orte | iof          | mr_orted       | rhc |
| orte | iof          | orted          | rhc |
| orte | iof          | tool           | rhc |
| orte | odls         | default        | rhc |
| orte | oob          | tcp            | rhc |
| orte | oob          | ud             | LANL |
| orte | plm          | alps           | rhc |
| orte | plm          | isolated       | rhc |
| orte | plm          | lsf            | IBM |
| orte | plm          | rsh            | rhc |
| orte | plm          | slurm          | rhc |
| orte | plm          | tm             | rhc |
| orte | ras          | alps           | rhc |
| orte | ras          | gridengine     | Oracle |
| orte | ras          | loadleveler    | IBM |
| orte | ras          | lsf            | IBM |
| orte | ras          | simulator      | rhc |
| orte | ras          | slurm          | rhc |
| orte | ras          | tm             | rhc |
| orte | rmaps        | lama           | ?  |
| orte | rmaps        | mindist        | ?  |
| orte | rmaps        | ppr            | rhc |
| orte | rmaps        | rank_file      | rhc |
| orte | rmaps        | resilient      | rhc |
| orte | rmaps        | round_robin    | rhc |
| orte | rmaps        | seq            | rhc |
| orte | rmaps        | staged         | rhc |
| orte | rml          | ftrm           | IU |
| orte | rml          | oob            | rhc |
| orte | routed       | binomial       | rhc |
| orte | routed       | debruijn       | LANL |
| orte | routed       | direct         | ? |
| orte | routed       | radix          | rhc |
| orte | snapc        | full           | IU |
| orte | sstore       | central        | IU |
| orte | sstore       | stage          | IU |
| orte | state        | app            | rhc |
| orte | state        | hnp            | rhc |
| orte | state        | orted          | rhc |
| orte | state        | staged_hnp     | ? |
| orte | state        | staged_orte    | ? |
| orte | state        | tool           | ? |

Stale code check - OMPI
-----

|      |  Framework   |  Component     |  Responsible Organization  |
|---|---|---|---|
| ompi | bml          | r2             | SNL |
| ompi | coll         | basic          | UH |
| ompi | coll         | cuda           | NVIDIA |
| ompi | coll         | demo           | removed from 1.7 |
| ompi | coll         | fca            | Mellanox |
| ompi | coll         | hcoll          | ?  |
| ompi | coll         | hierarch       | UH |
| ompi | coll         | inter          | UH |
| ompi | coll         | libnbc         | ?  |
| ompi | coll         | ml             | ?  |
| ompi | coll         | portals4       | SNL |
| ompi | coll         | self           | Cisco |
| ompi | coll         | sm             | LANL |
| ompi | coll         | tuned          | UTK |
| ompi | coll         | libnbc         | SNL |
| ompi | crcp         | bkmrk          | IU |
| ompi | dpm          | orte           | rhc |
| ompi | fbtl         | posix          | UH |
| ompi | fbtl         | plfs           | ? |
| ompi | fbtl         | pvfs2          | UH |
| ompi | fcoll        | dynamic        | UH |
| ompi | fcoll        | individual     | UH |
| ompi | fcoll        | static         | UH |
| ompi | fcoll        | two_phase      | UH |
| ompi | fs           | lustre         | UH |
| ompi | fs           | plfs           | ?  |
| ompi | fs           | pvfs2          | UH |
| ompi | fs           | ufs            | UH |
| ompi | io           | ompio          | UH |
| ompi | io           | romio          | Cisco |
| ompi | mtl          | mxm            | Mellanox |
| ompi | mtl          | portals4       | SNL |
| ompi | mtl          | psm            | SNL/Intel |
| ompi | op           | example        | Cisco (removed from 1.7) |
| ompi | op           | x86            | Cisco (removed from 1.7) |
| ompi | osc          | portals4       | SNL |
| ompi | osc          | rdma           | SNL |
| ompi | osc          | sm             | ? |
| ompi | pml          | bfo            | Oracle - should this be dropped |
| ompi | pml          | cm             | SNL |
| ompi | pml          | crcpw          | IU |
| ompi | pml          | example        | ?    |
| ompi | pml          | ob1            | LANL |
| ompi | pml          | v              | UTK |
| ompi | pubsub       | orte           | rhc |
| ompi | pubsub       | pmi            | rhc |
| ompi | sharedfp     | addproc        | UH |
| ompi | sharedfp     | individual     | UH |
| ompi | sharedfp     | lockedfile     | UH |
| ompi | sharedfp     | sm             | UH |
| ompi | vprotocol    | example        | UTK |
| ompi | vprotocol    | pessimist      | UTK |
