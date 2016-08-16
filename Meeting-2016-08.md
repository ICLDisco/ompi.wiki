# August 2016 Open MPI Developer's Meeting

# Logistics:
* Start: 9am, Tue Aug 16, 2016
* Finish: 1pm, Thu Aug 18, 2016
* Location: IBM facility, Dallas, TX
* Attendance fee: $50/person, see registration link below

# Location:
* [[Exactly the same setup as in February|Meeting-2016-02]]
   * [[IBM Dallas Innovation Center web site|https://www-304.ibm.com/partnerworld/wps/servlet/ContentHandler/isv_inv_tsp_iic_dallas_overview]]
   * [Google Maps](https://www.google.com/maps/place/1177+S+Belt+Line+Rd,+Coppell,+TX+75019/@32.9287846,-97.002822,13.42z/data=!4m2!3m1!1s0x864c296f709543e3:0x966c0fc04fc6fb79)
   * Street address: 1177 South Beltline Road, Coppell, Texas 75019 USA
   * Enter on the East entrance (closest to Beltline Road)
      * **Hollerith Room** - On left after you walk in.  (Now All 3 days, in the same room!)
      * Receptionist should have nametags for everyone.
      * Foreign Nationals welcome.
      * No need to escort visitors in this area.

# Attendees
Please both [[register at EventBrite|http://www.eventbrite.com/e/open-mpi-forum-tickets-26671629562]] ($50/person) and add your name to the wiki list below if you are coming to the meeting:  

1. Jeff Squyres, Cisco
1. Howard Pritchard, LANL
1. Geoffrey Paulsen, IBM
1. Ralph Castain, Intel
1. George Bosilca, UTK (17 and 18)
1. Josh Hursey, IBM
1. Edgar Gabriel, UHouston
1. Takahiro Kawashima, Fujitsu
1. Shinji Sumimoto, Fujitsu
1. Brian Barrett, Amazon Web Services
1. Nathan Hjelm, LANL
1. Sameh Sharkawi, IBM (17 and 18)
1. Mark Allen, IBM
1. Josh Ladd, Mellanox
1. ...please fill in your name here if you're going to attend...

# Topics
* Annual git committer audit
  * [[Google spreadsheet|https://docs.google.com/spreadsheets/d/1QNR0M46pwgauydTKPx5PqmQX30GFCq9dAkoUwQV_op8/edit]]
* Status of v2.0.1 release
  * Lots of PRs still... 😦 
* Plans for v2.1.0 release
  * Need community to contribute what they want in v2.1.0
  * Want to release by end of 2016 at the latest
* After v2.1.0 release, should we merge from master to the v2.x branch?
  * Only if there are no backwards compatibility issues (!)
  * This would allow us to close the divergence/gap from master to v2.x, but keep life in the v2.x series (which is attractive to some organizations)
  * Alternatively, we might want to fork and create a new 3.x branch.
* Present information about IBM Spectrum MPI, processes, etc.
   * May have PR's ready to discuss requested changes, but schedule is tight in July / August for us.
* MTT updates / future direction
* Migration to new cloud services update for website, database, etc.
  * DONE:
    * DNS:
      * All 6 domains transferred to Jeff's GoDaddy account
    * Web site:
      * Migrate www.open-mpi.org to HostGator
      * Install initial LetsEncrypt SSL certificates on www.open-mpi.oreg
      * Submit CSR to U Michigan for 3-year SSL certificates on www.open-mpi.org (thank you, U. Michigan!)
      * rsync web mirroring method shut down
    * Mailing lists:
      * Migrate mailman lists to NMC
      * Freeze old mailing list archives, add to ompi-www git
      * Add old mailing list archives to mail-archive.com
      * Setup new mails to archive to mail-archive.com
    * Email
      * Setup 2 email legacy addresses: rhc@ and jjhursey@
    * Infrastructure
      * Nightly snapshot tarballs being created on RHC's machine and SCPed to www.open-mpi.org
    * Github push notification emails (i.e., "gitdub")
      * Converted Ruby gitdub to PHP
      * Works for all repos... except ompi-www (due to memory constraints)
    * Contribution agreements
      * Stored in Google Drive under ompiteam@gmail.com (and shared to a few others)
  * Still to-do:
    * Spend time migrating Jenkins: IU -> Ralph's server
    * Spend time migrating MTT: IU -> Ralph's server
    * What do we want to do *after* Ralph's server for Jenkins and MTT?
      * MTT: new server / cherrypy
      * Jenkins: Java
    * Revamp / consolidate: ompi master:contrib/ -- there's currently 3 subdirs that should really be disambiguated and overlap removed.  Perhaps name subdirs by the DNS name where they reside / operate?
      * infrastructure
      * build server
      * nightly
    * Spend time documenting where everything is / how it is setup
    * Fix OMPI timeline page: https://www.open-mpi.org/software/ompi/versions/timeline.php
      * Gilles submitted a PR: https://github.com/open-mpi/ompi-www/pull/14
    * Possible umbrella non-profit organization
    * Update Open MPI contrib agreements
      * Possibly depending on whether we join an umbrella org
      * Probably should create a new contributions@ email address
* How to help alleviate "drowning in CI data" syndrome?
  * One example: https://github.com/open-mpi/ompi/pull/1801
  * One suggestion: should we actively market for testers in the community to help wrangle this stuff?
  * If Jenkins detects an error, can we get Jenkins to retry the tests without the PR changes, and then compare the results to see if the PR itself is introducing a new error?
  * How do we stabilize Jenkins to alleviate all these false positives?
* PMIx roadmap discussions
* Thread-safety design
  * Need some good multi-threaded performance tests (per Nathan and Artem discussion)
    * Do we need to write them ourselves?
  * Review/define the path forward
* Fujitsu status
  * Memory consumption evaluation
  * MTT status
  * PMIx status
* MCA support as a separate package?
  * Now that we have multiple projects (PMIx) and others using MCA plugins, does it make sense to create a separate repo/package for MCA itself? Integrating MCA into these projects was modestly painful (e.g., identifying what other infrastructure - such as argv.h/c - needs to be included) - perhaps a more packaged solution will make it simpler.
  * Need to "tag" the component libraries with their project name as library confusion is becoming more prevalent as OMPI begins to utilize MCA-based packages such as PMIx
* Plans for folding `ompi-release` Github repo back into `ompi` Github repo
  * https://github.com/open-mpi/ompi/issues/1512
* (Possibly) Remove atomics from `OBJ_RETAIN`/`OBJ_RELEASE` in the `THREAD_SINGLE` case.  
  * @nysal said he would look at this.
  * See https://github.com/open-mpi/ompi/issues/1902.
  * NTH: Already done. We did this in 1.8.x/1.10.x but never committed to updating master.
* Continue `--net` `mpirun` CLI option discussion from Feb 2016 meeting
  * Originally an IBM proposal.
  * Tied to issues of "I just want to use network X" user intent, without needing to educate users on the complexities of PML, MTL, BTL, COLL, ...etc.
  * We didn't come to any firm conclusions in August.
* MPI_Reduce_Local - move into coll framework.
* Revive btl/openib memalign hooks?
* Request completion callback and thread safety
* Discuss appropriate default settings for openib BTL
  * Email thread on performance conflicts between RMA/openib and SM/Vader
* Ralph offers to give presentation on "Flash Provisioning of Clusters", if folks are interested
* Cleanup of exposed internal symbols (see https://github.com/open-mpi/ompi/pull/1955)
* Performance Regression tracking
  - What do we want to track, and how are we going to do that.
  - https://github.com/open-mpi/ompi/issues/1831#issuecomment-229520276
  - https://github.com/open-mpi/mtt/issues/445
* Symbol versioning
  - Per request from Debian
* What to do about MPI_Info PR from IBM / MPI Forum gyrations about MPI_Info?