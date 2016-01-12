# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Brad Benton
* Edgar Gabriel
* Geoffroy Vallee
* George
* Howard
* Josh Hursey
* Nathan Hjelm

---
## Minutes
### Review 1.10
* Milestones: <https://github.com/open-mpi/ompi-release/milestones/v1.10.2>
   * mpirun hangs on ONLY SLES 12.  Minimum 40 procs/node. at very end of mpirun.  Only seeing it in certain cases.  Not sure what's going on.
   * Is mpirun not exiting because ORTED not exiting?  Nathan saw this on 2.0
   * wait for Paul Hardgrove.
   * No objections for Ralph shipping 1.10.2 
  
### Review 2.0.x
* Wiki: <https://github.com/open-mpi/ompi/wiki/Releasev20>

* Blocker Issues: <https://github.com/open-mpi/ompi/issues?utf8=%E2%9C%93&q=is%3Aopen+milestone%3Av2.0.0+label%3Ablocker>
   * Group Comms weren't working for Comms of powers of 2.  Nathan found massive memory issue.
   * openib - sounds like we have a localized fix in the works.  Nathan.
      * Nathan's been delayed until later this week.  Could get done by middle of next week.
      * openib btl specific could be made to only progress if there is a send/recv message posted.
         * _______ progress also progresses connections.
         * ugeniee progress - could only check for data grams every (only 200ns hit).
      * Prefer to stick with nathan's original decay function without modifying openib.

* Milestones: <https://github.com/open-mpi/ompi-release/milestones/v2.0.0>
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