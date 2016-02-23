* Vender/Distributions should ALL use --with-ident-string.
   - Went around the room and asked each vendor to do this if they are not.
   - Change the code in git to be "Unknown distribution", and then at release time change it to "Open MPI Community"
      - ACTION: Jeff Squyres

* Do we really need --enable-mpi-thread-multiple any more?
   - only 40 nano-seconds ping-pong 0 byte shared memory.
   - not many thread mulitple tests - handful of old sun thread mulitple tests.
   - MUCH discussion about.
   - ISSUE - OPAL layer might want to take advantage of threading, but can't if MPI layer doesn't support.
      - Can it be seperated?  OPAL used libevent, because couldn't use OPAL threads.
   - ACTION: Nathan will create Pull Request so we can investigate - this will make this config option useless.
   - How many checks on lock?  Request, Comm, free list, ____, probably a dozen times?

* Git etiquette: GIT-ism  Please have first line of GIT commit messages be:
` <area>: <= 50 characters of commit.`

* Ralph - Suggests splitting up OPAL and ORTE and OMPI configure.ac stuff.
   - whenever someone touches these, Still some places refering to ompi in the opal layer.
   - Do we want to split these up, so that this is cleaner?  Or continue where it's all mushed?
   - Generally sounds good.  Resource issue, but we could do this gradually.

* Discussion about configure - users not configuring what they think they have. 
   - ompi_info - print out what was configured.  ompi_info (-a doesn't print blurb).
   - ACTION: fix ompi_info -a to print out components.
   - TWO OPTIONS:
      * Summary blurb to end of configure and ompi_info to print frameworks: and list of components.
      * ACTION: Nathan will create a summary list of 
      * SLURM -YES (maybe param)
      * TCP BTL - YES ...
   - ACTION: Geoff - come up with a script to grep through m4 files, and generate a platform file of all of the options possible, hopefully by ordering them and a bit of comments.
      * Version this platform file to work for a particular release.
   - Linux kernal does this the right way: yes, no, auto, no-auto.
      - Like a Platform File.  Have a tool that exports a complete Platform File for ALL options.
      - Can't use Linux system because it's all GPL, but perhaps other systems out there.
   - configure --help is build from M4 system.
