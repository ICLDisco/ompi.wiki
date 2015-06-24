Notes for the v2.X series
=====

Estimated timeline
-----

* June '15 master branched to 2.0.0

Must-have Features for 2.0.0
-----

* Thread safety (MPI_THREAD_MULTIPLE) support
  - need to verify which BTLs are thread safe (via testing vs stating)
  - need more testing (non-blocking collectives, one-sided, MPI I/O, etc.)
  - need to document what is not thread safe
  - performance improvements when using MPI_THREAD_MULTIPLE (i.e., TEST/WAIT improvements) - may wait for a publication before committing
* [MPI-3.1 Compliance](https://svn.mpi-forum.org/trac/mpi-forum-web/report/2)
  - [Ticket #349](https://github.com/open-mpi/ompi/issues/349) (MPI_Aint_add) - 2.0.X candidate
  - [Ticket #369](https://github.com/open-mpi/ompi/issues/369) (same_disp_info key for MPI_Win_create) - 2.0.X candidate, maybe
  - [Ticket #273](https://github.com/open-mpi/ompi/issues/273) (non blocking coll I/O, non trivial). This is dependent on moving libnbc core out of libnbc component.
  - [Ticket #404](https://github.com/open-mpi/ompi/issues/404) (MPI_Aint_diff) - 2.0.X candidate
  - [Ticket #357](https://github.com/open-mpi/ompi/issues/357) (MPI_Initialized, MPI_Query_thread, MPI_Thread_is_main) always thread safe (probably just verify with a test to see this is true now for OMPI thread models)
* [MPI-3 Errata Items](https://svn.mpi-forum.org/trac/mpi-forum-web/report/2)
  - [Ticket #438](https://github.com/open-mpi/ompi/issues/438),  MPI_WIN_BASE attribute for shared memory windows
  - [Ticket #437](https://github.com/open-mpi/ompi/issues/437), [Ticket #434](https://github.com/open-mpi/ompi/issues/434), [Ticket #435](https://github.com/open-mpi/ompi/issues/435) - active target sync for shared memory  - need to check that OMPI is okay with this one?
  - [Ticket #428](https://github.com/open-mpi/ompi/issues/428) - non-profile-able mpi routines
  - [Ticket #419](https://github.com/open-mpi/ompi/issues/419) - neighborhood coll can’t handle non-symmetric general graphs, improve error checking
  - <del> [Ticket #424](https://github.com/open-mpi/ompi/issues/424) - check fortran9X/F08 interface for MPI_IMPROBE</del>
  - [Ticket #415](https://github.com/open-mpi/ompi/issues/415), [Ticket #345](https://github.com/open-mpi/ompi/issues/345), [Ticket #388](https://github.com/open-mpi/ompi/issues/388), [Ticket #390](https://github.com/open-mpi/ompi/issues/390) more fortran interface stuff
* Coverity cleanup (IN PROGRESS, down to ~260)
* Scalable startup work (smarter add_proc in the OB1 PML), needs more work
   - Sparse groups
   - <del> Additional PMIx features (issue [394](https://github.com/open-mpi/ompi/issues/394)) </del>
* <del>ROMIO refresh - need to be using a released ROMIO package (DONE)</del>
* Fix Java bindings garbage collection issues
* Hwloc 1.11 final
* CUDA extension (to add MPIX_CUDA_IS_AWESOME to `mpi.h`) and MPI_T Cvar for run-time query of whether CUDA is supported in this OMPI

Must-have Features for the 2.X Series
-----

* PMIx integration
* <del> pending PRs (Nathan's free list work) (DONE) </del>
* <del>Multi-rail performance in OB1?  What happened? WONT FIX</del>
* TCP latency went up.  What happened?  Maybe in 2.x series sometime... (IBM)
* <del>Support for thread-based asynchronous progress for BTLs (anyone working on this now?) </del>
* Improved story on out-of-the-box performance, particularly for collectives.  Ideally some kind of
  auto-tune type of mechanism. (otopo project)

Desirable-to-have Features for 2.X (vendor specific)
----

* <del>Rationalized configuration for Cray XE/XC (DONE)</del>
* switch to using libfabric MTL on Cray XC
* usNIC stuff
  * <del>conversion to libfabric (DONE)</del>
* <del>simplified verbs BTL for iWarp? (NOT GOING TO HAPPEN)</del>
* Mellanox features
* ...whatever else others add here...


Nice-to-have Features
-----

* OMPI commands (mpirun, orte_info, etc.): deprecate all single-dash options except for the sacrosanct ones (-np, etc.).  Print a stderr warning for all the deprecated options.
  * Note that MPI-3.1 8.8 `mpiexec` mentions: `-soft`, `-host`, `-arch`, `-wdir`, `-path`, `-file`
* Score-P integration (won't hit 2.0.0, but will get in 2.x)
* <del> libfabric support (Intel MTL, Cisco BTL, others) (DONE in 1.10) </del>
* Memkind support both for MPI_Alloc_mem and Open MPI internal
  * ***No current owner at Intel for Memkind***
* <del> Nathan Hjelmn's BTL 3.0 changes (DONE)</del>
* MPI-4 features (maybe as extensions?)
  - endpoints proposal
  - ULFM (as of June 2015, Ralph/George are coordinating so that ORTE can give ULFM what it needs)
  - MPI T extensions
* Add MPI 3 features to Java bindings
  * Some have been done; Howard/LANL is adding the rest

Features that are already in master
-----

* Switch to using OMPI I/O as default
* Switch to vader as default for shared memory BTL
* PSM2 MTL

Terminating support
-----
* <del>Cray XT legacy items (ESS alps component, etc.) (DONE - although new ess/alps for Cray XE/XC) </del>
* <del>MX BTL </del>
* What other BTLs to delete? SCIF?
* <del> Clean up README (DONE) </del>
* <del>Delete coll hierarch component</del>
* <del>coll ML disabled</del>
* <del>Delete VampirTrace interface</del>
* Deprecate mpif77/mpif90: print a stderr warning

Testing
-----

* What do we want to test?
  - More thread safety tests - non blocking collectives, etc.
  - <del> OMPI I/O tests, refresh from HDF group? (DONE) </del>


Stale code check - Opal
-----


|      |  Framework   |  Component     | include in 1.9 |  Org.  |
|---|---|---|:-:|:-:|
| opal | allocator    | basic          | yes | NVIDIA |
| opal | allocator    | bucket         | yes | NVIDIA |
| opal | backtrace    | execinfo       | yes  |   SNL |
| opal | backtrace    | none           | yes  |   SNL |
| opal | backtrace    | printstack     | yes  |   SNL |
| opal | btl          | openib         | yes  | Chelsio |
| opal | btl          | portals4       | yes  |   SNL |
| opal | btl          | scif           | yes |   LANL |
| opal | btl          | self           | yes  |  UTK |
| opal | btl          | sm             | yes  |  LANL |
| opal | btl          | smcuda         | yes  |  NVIDIA |
| opal | btl          | tcp            | yes  |  UTK |
| opal | btl          | template       | yes    |  community  |
| opal | btl          | ugni           | yes  |          LANL |
| opal | btl          | usnic          | yes  |        Cisco |
| opal | btl          | vader          | yes  |      LANL |
| opal | common       | cuda           | yes  |   NVIDIA |
| opal | common       | ofacm          | no |  nobody   |
| opal | common       | sm             | yes  | LANL |
| opal | common       | ugni           | yes  |   LANL |
| opal | common       | openib          | yes  | Mellanox/Chelsio |
| opal | compress     | bzip           | yes  |  IU? |
| opal | compress     | gzip           | yes  |  IU? |
| opal | crs          | blcr           | yes  |  UTK |
| opal | crs          | criu           |  yes   | Cisco |
| opal | crs          | dmtcp          |  ?   |  UTK |
| opal | crs          | none           | yes  |  UTK |
| opal | crs          | self           | yes  |  UTK |
| opal | event        | external       | yes  |  Cisco |
| opal | event        | libevent2021   | yes  |  Intel |
| opal | hwloc        | external       | yes  |   Cisco |
| opal | hwloc        | hwloc191       | yes  |  Intel |
| opal | if           | bsdx_ipv4      | yes  |  Intel |
| opal | if           | bsdx_ipv6      | yes  | Intel |
| opal | if           | linux_ipv6     | yes  | Intel |
| opal | if           | posix_ipv4     | yes  | Intel |
| opal | if           | solaris_ipv6   | no | Oracle |
| opal | if           | windows        | no(1) | HLRS |
| opal | installdirs  | config         | yes |  SNL |
| opal | installdirs  | env            | yes |  SNL |
| opal | installdirs  | windows        | ?   |  SNL? |
| opal | memchecker   | valgrind       | yes | HLRS? |
| opal | memory       | linux          | yes | Mellanox/Cisco |
| opal | memory       | malloc_solaris | no | Oracle |
| opal | mpool        | gpusm          | yes | NVIDIA |
| opal | mpool        | grdma          | yes |  LANL |
| opal | mpool        | rgpusm         | yes | NVIDIA |
| opal | mpool        | sm             | yes |  LANL |
| opal | mpool        | udreg          | yes |  LANL |
| opal | pstat        | linux          | yes |  Intel |
| opal | pstat        | test           | yes |  Intel |
| opal | rcache       | vma            | yes |   LANL |
| opal | shmem        | mmap           | yes |  Oracle/LANL |
| opal | shmem        | posix          | yes |   LANL |
| opal | shmem        | sysv           | yes |   LANL |
| opal | shmem        | windows        | no |   HLRS? |
| opal | timer        | aix            | ? |    IBM? |
| opal | timer        | altix          | no |    SNL? |
| opal | timer        | catamount      | no |     SNL |
| opal | timer        | darwin         | yes |     SNL |
| opal | timer        | linux          | yes |     SNL |
| opal | timer        | solaris        | no |   Oracle? |
| opal | timer        | windows        | no | HLRS? |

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
| ompi | coll         | hcoll          | no | Mellanox  |
| ompi | coll         | hierarch       | ? | UH |
| ompi | coll         | inter          | yes | UH |
| ompi | coll         | libnbc         | yes | community  |
| ompi | coll         | ml             | yes(1) | ?  |
| ompi | coll         | portals4       | yes | SNL |
| ompi | coll         | self           | yes | Cisco |
| ompi | coll         | sm             | yes | LANL |
| ompi | coll         | tuned          | yes | UTK |
| ompi | crcp         | bkmrk          | yes? | IU? |
| ompi | dpm          | orte           | yes | Intel |
| ompi | fbtl         | posix          | yes | UH |
| ompi | fbtl         | plfs           | yes | ? |
| ompi | fbtl         | pvfs2          | yes | UH |
| ompi | fcoll        | dynamic        | yes | UH |
| ompi | fcoll        | individual     | yes | UH |
| ompi | fcoll        | static         | yes | UH |
| ompi | fcoll        | two_phase      | yes | UH |
| ompi | fs           | lustre         | yes | UH |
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
| ompi | pml          | bfo            | yes | not maintained |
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
