# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Geoff Paulsen
* Jeff Squyres
* Brad Benton
* Edgar Gabriel
* Howard
* Joshua Hursey
* Joshua Ladd
* Nathan Hjelm
* Ralph
* Sylvain Jeaugey
* Todd Kordenbrock


---
## Agenda
### Review 1.10
* Milestones: <https://github.com/open-mpi/ompi-release/milestones/v1.10.2>
* Need to verify that library versions are still correct.
* Cisco Weekend MTT tests didn't look good.
   * Build failure also.
   * usNIC unable to connect.  Maybe a cluster issue.
   * Autogen --force didn't bring to 1.10, should remove from Cisco MTT.
   * Ralph will try to replicate MPI_Abort.  Abort test itself.
   * 1.10 C Strided mutex lock issue.  Nathan not surprised if it might be a bug.  1 fail.  specific build config.
      * enable memchecker build could be affecting timing.  Nathan will take a look... should be simple.
   * Jeff will look at MTT things after call.
   * High CPU utilization on Async progress thread.  Ralph will take a look.  From -GE.
* After all of these issues are resolved / addressed can ship 1.10.2

### Review 2.0.x
* Wiki: <https://github.com/open-mpi/ompi/wiki/Releasev20>
* Blocker Issues: <https://github.com/open-mpi/ompi/issues?utf8=%E2%9C%93&q=is%3Aopen+milestone%3Av2.0.0+label%3Ablocker>
   * Nathan's progression decay function progress?
   * Did Mellanox's UCX Modex stuff get merged in?
* Milestones: <https://github.com/open-mpi/ompi-release/milestones/v2.0.0>
   * Last week discussed OMPI-IO + Luster slow on 2.0.0 (and master) branches. Discussed making ROMIO default for OMPI on Luster (only).
   * Last week discussed Group Comms weren't working for Comms of powers of 2. Nathan found massive memory issue.

### Review Master?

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
