3) Vender/Distributions should ALL use --with-ident-string.
   - Went around the room and asked each vendor to do this if they are not.
   - Change the code in git to be "Unknown distribution", and then at release time change it to "Open MPI Community"
      - ACTION: Jeff Squyres
5) Do we really need --enable-mpi-thread-multiple any more?
   - only 40 nano-seconds ping-pong 0 byte shared memory.
   - not many thread mulitple tests - handful of old sun thread mulitple tests.
   - MUCH discussion about.
   - ISSUE - OPAL layer might want to take advantage of threading, but can't if MPI layer doesn't support.
      - Can it be seperated?