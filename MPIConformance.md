
MPI Conformance
=====

MPI 2.2
-----

Open MPI is MPI-2.2 conformant as of v1.7.3.

MPI 3.0
-----

Open MPI is MPI-3.0 conformant as of v1.7.5.

Note: N/A means that the Forum ticket was for a text change with no impact on an implementation.

Completed:
  ||= Forum Ticket                                                =||= Ticket =||= Summary                                                         =||= Status  =||= Owner =||
  || [38](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/38)     ||  Completed || matched probe/receive                                             || Completed || Brian   ||
  || [109](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/109) ||  Completed || Nonblocking collective operations                                 || Completed (1.7.4) || hjelmn ||
  || [125](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/125) ||  Completed || Use of [] in output arrays                                        || Completed ||  rhc    ||
  || [126](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/126) ||  Completed || Consistent use of [] for input arrays                             || Completed (1.7.4) || hjelmn ||
  || [140](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/140) ||  Completed || Add const keyword to the C bindings                               || Completed (1.7.4) || hjelmn ||
  || [204](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/204) ||  Completed || Query minor/implementation specific versions                      || Completed ||         ||
  || [162](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/162) ||  Completed || MPI*CART*MAP with num_dims=0                                      || Completed ||         ||
  || [168](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/168) ||  Completed || Nonblocking communicator duplication                              || Completed (1.7.4) || hjelmn ||
  || [229](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/229) ||  Completed || New MPI-3 Fortran Support                                         || Completed (1.7.0) || jsquyres        ||
  || [256](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/256) ||  Completed || MPI*PROC*NULL behavior for MPI*PROBE and MPI*IPROBE               || Completed (1.7.0) ||         ||
  || [258](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/258) ||  Completed || Sparse collectives on process topologies                          || Completed (1.7.4) || hjelmn ||
  || [265](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/265) ||  Completed || Support for large counts using derived datatypes                  || Completed (1.7.3) ||         ||
  || [266](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/266) ||  Completed || MPIT Tool Interface                                               || Completed (1.7.2) ||         ||
  || [270](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/270) ||  Completed || Updated RMA Chapter                                               || Completed (1.7.5) || Nathan   ||
  || [271](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/271) ||  Completed || Functions to query MPI_Info object attached to windows and communicators  || Completed ||    ||
  || [274](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/274) ||  Completed || Matched probe language bindings                                   || Completed || Brian   ||
  || [284](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/284) ||  Completed || Allocate a shared memory window                                   || Completed (1.7.5) || Nathan   ||
  || [280](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/280) ||  Completed || Add a new datatype creation routine - MPI*TYPE*CREATE*HINDEXED*BLOCK || Completed ||         ||
  || [286](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/286) ||  Completed || Noncollective communicator creation                               || Completed (1.7.4) || hjelmn ||
  || [287](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/287) ||  Completed || MPI*COMM*SPLIT_TYPE functionality                                 || Completed || Brian   ||
  || [299](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/299) ||  Completed || Change displs argument in neighborhood w collectives to MPI_Aint  || Completed (1.7.4) || hjelmn ||
  || [309](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/309) ||  Completed || RMA - Clarify usage of status for request-based RMA operations    || Completed (1.7.5) || Nathan   ||
  || [313](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/313) ||  Completed || MPI*INIT & MPI*FINALIZE (and init info)                           || Completed ||         ||
  || [328](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/328) ||  Completed || fix MPI*PROC*NULL behavior for mprobe/improbe/mrecv/imrecv        || Completed ||         ||
  || [388](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/388) ||  Completed || Fortran: Remove BIND(C) from mpi_f08 bindings                           || Completed (1.7.4) || jsquyres ||
  || [390](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/390) ||  Completed || Fortran: Add new memory allocation interfaces                           || Completed (1.7.4) || jsquyres ||
  || [158](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/158) ||  N/A       || Clarification that MPI*CART*MAP and MPI*GRAPH*MAP are local calls || N/A       ||         ||
  || [182](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/182) ||  N/A       || Use of word 'legal'                                               || N/A       ||         ||
  || [185](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/185) ||  N/A       || Mention C++ typedef deprecations                                  || N/A       ||         ||
  || [187](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/187) ||  N/A       || Grouping MPI*AINT, MPI*OFFSET, MPI_COUNT as Multi-language types  || N/A       ||         ||
  || [192](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/192) ||  N/A       || C++ binding for Dist*graph*neighbors_count is badly broken        || No C++ bindings in 3.0 (this is 2.2 errata) ||         ||
  || [207](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/207) ||  N/A       || MPI*COMM*GET*NAME + MPI*GET*PROCESSOR*NAME                        || N/A       ||         ||
  || [215](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/215) ||  N/A       || Missing parenthesis                                               || N/A       ||         ||
  || [219](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/219) ||  N/A       || MPI*MAX*OBJECT*NAME and MPI*TYPE/WIN*GET*NAME                     || Looks ok in 1.7.x and trunk already ||         ||
  || [228](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/228) ||  N/A       || MPIR Specification                                                || Technically, not part of MPI-3, but it's done anyway :-) ||     ||
  || [254](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/254) ||  N/A       || Typo in description of MPI*GROUP*INCL                             || N/A       ||         ||
  || [255](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/255) ||  N/A       || Headline for MPI*GET*PROCESSOR_NAME                               || N/A       ||         ||
  || [262](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/262) ||  N/A       || Typos in pt2pt chapter                                            || N/A       ||         ||
  || [263](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/263) ||  N/A       || Wrong formula for the upper bound                                 || N/A       ||         ||
  || [272](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/272) ||  N/A       || Remove non-blocking collective C++ bindings                       || N/A       ||         ||
  || [278](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/278) ||  N/A       || Update examples to not use deprecated constructs                  || N/A       ||         ||
  || [279](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/279) ||  N/A       || Make C++ bindings optional                                        || N/A       ||         ||
  || [281](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/281) ||  N/A       || Remove C++ bindings                                               || N/A       ||         ||
  || [293](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/293) ||  N/A       || K&R style on 6.7.6                                                || N/A       ||         ||
  || [294](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/294) ||  N/A       || MPI_UNWEIGHTED should not be NULL                                 || N/A       ||         ||
  || [298](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/298) ||  N/A       || Adding clarification to MPI*WIN*LOCK_ALL                          || N/A       ||         ||
  || [300](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/300) ||  N/A       || Fix issue with definition of nonblocking in One Sided Chapter     || N/A       ||         ||
  || [303](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/303) ||  N/A       || Move MPI-1 deprecated functions to "Removed Interfaces"           || N/A       ||         ||
  || [305](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/305) ||  N/A       || Update MPI*INTERCOMM*CREATE to use collective tag space           || N/A       ||         ||
  || [308](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/308) ||  N/A       || RMA - Remove sentence on offset in datatypes                      || N/A       ||         ||
  || [312](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/312) ||  N/A       || Typo-correction in ALLTOALLV                                      || N/A       ||         ||
  || [317](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/317) ||  N/A       || correct error related to MPI*REQUEST*FREE                         || N/A       ||         ||
  || [321](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/321) ||  N/A       || MPI_WAIT/TEST language unclear about non-pt2pt requests           || N/A       ||         ||
  || [322](https://svn.mpi-forum.org/trac/mpi-forum-web/ticket/322) ||  N/A       || Attribute copy functions: FLAG values in Fortran                  || Completed ||         ||