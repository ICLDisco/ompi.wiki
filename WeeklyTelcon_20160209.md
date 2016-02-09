# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* 
* 
* 

---
## Agenda
### Review 1.10
* Milestones: <https://github.com/open-mpi/ompi-release/milestones/v1.10.3> - Targeting April, unless there is a need.
   * Nathan will look at 0 byte send issue.
   * dev list of SLURM issues already fixed in 1.10.2
   * verbs usNIC not build by default - wait for review by Howard.
   * Fortran 08 - Jeff will take a look at today.
   * SLES 12 - was a race condition fork/exec before SIGCHILD detection.  Fixed.
      * Long running jobs (Linpack) still having SIGCHILD issues.

### Review 2.0.x
* Wiki: <https://github.com/open-mpi/ompi/wiki/Releasev20>
* Blocker Issues: <https://github.com/open-mpi/ompi/issues?utf8=%E2%9C%93&q=is%3Aopen+milestone%3Av2.0.0+label%3Ablocker>
   * [[Issue 1215|https://github.com/open-mpi/ompi/issues/1215]] https://github.com/open-mpi/ompi/pull/1335: grpcomm errors
      * Ralph is unable to replicate.  Didn't see on Trinity and elsewhere at scale.  Found where the problem is, but trying to figure out why solution isn't working.  Ralph-and-Jeff-are-iterating phase.
   * https://github.com/open-mpi/ompi/issues/1252: bad perf caused by openib
      * Nathan and Geoff WebX today?
* [[PR 927|https://github.com/open-mpi/ompi-release/pull/927]] - need a Ralph review
   * (the X / test fail was due to github being down -- it's a false failure)
* [[Issue 1299|https://github.com/open-mpi/ompi/issues/1299]] - Nathan Hang osc pt2pt.
* Milestones: <https://github.com/open-mpi/ompi-release/milestones/v2.0.0>
* Mellanox would like new entrypoints in hcoll into 2.0

### Review Master / new RFCs:
* RFC to set the add_procs_cutoff to 32. [[PR1340|https://github.com/open-mpi/ompi/pull/1340]]
   *
* --host vs. --hostfile behavior [[PR1344|https://github.com/open-mpi/ompi/issues/1344]]
   *

### MTT status:
*

### Status Updates:
* LANL
* Houston
* HLRS
* IBM

---
### Status Update Rotation
1. LANL, Houston, HLRS, IBM
1. Cisco, ORNL, UTK, NVIDIA
1. Mellanox, Sandia, Intel

---
### Back to 2016 [[WeeklyTelcon-2016]]
