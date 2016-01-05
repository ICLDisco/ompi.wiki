# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Jeff Squyres
* Brad Benton
* Edgar Gabriel
* Geoffrey Vallee
* Geoff Paulsen
* Nathan Hjelm
* Sylvain Jeaugey
* Todd Kordenbrock
* Ralph C.

---
## Agenda
### Review 1.10
* Milestones: <https://github.com/open-mpi/ompi-release/milestones/v1.10.2>
* Looks good in MTT world.
   * Jeff's cluster had some timeouts on 10.10 network (no route to house), maybe cluster config.  Ignore for now.  Weird that no route should FAIL, not timeout.  TCP BTL.  Maybe multirail issue.  inf. loop rather than fail. 
   * Don't block 1.10 release since probably not common use case.
* Paul found some issues.
* NAG fortran support configuree isn't right.
   * NOT a regression (in 1.8).  Do we care if this is a blocker?
* mpirun is hanging after good run.  Only in SLES.  Also Cray (uses SLES).
   * proc is defunct / zombied.
   * IO Forwarding file descriptors may not be getting HANGUP.
   * Not a Regression, 1.10, 2.0, master.  ORTED in event library.  Pretty serious, but hoping it's just SLES issue.
      * Set state machine verbosity to 5.
      * Nathan will look at SLES 11 and SLES 12  (Different kernels even, very different)
      * Try to find if it's sigchild or file descriptor 
   * Hold 1.10.2 release until Nathan runs tests today.


### Review 2.0.x
* Wiki: <https://github.com/open-mpi/ompi/wiki/Releasev20>
* Blocker Issues: <https://github.com/open-mpi/ompi/issues?utf8=%E2%9C%93&q=is%3Aopen+milestone%3Av2.0.0+label%3Ablocker>
   *
* Milestones: <https://github.com/open-mpi/ompi-release/milestones/v2.0.0>
   *

### Review Master
* [Discuss OpenIB Progression - Issue 1252](https://github.com/open-mpi/ompi/issues/1252)

### General Discussion
* Debian/Ubuntu package support
* NAG Fortran support

### MTT status:
*

### Status Updates:
*

---
### Status Update Rotation
1. Cisco, ORNL, UTK, NVIDIA
1. Mellanox, Sandia, Intel
1. LANL, Houston, HLRS, IBM

---
### Back to 2015 [[WeeklyTelcon-2015]]
