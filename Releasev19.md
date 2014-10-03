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

The *status* column indicates how active the component is: m == maintenance, i == inactive, a == active.

|      |  Framework   |  Component     | include in 1.9 |  status |  Organization  |
|---|---|---|---|:-:|:-:|
| opal | allocator    | basic          | yes |      m |    NVIDIA |
| opal | allocator    | bucket         | yes |    m |      NVIDIA |
| opal | backtrace    | execinfo       | yes  |   m |         SNL |
| opal | backtrace    | none           | yes  |   m |         SNL |
| opal | backtrace    | printstack     | yes  |   m |         SNL |
| opal | btl          | openib         | yes  |   m |      Mellanox ? / LANL |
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
| opal | common       | ofacm          | no | o |          nb   |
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
| opal | event        | libevent2019   | yes  |   a      | Intel |
| opal | hwloc        | external       | yes  |   ma |         Cisco |
| opal | hwloc        | hwloc172       | no   |   o    |         Cisco |
| opal | hwloc        | hwloc191       | yes  |   m |         Intel |
| opal | if           | bsdx_ipv4      | yes  |   m |         Intel |
| opal | if           | bsdx_ipv6      | yes  |   m |           Intel |
| opal | if           | linux_ipv6     | yes  |   m |           Intel |
| opal | if           | posix_ipv4     | yes  |   m |           Intel |
| opal | if           | solaris_ipv6   | no | i | Oracle |
| opal | if           | windows        | ? (may need for cygwin) | i | HLRS |
| opal | installdirs  | config         | yes | m |  SNL |
| opal | installdirs  | env            | yes | m |  SNL |
| opal | installdirs  | windows        | ?   | ? |  SNL? |
| opal | memchecker   | valgrind       | yes | i |  HLRS? |
| opal | memory       | linux          | yes | a | Mellanox |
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
