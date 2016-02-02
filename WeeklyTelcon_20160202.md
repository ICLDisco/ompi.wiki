# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Edgar Gabriel
* Geoffroy Vallee
* Geoffrey Paulsen
* Sylvain Jeaugey
* Howard
* Joshua Hursey
* Joshua Ladd
* Brad Benton
* Ralph Castain
* Todd Kordenbrock

---
## Agenda
### Review 1.10
* Milestones: <https://github.com/open-mpi/ompi-release/milestones/v1.10.3>
   * Unless someone needs someone faster, next cycle will probably be April.
   * [[Issue 1323|https://github.com/open-mpi/ompi/issues/1323]] - F08 bindings
      * Fixed by master [[F08 bindings commit|https://github.com/open-mpi/ompi/commit/704f14f91e881e40e898a737e6049928a59ab994]] - [[PR 937|https://github.com/open-mpi/ompi-release/pull/937]]
   * 1.10 C Strided mutex lock issue. (Nathan)?
   * MPI_Abort MTT - possibly perl, Ralph investigate other languages?

### Review 2.0.x
* Wiki: <https://github.com/open-mpi/ompi/wiki/Releasev20>
* Blocker Issues: <https://github.com/open-mpi/ompi/issues?utf8=%E2%9C%93&q=is%3Aopen+milestone%3Av2.0.0+label%3Ablocker>
   * https://github.com/open-mpi/ompi/issues/1215 - Ralph is unable to replicate.  Didn't see on Trinity and elsewhere at scale.  Found where the problem is, but trying to figure out why solution isn't working.
   * https://github.com/open-mpi/ompi/pull/1335: grpcomm errors
      * I'm about to submit an update; I think we're just in the Ralph-and-Jeff-are-iterating phase
   * https://github.com/open-mpi/ompi/issues/1252: bad perf caused by openib
      * Nathan and Geoff WebX today?
* [[PR 927|https://github.com/open-mpi/ompi-release/pull/927]] - need a Ralph review
   * (the X / test fail was due to github being down -- it's a false failure)
* [[Issue 1299|https://github.com/open-mpi/ompi/issues/1299]] - Nathan Hang osc pt2pt.
* [[PR 932|https://github.com/open-mpi/ompi-release/pull/932]] - need a Ralph review.
* [[PR 922|https://github.com/open-mpi/ompi-release/pull/922]] 
   * This feels like an enhancement, and is likely to be deferred to v2.1.0 (we're feature complete for v2.0.0)
* Milestones: <https://github.com/open-mpi/ompi-release/milestones/v2.0.0>
* Jeff filed a [[PR 936|https://github.com/open-mpi/ompi-release/pull/936]] for [[F08 bindings commit|https://github.com/open-mpi/ompi/commit/704f14f91e881e40e898a737e6049928a59ab994]]
* Do we need a PR against 2.0 for Orte OOB fix [[Issue 1301|https://github.com/open-mpi/ompi/issues/1301]]
   * Master commit: https://github.com/artpol84/ompi/commit/39bbfdda9cf257cb90fb2265471e2a4d2851dea8
* OMPIO default issues (Edgar)
   * Solaris wasn't building?
   * 
### Review Master?


### MTT status:
*

### Status Updates:
*

---
### Status Update Rotation
1. Mellanox, Sandia, Intel
1. LANL, Houston, HLRS, IBM
1. Cisco, ORNL, UTK, NVIDIA

---
### Back to 2016 [[WeeklyTelcon-2016]]
