# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Brad Benton
* Geoffroy Vallee
* Howard
* Josh Hursey
* Joshua Ladd
* Nathan Hjelm
* Ralph
* Ryan Grant
* Todd Kordenbrock
* Geoff Paulsen

---
## Agenda
### Review 1.10
* Milestones: <https://github.com/open-mpi/ompi-release/milestones/v1.10.3>
* 1.10.3 in April - collecting some smaller fixes accumulating in the branch.
* waiting for discussion on one PR out there.



### Review 2.0.x
* Wiki: <https://github.com/open-mpi/ompi/wiki/Releasev20>
* Blocker Issues: <https://github.com/open-mpi/ompi/issues?utf8=%E2%9C%93&q=is%3Aopen+milestone%3Av2.0.0+label%3Ablocker>
   * [Issue 1505](https://github.com/open-mpi/ompi/issues/1505) - for v2.x merge - need PR on 2.0!
      * TCP BTL THREAD_MULTIPLE deadlock
         * Resolution: Bugfixing goodness.
      * New non-default feature: TCP async progress only in active if requested via requested via MCA param.
   * [PR 1495](https://github.com/open-mpi/ompi/pull/1495) - Need status update.
   * -host merged to master - [PR 1353](https://github.com/open-mpi/ompi/pull/1353)
      * try to get into v2.0.0?
   * Failures in MTT - prob because USOCK component came in, and missing some commit, and causing failures on Master.
* Milestones: <https://github.com/open-mpi/ompi-release/milestones/v2.0.0>
   * 
* OMPI Release Open Pull Requests: <https://github.com/open-mpi/ompi-release/pulls>


### Review Master?
* Master tests are failing.
* Josh question on [PR1482](https://github.com/open-mpi/ompi/pull/1482).
   * legitimate concerns on mechanism.
   * Users confused why self

### MTT status:
* 


### Status Updates:
1. Cisco
1. ORNL
1. UTK
1. NVIDIA

---
### Status Update Rotation
1. Cisco, ORNL, UTK, NVIDIA
1. Mellanox, Sandia, Intel
1. LANL, Houston, IBM

---
### Back to 2016 [[WeeklyTelcon-2016]]