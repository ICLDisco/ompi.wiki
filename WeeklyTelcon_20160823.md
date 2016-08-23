# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
   * Geoff Paulsen
   * Artem Polyakov
   * Jeff Squyres
   * Brian
   * Edgar Gabriel
   * george
   * Geoffroy Vallee
   * Howard
   * Josh Hursey
   * Ralph
   * Slyvain Jeaugey
   * Todd Kordenbrock

---
## Agenda
### Review 1.10
* [[Milestones|https://github.com/open-mpi/ompi-release/milestones/v1.10.3]]
* 1.10.4
  - A few PRs to pull in.  want folks to focus on 2.0.  Once 2.0.1 is out, might begin work on 1.10.4.
  - Ralph may need a 1.10.4.
      - Cisco 1.10.4 has a bunch of failures on MTT, Jeff needs to know if there is an issue.
      - Driver:  Didn't have the sync component in the collectives.  This is causing problems for several customers.  Trying to bump them to 2.x, but might not be possible.
      - What problem does the sync component in collectives solve?  If applications in tight loop call non-blocking collectives, and one process starts to fall behind (typically extra work).  We don't have flow control for that.
      - nathan has an idea, if unexpected msg queue (per rank) gets big, send message to other side, to use sync send on next message.
          - This can deadlock if messages come in, in a bad message. (in non-blocking send)
      - Do have an ACK protocol for long and sync messages.  Ack is piggibacked for rondevue.
      - Portals MTL has something, since it has a small unexpected msg.
      - MPI standard is not clear what to do on sender side for non-blocking sends if running out of messages.
      - Hard to do scalably, reliably, and fast.
      - Should take this offline to wiki or email or something.
          - George will describe deadlock path.
      - coll_sync is the temporary solution?
          - George, either we force it all the time for everybody, or we ask people to activate by hand.
             - OR they could change the size of the eagar, and get almost the same effect.
          - Can't set eager below match size.
          - coll_sync is a good bandaid.
          - coll_sync was in up to 1.6 series, but it disappeared, and they want / need it.
      - Is coll_sync on FAQ?  - yes, think so.
      - May need coll_sync in 2.0.2 also.

### Review 2.0.x
* [[Wiki|https://github.com/open-mpi/ompi/wiki/Releasev20]]
* [[2.0.1 PRs that are reviewed and approved|https://github.com/open-mpi/ompi-release/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aopen%20milestone%3Av2.0.1%20label%3Areviewed%20label%3Arm-approved]]
* [[Blocker Issues|https://github.com/open-mpi/ompi/issues?utf8=%E2%9C%93&q=is%3Aopen+milestone%3Av2.0.1+label%3Ablocker]]
* [[Milestones|https://github.com/open-mpi/ompi-release/milestones/v2.0.1]]
* Paul Hargrove uncovered 3 things.
   - Need to update PMIx anyway, due to solaris issue.
   - Can drop OSX v10.6 - 10.10 is list of systems tested.  10.6 can't even be run in VM.
   - Should change test list to OSX v10.8 - 10.11. (10.12 still in beta)
   - dlopen crash, possibly specific to XLC in Patcher.
       - Nathan may not have got the XL piece correct.
       - Don't actually refer to the translation table.
   - Oracle Studio lightly tested.
* PR1333
* A bunch of 2.0.1 PRs, that are outstanding, but not reviewed yet!
   * Need Reviews.  "Jeff and Howard aren't going to wait".
   * With exception of the performance issue, Freezing TODAY! and will release 2.0.1 the Next Tuesday.
* 2.0.1 issues:
   * Performance issues on devel list ([[Issue 1943???|https://github.com/open-mpi/ompi/issues/1943]])
      * Howard said Nathan said he had a fix, but didn't see it yesterday.
         * Issue is adding all RDMA end points, for use by one-sided, but OB1 will try to stripe across ALL RDMA endpoints (slowing things down).
         * Nathan working on patch, but it's crashing for Fujitsu.  On some systems Open IB is terrible for on-node.   CMA or XPM you never want to use openib BTL for on-node.
      * Nathan should have something for this today.  Working on Fujitsu system.
      * disqualifying OpenIB component, but not falling back to Send/eciv.
      * PML_OB1_ALL_RDMA - if this is true, will use all RDMA, but defaults to false (same as 1.10, ignores BTLs in the RDMA list, but not on EAGER list) for send/recv.
   * Two blocker issues:
      * Petsc MPI_Req_free - listed as a blocker.
         * Need a reproducer.  Something is doing an Obj_release on a datatype.
         * Nathan can look until thursday.  
         * Looks like we're stuck.
         * Nathan is hitting this in OSC pt2pt.
         * Design Flaw: Use the request callback to call start, which calls request callback which calls start.
            * instead put it on a list, put it in progress loop, process list.
      * Disable Atomics during thread single path (20-30% message rate cost)
         * just needs to be closed.  If datatype or communicator are intrinsic, don't use atomics.
            * IBM was going to do this, but probably a 2.0.2.
   * Need Reviews: 6 of 15 need to be reviewed.
      * Nathan on one (waiting for howard for fix for this).
      * Ryan has 3.  Jeff has a few.
   * Would like PMIx 1.1.5 in OMPI 2.0.1 - 
      * Created issue 1930 on Master
      * Howard would like to see the impact of NOT merging in PMIX 1.1.5.
         * Ralph - SLURM support for 2.0 would be broken without this.
         * Ralph - Some other reason to do this upgrade.  Requested because of a problem.
      * Artem would need to review.
   * OpenSHMEM in 2.0 is DOA??? From last week.
      * is this still an issue? https://www.mail-archive.com/users@lists.open-mpi.org/msg00052.html
         * this has been fixed already in 2.0.1
   * Howard mentioned, Would like to add a performance regression test, especially for OB1, perf.
   * Old Issue 194, non-uniform BTL usage.
      * There is a performance regression test in MTT.   Today we output a number and no one manages.  
      * Want some historical knowledge.  Ralph will take as an action to put into Python client.
* 2.1.0 : No date at the moment.
   * Mellanox needs PMIx 2.0 in 2.1.0
   * PMIx will relase a 2.0 that just has shared memory data as an addition, 
        * but doesn't have everything else they were targeting for 2.0.0.  
        * This should come out Early September.
        * This is the piece that Mellanox and IBM are interested in.
   * Put items requested on the wiki (e.g., PMIx direct modex, OpenSHMEM, stability improvements)
    - What do people want to see for 2.1.0?
    - Finalize the list in Dallas meeting
    - Hopefully target Sept./Oct. release, not Super Computing Goal.
   * 
### Review Master MTT testing (https://mtt.open-mpi.org/)
* May not have been updated to go to the lists.  Haven't seen this in a while.
   * Josh can update MTT new email list names.
   * Ick!  lots and lots of failures.  A bunch from Cisco, because upgrade to RH7.  Maybe driver issues.
   * over 1200 failures on Master on PowerPC.
   * IBM running both MTT and Jenkins.  but wanted to run with XL compiler.  Nysal has a patch.
      * only 42 tests ran on master.
      * ppc64 with XL compiler segv in OB1_send.
      * on 2.x Josh playing with configuration.  Hoping to ramp this up, but starting slowly.

### MTT Dev status:
* Meet every week, a lot of progress has been made.
* Python client is ready to go for non-combinitorial runs.  (Howard's intern working on combinitorial)
   * Standard list of tests should work.  Ralph is testing today.  Intel can run against their version of MTT database.
   * Should be done in next month.  
   * Ralph is adding provisioning plugin.


### Website migration
* Most of it's migrated now.
   * Jeff switched over the GITHUB webhooks now going through hostgator.
   * Onlything left to migrate now are: MTT and Jenkin's master.
   * Brian has gotten the permission to host MTT and Jenkin's master, if community would like.  Discuss at face2face.

### Open MPI Developer's Meeting
* [August 2016](https://github.com/open-mpi/ompi/wiki/Meeting-2016-08)
* If you are coming then make sure to register for the event, and put name on wiki
* Facilities are the same as last year, (but possible different room the first day)


* Assessment of the refactoring request handling
  - Artem provided summary of results
  - 1.10 vs. master
  - We need to run the benchmark more broadly, and some deeper analysis on the results.
  - Action items
    1. Arm to provide a 2.0 version of the benchmark for the community
    1. Artem to setup a wiki page with details on how to run, as a place to coordinate results
    1. Folks please run the benchmarks
    1. **Make sure this item stays on the agenda until resolved**
    1. Wiki is here: https://github.com/open-mpi/ompi/wiki/Request-refactoring-test

### Status Updates: (_skipped this week_)
1. LANL
1. Houston
1. IBM

---
### Status Update Rotation
1. LANL, Houston, IBM
1. Cisco, ORNL, UTK, NVIDIA
1. Mellanox, Sandia, Intel

---
### Back to 2016 [[WeeklyTelcon-2016]]