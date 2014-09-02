This page describes an effort to extract the BTL code into a new layer that depends on a subset of OpenMPI.  Successful completion of this work will allow the BTL and associated code to be reused in other projects such as STCI.

These are working notes.  Comments and suggestions are welcome!  (contact: Greg Koenig, koenig =AT= ornl.gov)

In order to extract the BTL code, we will create a new OpenMPI Network subsystem ("ONET") which will modularize code according to a philosophy similar to OMPI, ORTE, and OPAL.  ONET will sit side-by-side with ORTE (or, eventually, STCI), and both of these layers are expected to freely call into each other as well as into the OPAL layer below.  Obviously the BTL code will be migrated into this layer along with any direct dependency code.

The (working) view of the envisioned directory structure:
 * ompi/...
 * orte/...
 * onet/mca/btl
 * onet/mca/common
 * onet/mca/allocator
 * onet/mca/mpool
 * onet/mca/rcache
 * onet/class/...          <-- move data structures from .../ompi/class/... into here??
 * opal/...

The general plan of attack on how to accomplish this project:
 1.  Rename #define values that encode the prefix "OMPI_" to instead encode the prefix "OPAL_" throughout the entire source code base.  Also, eliminate unnecessary #include lines from files that will eventually be moved into the "/onet/..." directory structure (specifically, in the "/onet/mca/btl/..." tree).  Because the improvements being made in this step correct holdovers from when the three existing layers of OpenMPI were developed together before being split apart, these changes are a direct benefit to the OpenMPI project independent of the effort to extract the BTL code.  Hopefully these changes can be committed back into the OpenMPI Subversion repository soon after being made.  (Probably they will be done via a large sed script, so one can envision doing a checkout/modification/checkin as a quick process.)
 2.  Move simple data structures, utility code, and BTLs to new "onet/..." directory structure.  Add/rename #define values that encode the prefix "OMPI_" for things like function return values to instead encode the prefix "ONET_".  Resolve build changes, #include path changes, etc.  Dependencies between BTLs and ORTE/BML/? are still unresolved at this stage.
 3.  Resolve the dependencies on things other than OPAL.  This will require some changes to the OMPI and ORTE layers.
 4.  Add support for bootstrapping to BTLs that can support it.

There needs to be some extensive plan for correctness testing as well as performance testing because these changes are clearly very invasive to OpenMPI.

We are coordinating work on this project using Mercurial (hg).  An svn checkout of the OpenMPI trunk (revision 20259) has been imported into hg using the technique described in https://svn.open-mpi.org/trac/ompi/wiki/UsingMercurial, and clones of this hg repository are available from Greg Koenig.

----

Needed for Item 1 above:

[**NOTE:** This information came from Jeff Squyres via a phone conversation on January 16, 2009.]

 * From .../configure.ac, look for values created with AC*DEFINE and AC*DEFINE*UNQUOTED.  These are updated to change the OMPI* prefix to OPAL_ throughout the entire source code base.  (Notice that not all values are changed here; what is possible to change comes directly from Jeff.)
     * OMPI*NEED*C_BOOL
     * OMPI*HAVE*WEAK_SYMBOLS
     * OMPI*C*HAVE*WEAK*SYMBOLS
     * OMPI*USE*STDBOOL_H
     * OMPI*HAVE*SA_RESTART
     * OMPI*HAVE*VA_COPY
     * OMPI*HAVE*UNDERSCORE*VA*COPY
     * OMPI*PTRDIFF*TYPE   (also, ompi*ptrdiff*t)
     * OMPI*ALIGN*WORD*SIZE*INTEGERS
     * OMPI*WANT*LIBLTDL   (also, OMPI*ENABLE*DLOPEN_SUPPORT)
     * OMPI*STDC*HEADERS
     * OMPI*HAVE*SYS*TIME*H
     * OMPI*HAVE*LONG_LONG
     * OMPI*HAVE*SYS*SYNCH*H
     * OMPI*SIZEOF*BOOL
     * OMPI*SIZEOF*INT

 * From .../config/ompi*check*attributes.m4.
     * OMPI*HAVE*ATTRIBUTE   (also, ompi*cv**_attribute*_)
     * OMPI*HAVE*ATTRIBUTE*ALIGNED   (also, ompi*cv*_*attribute__aligned)
     * OMPI*HAVE*ATTRIBUTE*ALWAYS*INLINE   (also, ompi*cv**_attribute**always*inline)
     * OMPI*HAVE*ATTRIBUTE*COLD   (also, ompi*cv*_*attribute__cold)
     * OMPI*HAVE*ATTRIBUTE*CONST   (also, ompi*cv*_*attribute__const)
     * OMPI*HAVE*ATTRIBUTE*DEPRECATED   (also, ompi*cv*_*attribute__deprecated)
     * OMPI*HAVE*ATTRIBUTE*FORMAT   (also, ompi*cv*_*attribute__format)
     * OMPI*HAVE*ATTRIBUTE*HOT   (also, ompi*cv*_*attribute__hot)
     * OMPI*HAVE*ATTRIBUTE*MALLOC   (also, ompi*cv*_*attribute__malloc)
     * OMPI*HAVE*ATTRIBUTE*MAY*ALIAS   (also, ompi*cv**_attribute**may*alias)
     * OMPI*HAVE*ATTRIBUTE*NO*INSTRUMENT*FUNCTION   (also, ompi*cv*_*attribute*_no*instrument_function)
     * OMPI*HAVE*ATTRIBUTE*NONNULL   (also, ompi*cv*_*attribute__nonnull)
     * OMPI*HAVE*ATTRIBUTE*NORETURN   (also, ompi*cv*_*attribute__noreturn)
     * OMPI*HAVE*ATTRIBUTE*PACKED   (also, ompi*cv*_*attribute__packed)
     * OMPI*HAVE*ATTRIBUTE*PURE   (also, ompi*cv*_*attribute__pure)
     * OMPI*HAVE*ATTRIBUTE*SENTINEL   (also, ompi*cv*_*attribute__sentinel)
     * OMPI*HAVE*ATTRIBUTE*UNUSED   (also, ompi*cv*_*attribute__unused)
     * OMPI*HAVE*ATTRIBUTE*VISIBILITY   (also, ompi*cv*_*attribute__visibility)
     * OMPI*HAVE*ATTRIBUTE*WARN*UNUSED*RESULT   (also, ompi*cv*_*attribute*_warn*unused_result)
     * OMPI*HAVE*ATTRIBUTE*WEAK*ALIAS   (also, ompi*cv**_attribute**weak*alias)

 * From .../config/ompi*check*ident.m4.
     * OMPI_$1*USE*PRAGMA*IDENT   (also, ompi*pragma*ident*happy)
     * OMPI_$1*USE*IDENT   (also, ompi*ident*happy)
     * OMPI_$1*USE*PRAGMA*COMMENT   (also, ompi*pragma*comment*happy)
     * OMPI_$1*USE*CONST*CHAR*IDENT   (also, ompi*static*const*char*happy)

 * From .../config/ompi*check*pthreads_pids.m4.
     * OMPI*THREADS*HAVE*DIFFERENT*PIDS

 * From .../config/ompi*check*visibility.m4.
     * OMPI*C*HAVE_VISIBILITY

 * From .../config/ompi*config*asm.m4.
     * OMPI*ASM*TEXT   (also, ompi*cv*asm_text)
     * OMPI*ASM*GLOBAL   (also, ompi*cv*asm_global)
     * OMPI*ASM*LSYM   (also, ompi*cv*asm_lsym)
     * OMPI*ASM*GSYM   (also, ompi*cv*asm_gsym)
     * OMPI*ASM*LABEL*SUFFIX   (also, ompi*cv*asm*latel_suffix)
     * OMPI*ASM*ALIGN_LOG
     * OMPI*ASM*TYPE   (also, ompi*cv*asm_type)
     * OMPI*ASM*SIZE   (also, ompi*asm*size)
     * OMPI*POWERPC*R*REGISTERS   (also, ompi*cv*asm*powerpc*r*reg)
     * OMPI*C*GCC*INLINE*ASSEMBLY
     * OMPI*C*DEC*INLINE*ASSEMBLY
     * OMPI*C*XLC*INLINE*ASSEMBLY
     * OMPI*WANT*SMP_LOCKS
     * OMPI*ASM*SUPPORT_64BIT
     * OMPI*ASSEMBLY*FORMAT
     * OMPI*ASSEMBLY*ARCH
     * OMPI*HAVE*ASM_FILE

 * From .../config/ompi*config*threads.m4.
     * OMPI*HAVE*POSIX_THREADS
     * OMPI*HAVE*SOLARIS_THREADS
     * OMPI*THREADS*HAVE*DIFFERENT*PIDS
     * OMPI*ENABLE*MPI_THREADS
     * OMPI*ENABLE*PROGRESS_THREADS

 * From .../config/ompi_functions.m4.
     * OMPI_ARCH

 * From .../config/ompi*setup*cc.m4.
     * OMPI*C*HAVE*BUILTIN*EXPECT
     * OMPI*C*HAVE*BUILTIN*PREFETCH
     * OMPI_CC

 * From .../config/ompi*configure*options.m4.
     * OMPI*ENABLE*MEM_DEBUG
     * OMPI*ENABLE*MEM_PROFILE
     * OMPI*ENABLE*DEBUG
     * OMPI*WANT*PRETTY*PRINT*STACKTRACE
     * OMPI*ENABLE*PTY_SUPPORT
     * OMPI*ENABLE*HETEROGENEOUS_SUPPORT
     * OMPI*WANT*HOME*CONFIG*FILES

 * From .../opal/include/opal*config*bottom.h.
     * OMPI*HAVE*THREADS
     * OMPI*HAVE*THREAD_SUPPORT
     * OMPI*ALIGNMENT*CHAR
     * OMPI*ALIGNMENT*SHORT
     * OMPI*ALIGNMENT*INT
     * OMPI*ALIGNMENT*LONG
     * OMPI*PATH*MAX
     * OMPI*DISABLE*ENABLE*MEM*DEBUG
     * OMPI*DEBUG*ZERO
     * OMPI*HAVE*BROKEN_QSORT

 * Due to changing the values set in the above steps, the .m4 configure macro files are probably now named inappropriately.  Therefore, update the following filenames and change the configure scripts to point to the correct new names.
     * .../config/ompi*check*attributes.m4   to   .../config/opal*check*attributes.m4
     * .../config/ompi*check*ident.m4   to   .../config/opal*check*ident.m4
     * .../config/ompi*check*pthread*pids.m4   to   .../config/opal*check*pthread*pids.m4
     * .../config/ompi*check*visibility.m4   to   .../config/opal*check*visibility.m4
     * .../config/ompi*config*asm.m4   to   .../config/opal*config*asm.m4
     * .../config/ompi*config*threads.m4   to   .../config/opal*config*threads.m4
     * .../config/ompi*functions.m4   to   .../config/opal*functions.m4
     * .../config/ompi*setup*cc.m4   to   .../config/opal*setup*cc.m4
     * .../config/ompi*configure*options.m4   to   .../config/opal*configure*options.m4

 * Remove unnecessary #include lines from source code files (under BTL and dependency directories) that are not needed.
     * #include "ompi/mca/pml/oml.h"   from BTL source code files

-----

Needed for Item 2 above:

 * Create new #define values for function return codes (OMPI_* and ORTE_* to ONET_*).
     * OMPI_SUCCESS
     * OMPI_ERROR
     * OMPI*ERR*BAD_PARAM
     * OMPI*ERR*FATAL
     * OMPI*ERR*IN_ERRNO
     * OMPI*ERR*NOT_AVAILABLE
     * OMPI*ERR*NOT_FOUND
     * OMPI*ERR*NOT_IMPLEMENTED
     * OMPI*ERR*NOT_SUPPORTED
     * OMPI*ERR*OUT*OF*RESOURCE
     * OMPI*ERR*RESOURCE_BUSY
     * OMPI*ERR*TEMP*OUT*OF_RESOURCE
     * OMPI*ERR*UNREACH
     * OMPI*ERR*VALUE*OUT*OF_BOUNDS
     * ORTE_SUCCESS
     * ORTE*ERR*OUT*OF*RESOURCE

 * Rename #define values for major/minor/revision codes (OMPI_* to ONET_*).
     * OMPI*MAJOR*VERSION
     * OMPI*MINOR*VERSION
     * OMPI*RELEASE*VERSION

 * Rename #define values for OMPI*DECLSPEC and OMPI*MODULE*DECLSPEC (OMPI** to ONET_*).  These simply match what is used currently in OMPI_*.

 * Rename #define values OMPI_* under .../ompi/mca/common.
     * OMPI*MCA*COMMON*MX*H
     * OMPI*MCA*COMMON*PORTALS*H
     * OMPI*PORTALS*UTCP
     * OMPI*PORTALS*CRAYXT3
     * OMPI*BTL*PORTALS*SEND*TABLE_ID
     * OMPI*BTL*PORTALS*RDMA*TABLE_ID
     * OMPI*MTL*PORTALS*SEND*TABLE_ID
     * OMPI*MTL*PORTALS*READ*TABLE_ID
     * OMPI*MTL*PORTALS*ACK*TABLE_ID
     * ==> OMPI*PORTALS*CRAYXT3_MODEX (do not change -- will do when changing modex later)

 * Move/rename simple data structure dependencies.
     * ompi_bitmap
     * ompi_convertor (from ompi/datatype/convertor.c)
     * ompi*free*list

-----

Needed for Item 3 above:

 * ompi_proc structure needs major fixing



----
----
Dependency of Open MPI layer into ORTE functions/data structures:
```
./attribute/attribute*predefined.c:95:#include "orte/util/proc*info.h"
./attribute/attribute*predefined.c:178:    if (orte*process*info.app*num >= 0) {
./attribute/attribute*predefined.c:179:        ret = set*f(MPI*APPNUM, orte*process*info.app*num);
./class/ompi*free*list.c:25:#include "orte/util/show_help.h"                                                                     <<<<< Not required
./class/ompi*seq*tracker.c:23:#include "orte/util/show_help.h"                                                                   <<<<< Not required
./communicator/comm.c:28:#include "orte/util/name_fns.h"
./communicator/comm.c:33:#include "orte/util/show_help.h"                                                                        <<<<< Not required
./communicator/comm.c:990:    orte*std*cntr*t size*len;
./communicator/comm.c:1022:        if (ORTE*SUCCESS != (rc = opal*dss.unload(sbuf, &sendbuf, &size_len))) {        ?????
./communicator/comm.c:1090:        rc = ORTE_ERROR;
./communicator/comm.c:1094:    if (ORTE*SUCCESS != (rc = opal*dss.load(rbuf, recvbuf, rlen))) {
./communicator/comm.c:1164:    orte*ns*cmp*bitmask*t mask;
./communicator/comm.c:1206:        mask = ORTE*NS*CMP*JOBID | ORTE*NS*CMP*VPID;
./communicator/comm.c:1207:        rc = orte*util*compare*name*fields(mask, &(ourproc->proc*name), &(theirproc->proc*name));
./communicator/comm_cid.c:27:#include "orte/types.h"
./communicator/comm_cid.c:39:#include "orte/mca/rml/rml.h"
./communicator/comm*cid.c:714:    orte*process*name*t *remote_leader=NULL;
./communicator/comm*cid.c:715:    orte*std*cntr*t size_count;
./communicator/comm*cid.c:718:    remote*leader = (orte*process*name_t*)rleader;
./communicator/comm*cid.c:748:        if (ORTE*SUCCESS != (rc = opal*dss.pack(sbuf, tmpbuf, (orte*std*cntr*t)count, OPAL_INT))) {
./communicator/comm*cid.c:753:            if (0 > (rc = orte*rml.send*buffer(remote*leader, sbuf, OMPI*RML*TAG*COMM*CID_INTRA, 0))) {
./communicator/comm*cid.c:756:            if (0 > (rc = orte*rml.recv*buffer(remote*leader, rbuf, OMPI*RML*TAG*COMM*CID_INTRA, 0))) {
./communicator/comm*cid.c:761:            if (0 > (rc = orte*rml.recv*buffer(remote*leader, rbuf, OMPI*RML*TAG*COMM*CID_INTRA, 0))) {
./communicator/comm*cid.c:764:            if (0 > (rc = orte*rml.send*buffer(remote*leader, sbuf, OMPI*RML*TAG*COMM*CID_INTRA, 0))) {
./communicator/comm*cid.c:769:        if (ORTE*SUCCESS != (rc = opal*dss.unpack(rbuf, outbuf, &size*count, OPAL_INT))) {
./communicator/communicator.h:32:#include "orte/mca/rml/rml_types.h"
./communicator/communicator.h:391:                                            orte*rml*tag_t tag,
./datatype/copy*functions*heterogeneous.c:15:#include "orte/util/show_help.h"                                                     <<<<< Not required
./datatype/datatype*internal.h:26:#include "orte/util/show*help.h"                                                                <<<<< Not required
./debuggers/ompi_debuggers.c:74:#include "orte/mca/errmgr/errmgr.h"
./debuggers/ompi_debuggers.c:75:#include "orte/mca/rml/rml.h"
./debuggers/ompi*debuggers.c:76:#include "orte/runtime/orte*globals.h"
./debuggers/ompi*debuggers.c:176:#if ORTE*DISABLE*FULL*SUPPORT
./debuggers/ompi*debuggers.c:179:    debugger = orte*in*parallel*debugger;
./debuggers/ompi*debuggers.c:217:    if (ORTE*DISABLE*FULL*SUPPORT) {
./debuggers/ompi*debuggers.c:235:        if (0 != ORTE*PROC*MY*NAME->vpid) {
./debuggers/ompi*debuggers.c:241:        rc = orte*rml.recv*buffer(ORTE*NAME_WILDCARD, &buf, 
./debuggers/ompi*debuggers.c:242:                                  ORTE*RML*TAG*DEBUGGER_RELEASE, 0);
./debuggers/ompi*debuggers.c:249:                        (long)ORTE*PROC*MY*NAME->vpid, ORTE*ERROR*NAME(rc));

./errhandler/errhandler*predefined.c:31:#include "orte/util/show*help.h"                                                         <<< That's correct!
./errhandler/errhandler*predefined.c:32:#include "orte/runtime/orte*globals.h"
./errhandler/errhandler_predefined.c:39:#include "orte/runtime/runtime.h"
./errhandler/errhandler*predefined.c:178:    asprintf(&prefix, "[%s:%d]", orte*process_info.nodename,
./errhandler/errhandler*predefined.c:179:             (int) orte*process_info.pid);
./errhandler/errhandler*predefined.c:191:        orte*show_help("help-mpi-errors.txt", 
./errhandler/errhandler*predefined.c:197:        orte*show_help("help-mpi-errors.txt", 
./errhandler/errhandler*predefined.c:284:    if (orte*help*want*aggregate && ompi*mpi*initialized && 

./file/file.c:28:#include "orte/util/show_help.h"                                                                                <<<<< Not required
./group/group.h:31:#include "orte/util/show_help.h"                                                                              <<<<< Not required
./include/ompi/constants.h:22:#include "orte/constants.h"
./include/ompi/constants.h:24:#define OMPI*ERR*BASE   ORTE*ERR*MAX
./include/ompi/constants.h:30:    OMPI*SUCCESS                  = ORTE*SUCCESS,
./include/ompi/constants.h:32:    OMPI*ERROR                    = ORTE*ERROR,
./include/ompi/constants.h:33:    OMPI*ERR*OUT*OF*RESOURCE      = ORTE*ERR*OUT*OF*RESOURCE,
./include/ompi/constants.h:34:    OMPI*ERR*TEMP*OUT*OF*RESOURCE = ORTE*ERR*TEMP*OUT*OF*RESOURCE,
./include/ompi/constants.h:35:    OMPI*ERR*RESOURCE*BUSY        = ORTE*ERR*RESOURCE*BUSY,
./include/ompi/constants.h:36:    OMPI*ERR*BAD*PARAM            = ORTE*ERR*BAD*PARAM,
./include/ompi/constants.h:37:    OMPI*ERR*FATAL                = ORTE*ERR*FATAL,
./include/ompi/constants.h:38:    OMPI*ERR*NOT*IMPLEMENTED      = ORTE*ERR*NOT*IMPLEMENTED,
./include/ompi/constants.h:39:    OMPI*ERR*NOT*SUPPORTED        = ORTE*ERR*NOT*SUPPORTED,
./include/ompi/constants.h:40:    OMPI*ERR*INTERUPTED           = ORTE*ERR*INTERUPTED,
./include/ompi/constants.h:41:    OMPI*ERR*WOULD*BLOCK          = ORTE*ERR*WOULD*BLOCK,
./include/ompi/constants.h:42:    OMPI*ERR*IN*ERRNO             = ORTE*ERR*IN*ERRNO,
./include/ompi/constants.h:43:    OMPI*ERR*UNREACH              = ORTE*ERR*UNREACH,
./include/ompi/constants.h:44:    OMPI*ERR*NOT*FOUND            = ORTE*ERR*NOT*FOUND,
./include/ompi/constants.h:45:    OMPI*EXISTS                   = ORTE*EXISTS, /* indicates that the specified object already exists */
./include/ompi/constants.h:46:    OMPI*ERR*TIMEOUT              = ORTE*ERR*TIMEOUT,
./include/ompi/constants.h:47:    OMPI*ERR*NOT*AVAILABLE        = ORTE*ERR*NOT*AVAILABLE,
./include/ompi/constants.h:48:    OMPI*ERR*PERM                 = ORTE*ERR*PERM,
./include/ompi/constants.h:49:    OMPI*ERR*VALUE*OUT*OF*BOUNDS  = ORTE*ERR*VALUE*OUT*OF*BOUNDS,
./include/ompi/constants.h:50:    OMPI*ERR*FILE*READ*FAILURE    = ORTE*ERR*FILE*READ*FAILURE,
./include/ompi/constants.h:51:    OMPI*ERR*FILE*WRITE*FAILURE   = ORTE*ERR*FILE*WRITE*FAILURE,
./include/ompi/constants.h:52:    OMPI*ERR*FILE*OPEN*FAILURE    = ORTE*ERR*FILE*OPEN*FAILURE,
./include/ompi/constants.h:54:    OMPI*ERR*RECV*LESS*THAN*POSTED      = ORTE*ERR*RECV*LESS*THAN*POSTED,
./include/ompi/constants.h:55:    OMPI*ERR*RECV*MORE*THAN*POSTED      = ORTE*ERR*RECV*MORE*THAN*POSTED,
./include/ompi/constants.h:56:    OMPI*ERR*NO*MATCH*YET               = ORTE*ERR*NO*MATCH*YET,
./include/ompi/constants.h:57:    OMPI*ERR*BUFFER                     = ORTE*ERR*BUFFER,
./include/ompi/constants.h:58:    OMPI*ERR*REQUEST                    = ORTE*ERR*REQUEST,
./include/ompi/constants.h:59:    OMPI*ERR*NO*CONNECTION*ALLOWED      = ORTE*ERR*NO*CONNECTION*ALLOWED,
./include/ompi/constants.h:60:    OMPI*ERR*CONNECTION*REFUSED         = ORTE*ERR*CONNECTION*REFUSED   ,
./include/ompi/constants.h:61:    OMPI*ERR*CONNECTION*FAILED          = ORTE*ERR*CONNECTION*FAILED,
./include/ompi/constants.h:62:    OMPI*PACK*MISMATCH                  = ORTE*ERR*PACK_MISMATCH,
./include/ompi/constants.h:63:    OMPI*ERR*PACK*FAILURE               = ORTE*ERR*PACK*FAILURE,
./include/ompi/constants.h:64:    OMPI*ERR*UNPACK*FAILURE             = ORTE*ERR*UNPACK*FAILURE,
./include/ompi/constants.h:65:    OMPI*ERR*COMM*FAILURE               = ORTE*ERR*COMM*FAILURE,
./include/ompi/constants.h:66:    OMPI*UNPACK*INADEQUATE*SPACE        = ORTE*ERR*UNPACK*INADEQUATE_SPACE,
./include/ompi/constants.h:67:    OMPI*UNPACK*READ*PAST*END*OF*BUFFER = ORTE*ERR*UNPACK*READ*PAST*END*OF_BUFFER,
./include/ompi/constants.h:68:    OMPI*ERR*TYPE*MISMATCH              = ORTE*ERR*TYPE*MISMATCH,
./include/ompi/constants.h:69:    OMPI*ERR*COMPARE*FAILURE            = ORTE*ERR*COMPARE*FAILURE,
./include/ompi/constants.h:70:    OMPI*ERR*COPY*FAILURE               = ORTE*ERR*COPY*FAILURE,
./include/ompi/constants.h:71:    OMPI*ERR*UNKNOWN*DATA*TYPE          = ORTE*ERR*UNKNOWN*DATA*TYPE,
./include/ompi/constants.h:72:    OMPI*ERR*DATA*TYPE*REDEF            = ORTE*ERR*DATA*TYPE*REDEF,
./include/ompi/constants.h:73:    OMPI*ERR*DATA*OVERWRITE*ATTEMPT     = ORTE*ERR*DATA*OVERWRITE*ATTEMPT
./info/info.c:36:#include "orte/util/show_help.h"                                                                                <<<<< Not required
./mca/bml/base/bml*base*btl.h:26:#include "orte/util/show_help.h"                                                                <<<<< Not required
./mca/bml/r2/bml*r2.c:28:#include "orte/util/show*help.h"
./mca/bml/r2/bml*r2.c:36:#include "orte/util/name*fns.h"
./mca/bml/r2/bml*r2.c:406:        orte*show_help("help-mca-bml-r2.txt",
./mca/bml/r2/bml*r2.c:409:                       ORTE*NAME*PRINT(&(ompi*proc*local*proc->proc_name)),
./mca/bml/r2/bml*r2.c:412:                       ORTE*NAME*PRINT(&(unreach*proc->proc_name)),
./mca/bml/r2/bml*r2.c:715:    return ORTE*ERR*NOT*IMPLEMENTED;                                                                   ??? Why, we're in the OMPI layer... Function mca*bml*base*module*add*btl*fn*t/mca*bml*r2*add_btl    is called by WHO?? (no explanation in bml.h, Not called from anywhere, AS it is not implemented ;-)

./mca/bml/r2/bml*r2*ft.c:27:#include "orte/util/show_help.h"
./mca/bml/r2/bml*r2*ft.c:37:#include "orte/mca/rml/rml.h"
./mca/bml/r2/bml*r2*ft.c:38:#include "orte/mca/grpcomm/grpcomm.h"
./mca/bml/r2/bml*r2*ft.c:156:            if (OMPI*SUCCESS != (ret = orte*grpcomm.barrier())) {                                    <<<< This would need reimplemented barrier!!
./mca/bml/r2/bml*r2*ft.c:157:                opal*output(0, "bml:r2: ft*event(Restart): Failed in orte_grpcomm.barrier (%d)", ret);
./mca/bml/r2/bml*r2*ft.c:229:        if (OMPI*SUCCESS != (ret = orte*grpcomm.barrier())) {
./mca/bml/r2/bml*r2*ft.c:230:            opal*output(0, "bml:r2: ft*event(Restart): Failed in orte_grpcomm.barrier (%d)", ret);
./mca/bml/r2/bml*r2*ft.h:24:#include "orte/util/show_help.h"

./mca/coll/base/coll*base*comm*select.c:32:#include "orte/util/show*help.h"                                                        <<<< That's correct!
./mca/coll/base/coll*base*comm*select.c:124:        orte*show_help("help-mca-coll-base",
./mca/coll/base/coll*base*comm*unselect.c:27:#include "orte/util/show*help.h"                                                      <<<<< Not required
./mca/coll/base/coll*base*find*available.c:29:#include "orte/util/show*help.h"
./mca/coll/base/coll*base*find*available.c:132:        orte*show_help("help-mca-base", "find-available:none-found", true,
./mca/coll/base/coll*base*open.c:24:#include "orte/util/show_help.h"                                                      <<<<< Not required
./mca/coll/base/coll*base*open.c:29:#include "orte/util/show_help.h"                                                      <<<<< Not required
./mca/coll/demo/coll*demo*allgather.c:23:#include "orte/util/show_help.h"                                                      <<<<< Not required
./mca/coll/demo/coll*demo*allgatherv.c:23:#include "orte/util/show_help.h"                                                      <<<<< Not required
./mca/coll/demo/coll*demo*allreduce.c:23:#include "orte/util/show_help.h"                                                      <<<<< Not required
./mca/coll/demo/coll*demo*alltoall.c:23:#include "orte/util/show_help.h"                                                      <<<<< Not required
./mca/coll/demo/coll*demo*alltoallv.c:23:#include "orte/util/show_help.h"                                                      <<<<< Not required
./mca/coll/demo/coll*demo*alltoallw.c:23:#include "orte/util/show_help.h"                                                      <<<<< Not required
./mca/coll/demo/coll*demo*barrier.c:23:#include "orte/util/show_help.h"                                                      <<<<< Not required
./mca/coll/demo/coll*demo*bcast.c:23:#include "orte/util/show_help.h"                                                      <<<<< Not required
./mca/coll/demo/coll*demo*exscan.c:23:#include "orte/util/show_help.h"                                                      <<<<< Not required
./mca/coll/demo/coll*demo*gather.c:23:#include "orte/util/show_help.h"                                                      <<<<< Not required
./mca/coll/demo/coll*demo*gatherv.c:23:#include "orte/util/show_help.h"                                                      <<<<< Not required
./mca/coll/demo/coll*demo*reduce.c:23:#include "orte/util/show_help.h"                                                      <<<<< Not required
./mca/coll/demo/coll*demo*reduce*scatter.c:23:#include "orte/util/show*help.h"                                                      <<<<< Not required
./mca/coll/demo/coll*demo*scan.c:23:#include "orte/util/show_help.h"                                                      <<<<< Not required
./mca/coll/demo/coll*demo*scatter.c:23:#include "orte/util/show_help.h"                                                      <<<<< Not required
./mca/coll/demo/coll*demo*scatterv.c:23:#include "orte/util/show_help.h"                                                      <<<<< Not required
./mca/coll/hierarch/coll*hierarch*allreduce.c:27:#include "orte/util/show_help.h"                                                      <<<<< Not required
./mca/coll/hierarch/coll*hierarch*barrier.c:26:#include "orte/util/show_help.h"                                                      <<<<< Not required
./mca/coll/hierarch/coll*hierarch*bcast.c:25:#include "orte/util/show_help.h"                                                      <<<<< Not required
./mca/coll/hierarch/coll*hierarch*reduce.c:27:#include "orte/util/show_help.h"                                                      <<<<< Not required
./mca/coll/inter/coll*inter*bcast.c:25:#include "orte/util/show_help.h"                                                      <<<<< Not required
./mca/coll/sm2/coll*sm2*component.c:37:#include "orte/mca/rml/rml.h"                                                         ?????
./mca/coll/sm2/coll*sm2*module.c:39:#include "orte/mca/rml/rml.h"                                                            ?????
./mca/coll/sm2/coll*sm2*module.c:40:#include "orte/util/proc_info.h"                                                         ?????
./mca/coll/sm2/coll*sm2*module.c:232:                "%s"OPAL*PATH*SEP"sm*coll*v2_%0d_%0d",orte*process*info.job*session*dir,?????
./mca/coll/sm2/coll*sm2*module.c:280:            rc=orte*rml.send(&(comm*proc*list[p]->proc*name),iov,3,                     ?????
./mca/coll/sm2/coll*sm2*module.c:284:                    "allocate*shared*file: orte_rml.send failed to %lu with errno=%d\n",
./mca/coll/sm2/coll*sm2*module.c:302:        rc=orte*rml.recv(&(comm*proc*list[0]->proc*name),iov,3,                         ?????
./mca/coll/sm2/coll*sm2*module.c:305:            opal*output(0, "allocate*shared*file: orte*rml.recv failed from %ld with errno=%d\n",            
./mca/coll/sm2/coll*sm2*module.c:317:                "%s"OPAL*PATH*SEP"sm*coll*v2_%0d_%0d",orte*process*info.job*session*dir,          !!!job*session*dir???
./mca/coll/sm2/coll*sm2*module.c:388:        rc=orte*rml.recv(&(comm*proc*list[child*rank]->proc_name),&iov,1,
./mca/coll/sm2/coll*sm2*module.c:401:        rc=orte*rml.send(&(comm*proc*list[my*fanout*parent]->proc*name),&iov,1,
./mca/coll/sm2/coll*sm2*module.c:418:        rc=orte*rml.recv(&(comm*proc*list[my*fanout*parent]->proc*name),&iov,1,
./mca/coll/sm2/coll*sm2*module.c:433:        rc=orte*rml.send(&(comm*proc*list[child*rank]->proc_name),&iov,1,
./mca/coll/sm2/coll*sm2*module.c:985:            "%s"OPAL*PATH*SEP"sm*coll*v2%s_%0d\0",orte*process*info.job*session*dir,
./mca/coll/sm2/coll*sm2*module.c:986:            orte*process*info.nodename,ompi*comm*get_cid(comm));
./mca/coll/sm2/coll*sm2*service.c:36:#include "orte/mca/rml/rml.h"
./mca/coll/sm/coll*sm*component.c:31:#include "orte/util/show_help.h"
./mca/coll/sm/coll*sm*component.c:219:        orte*show*help("help-coll-sm.txt", 
./mca/coll/sm/coll*sm*component.c:225:        orte*show*help("help-coll-sm.txt", 
./mca/coll/sm/coll_sm.h:28:#include "orte/types.h"
./mca/coll/sm/coll*sm.h:88:        orte*process*name*t mcsbck*rank0*name;
./mca/coll/sm/coll*sm*module.c:48:#include "orte/util/proc_info.h"
./mca/coll/sm/coll*sm*module.c:49:#include "orte/util/name_fns.h"
./mca/coll/sm/coll*sm*module.c:521:    orte*proc*info();
./mca/coll/sm/coll*sm*module.c:522:    fullpath = opal*os*path( false, orte*process*info.job*session*dir,
./mca/coll/sm/coll*sm*module.c:563:                   sizeof(orte*process*name_t));
./mca/coll/sm/coll*sm*module.c:591:    orte*process*name_t *rank0;                                                           <<<< Replace?
./mca/coll/sm/coll*sm*module.c:611:                OPAL*EQUAL == orte*util*compare*name*fields(ORTE*NS*CMP*ALL,              ????OPAL_EQUAL???
./mca/coll/sm/coll*sm*module.c:738:               sizeof(orte*process*name_t));                                              ??? sizeof....
./mca/coll/tuned/coll*tuned*component.c:34:#include "orte/util/show_help.h"                                                  <<<<< Not required
./mca/coll/tuned/coll*tuned*component.c:36:#include "orte/util/show_help.h"                                                  <<<<< Not required
./mca/coll/tuned/coll*tuned*dynamic*file.c:29:#include "orte/util/show*help.h"                                               <<<<< Not required
./mca/crcp/base/base.h:24:#include "orte/mca/rml/rml.h"                                                                      <<<<< Not required?????

# Of course, the CRCP is heavily integrated into the RTE:
./mca/crcp/base/crcp*base*close.c:22:#include "orte/util/show_help.h"                                                        <<<<< Not required
./mca/crcp/base/crcp*base*fns.c:31:#include "orte/util/show_help.h"                                                          <<<<< Not required
./mca/crcp/base/crcp*base*open.c:22:#include "orte/util/show_help.h"                                                         <<<<< Not required
./mca/crcp/base/crcp*base*open.c:25:#include "orte/util/show_help.h"                                                         <<<<< Not required
./mca/crcp/base/crcp*base*select.c:22:#include "orte/util/show_help.h"
./mca/crcp/bkmrk/crcp*bkmrk*btl.c:26:#include "orte/util/output.h"
./mca/crcp/bkmrk/crcp*bkmrk*module.c:112:    return ORTE_SUCCESS;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:32:#include "orte/runtime/orte_globals.h"
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:33:#include "orte/util/name_fns.h"
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:34:#include "orte/mca/grpcomm/grpcomm.h"
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:303:static ompi*crcp*bkmrk*pml*peer*ref*t* find*peer(orte*process*name*t proc);
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:345:                                  orte*process*name_t* sender,
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:347:                                  orte*rml*tag_t tag,
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:418:                                     orte*process*name_t* sender,
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:420:                                     orte*rml*tag_t tag,
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:699:    peer*ref->proc*name.jobid  = ORTE*JOBID*INVALID;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:700:    peer*ref->proc*name.vpid   = ORTE*VPID*INVALID;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:726:    peer*ref->proc*name.jobid  = ORTE*JOBID*INVALID;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:727:    peer*ref->proc*name.vpid   = ORTE*VPID*INVALID;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:835:    msg*ref->proc*name.jobid  = ORTE*JOBID*INVALID;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:836:    msg*ref->proc*name.vpid   = ORTE*VPID*INVALID;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:862:    msg*ref->proc*name.jobid  = ORTE*JOBID*INVALID;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:863:    msg*ref->proc*name.vpid   = ORTE*VPID*INVALID;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:895:    msg*ref->proc*name.jobid  = ORTE*JOBID*INVALID;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:896:    msg*ref->proc*name.vpid   = ORTE*VPID*INVALID;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:926:    msg*ref->proc*name.jobid  = ORTE*JOBID*INVALID;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:927:    msg*ref->proc*name.vpid   = ORTE*VPID*INVALID;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:945:    msg*ack*ref->peer.jobid  = ORTE*JOBID*INVALID;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:946:    msg*ack*ref->peer.vpid   = ORTE*VPID*INVALID;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:952:    msg*ack*ref->peer.jobid  = ORTE*JOBID*INVALID;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:953:    msg*ack*ref->peer.vpid   = ORTE*VPID*INVALID;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:1068:    orte*std*cntr_t n = count;                                                 \
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:1069:    if (ORTE*SUCCESS != (ret = opal*dss.unpack(buffer, &(var), &n, type)) ) {  \
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:1479:                        ORTE*NAME*PRINT(&(procs[i]->proc_name)));
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:2353:        exit*status = ORTE*ERROR;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:3008:            orte_grpcomm.barrier();
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:3023:                        ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:3076:            orte_grpcomm.barrier();
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:3099:            cur*peer*ref->proc*name.jobid = ORTE*PROC*MY*NAME->jobid;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:3158:    int ret, exit*status = ORTE*SUCCESS;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:3202:                           ORTE*JOBID*INVALID,
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:3203:                           ORTE*VPID*INVALID);
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:3274:    int ret, exit*status = ORTE*SUCCESS;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:3368:                                 ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:3469:                         ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:3470:                         ORTE*NAME*PRINT(&(peer*ref->proc*name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:3497:                             ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:3498:                             ORTE*NAME*PRINT(&(peer*ref->proc*name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:3575:                         ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:3576:                         ORTE*NAME*PRINT(&(peer*ref->proc*name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:3744:    int ret, exit*status = ORTE*SUCCESS;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:3890:            if( OPAL*EQUAL != orte*util*compare*name*fields(ORTE*NS*CMP*ALL,
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4102:static ompi*crcp*bkmrk*pml*peer*ref*t * find*peer(orte*process*name*t proc)
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4112:        if( OPAL*EQUAL == orte*util*compare*name*fields(ORTE*NS*CMP*ALL,
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4214:                             ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4241:                        ORTE*NAME*PRINT(ORTE*PROC*MY_NAME)));
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4273:        if( OPAL*EQUAL != orte*util*compare*name*fields(ORTE*NS*CMP*ALL,
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4274:                                                        (ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4381:    int my*idx    = ORTE*PROC*MY*NAME->vpid;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4425:        sleep(ORTE*PROC*MY_NAME->vpid);
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4430:                             ORTE*NAME*PRINT(ORTE*PROC*MY_NAME)));
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4433:                            ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4451:                                ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4470:        if( OPAL*EQUAL == orte*util*compare*name*fields(ORTE*NS*CMP*ALL,
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4471:                                                        (ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4479:        if( ORTE*PROC*MY*NAME->vpid < peer*ref->proc_name.vpid ) {
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4493:                            ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4494:                            ORTE*NAME*PRINT(&(peer*ref->proc*name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4507:                                    ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4508:                                    ORTE*NAME*PRINT(&(peer*ref->proc*name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4521:                                ORTE*NAME*PRINT(&peer*ref->proc*name),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4540:                            ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4541:                            ORTE*NAME*PRINT(&(peer*ref->proc*name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4554:                                    ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4555:                                    ORTE*NAME*PRINT(&(peer*ref->proc*name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4567:                                ORTE*NAME*PRINT(&peer*ref->proc*name),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4588:                            ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4589:                            ORTE*NAME*PRINT(&(peer*ref->proc*name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4602:                                    ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4603:                                    ORTE*NAME*PRINT(&(peer*ref->proc*name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4615:                                ORTE*NAME*PRINT(&peer*ref->proc*name),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4634:                            ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4635:                            ORTE*NAME*PRINT(&(peer*ref->proc*name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4648:                                    ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4649:                                    ORTE*NAME*PRINT(&(peer*ref->proc*name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4662:                                ORTE*NAME*PRINT(&peer*ref->proc*name),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4687:                        ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4700:        if( OMPI*SUCCESS != (ret = orte*rml.recv*buffer*nb( &drain*msg*ack->peer,
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4707:                        ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4708:                        ORTE*NAME*PRINT(&(drain*msg*ack->peer)));
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4717:                                     orte*process*name_t* sender,
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4719:                                     orte*rml*tag_t tag,
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4743:            if( OPAL*EQUAL == orte*util*compare*name*fields(ORTE*NS*CMP*ALL,
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4750:                                    ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4751:                                    ORTE*NAME*PRINT(sender) ));
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4759:                ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4760:                ORTE*NAME*PRINT(sender) );
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4781:        if( OPAL*EQUAL == orte*util*compare*name*fields(ORTE*NS*CMP*ALL,
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4782:                                                        (ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4846:        if( OPAL*EQUAL == orte*util*compare*name*fields(ORTE*NS*CMP*ALL,
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4847:                                                        (ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4893:                                 ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4894:                                 ORTE*NAME*PRINT(&(cur*peer*ref->proc_name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4924:                             ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4925:                             ORTE*NAME*PRINT(&(drain*msg*ref->proc_name)) ));
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4938:                         ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4939:                         ORTE*NAME*PRINT(&(drain*msg*ref->proc_name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4950:                    ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4951:                    ORTE*NAME*PRINT(&(drain*msg*ref->proc_name)) );
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4969:                    ORTE*NAME*PRINT(ORTE*PROC*MY_NAME) );
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:4980:                    ORTE*NAME*PRINT(ORTE*PROC*MY_NAME) );
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5002:                         ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5031:        if( OPAL*EQUAL == orte*util*compare*name*fields(ORTE*NS*CMP*ALL,
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5032:                                                        (ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5046:                                 ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5047:                                 ORTE*NAME*PRINT(&(cur*peer*ref->proc_name)) ));
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5058:            if ( 0 > ( ret = orte*rml.send*buffer(&(cur*peer*ref->proc*name), buffer, OMPI*CRCP*COORD*BOOKMARK_TAG, 0)) ) {
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5147:                            ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5186:                        ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5220:    orte*process*name*t peer*name;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5229:    peer*name.jobid  = ORTE*PROC*MY*NAME->jobid;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5242:                         ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5243:                         ORTE*NAME*PRINT(&peer_name),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5260:    if ( 0 > ( ret = orte*rml.send*buffer(&peer*name, buffer, OMPI*CRCP*COORD*BOOKMARK_TAG, 0)) ) {
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5263:                    ORTE*NAME*PRINT(&peer_name),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5283:    orte*process*name*t peer*name;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5289:    peer*name.jobid  = ORTE*PROC*MY*NAME->jobid;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5292:    if ( 0 > (ret = orte*rml.recv*buffer*nb(&peer*name,
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5299:                    ORTE*NAME*PRINT(&peer_name),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5317:                                  orte*process*name_t* sender,
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5319:                                  orte*rml*tag_t tag,
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5325:    orte*vpid*t peer_idx;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5350:                         ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5351:                         ORTE*NAME*PRINT(sender),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5415:                        ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5416:                        ORTE*NAME*PRINT(&(peer*ref->proc*name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5477:                        ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5478:                        ORTE*NAME*PRINT(&(peer*ref->proc*name))));
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5551:    if ( 0 > ( ret = orte*rml.send*buffer(&peer*ref->proc*name, buffer,
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5555:                    ORTE*NAME*PRINT(&peer*ref->proc*name),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5571:        exit*status = ORTE*ERROR;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5578:    if ( 0 > (ret = orte*rml.recv*buffer(&peer*ref->proc*name, buffer,
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5582:                    ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5583:                    ORTE*NAME*PRINT(&(peer*ref->proc*name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5669:                        ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5670:                        ORTE*NAME*PRINT(&(peer*ref->proc*name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5690:                        ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5691:                        ORTE*NAME*PRINT(&(peer*ref->proc*name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5702:                             ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5703:                             ORTE*NAME*PRINT(&(peer*ref->proc*name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5720:                        ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5721:                        ORTE*NAME*PRINT(&(peer*ref->proc*name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5746:        exit*status = ORTE*ERROR;
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5753:    if ( 0 > (ret = orte*rml.recv*buffer(&peer*ref->proc*name, buffer, OMPI*CRCP*COORD*BOOKMARK*TAG, 0) ) ) {
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5756:                    ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5757:                    ORTE*NAME*PRINT(&(peer*ref->proc*name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5816:                         ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5817:                         ORTE*NAME*PRINT(&(peer*ref->proc*name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5839:                    ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5840:                    ORTE*NAME*PRINT(&(peer*ref->proc*name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5889:                         ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5890:                         ORTE*NAME*PRINT(&(peer*ref->proc*name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5974:                         ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:5975:                         ORTE*NAME*PRINT(&(peer*ref->proc*name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:6023:                                     ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:6024:                                     ORTE*NAME*PRINT(&(peer*ref->proc*name)) ));
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:6032:                                     ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:6033:                                     ORTE*NAME*PRINT(&(peer*ref->proc*name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:6091:                         ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:6092:                         ORTE*NAME*PRINT(&(peer*ref->proc*name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:6128:                         ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:6129:                         ORTE*NAME*PRINT(&(peer*ref->proc*name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:6162:    if ( 0 > ( ret = orte*rml.send*buffer(&peer*ref->proc*name, buffer, OMPI*CRCP*COORD*BOOKMARK*TAG, 0)) ) {
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:6165:                    ORTE*NAME*PRINT(&peer*ref->proc*name),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:6224:    if( 0 != ORTE*PROC*MY_NAME->vpid ) {
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:6229:            orte_grpcomm.barrier();
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:6250:        orte_grpcomm.barrier();
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:6270:    if( 0 != ORTE*PROC*MY*NAME->vpid && timing*enabled < 3 ) {
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:6472:    if( root*only && orte*process*info.my*name.vpid != 0 ) {
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:6475:        sleep(orte*process*info.my_name.vpid * 2);
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:6480:                ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/crcp/bkmrk/crcp*bkmrk*pml.c:6481:                ORTE*NAME*PRINT(&(peer*ref->proc*name)),
./mca/crcp/bkmrk/crcp*bkmrk*pml.h:230:        orte*process*name*t proc*name;
./mca/crcp/bkmrk/crcp*bkmrk*pml.h:270:        orte*process*name_t peer;
./mca/crcp/bkmrk/crcp*bkmrk*pml.h:311:        orte*process*name*t proc*name;
./mca/crcp/bkmrk/crcp*bkmrk*pml.h:378:        orte*process*name*t proc*name;


# Of course the Dynamic Process Management Interface is heavily integrated into the RTE:
./mca/dpm/base/base.h:70:#if ORTE*DISABLE*FULL_SUPPORT
./mca/dpm/base/base.h:94:int ompi*dpm*base*null*open*port(char *port*name, orte*rml*tag*t given*tag);
./mca/dpm/base/base.h:96:                                  char **hnp*uri, char **rml*uri, orte*rml*tag_t *tag);
./mca/dpm/base/base.h:97:int ompi*dpm*base*null*route*to*port(char *rml*uri, orte*process*name*t *rproc);
./mca/dpm/base/dpm*base*close.c:22:#include "orte/util/show_help.h"
./mca/dpm/base/dpm*base*common*fns.c:224:    orte*jobid*t jobids[OMPI*DPM*BASE*MAXJOBIDS], thisjobid;
./mca/dpm/base/dpm*base*null*fns.c:37:    return OMPI*ERR*NOT*SUPPORTED;
./mca/dpm/base/dpm*base*null*fns.c:51:    return OMPI*ERR*NOT*SUPPORTED;
./mca/dpm/base/dpm*base*null*fns.c:69:int ompi*dpm*base*null*open*port(char *port*name, orte*rml*tag*t given_tag)
./mca/dpm/base/dpm*base*null*fns.c:71:    return OMPI*ERR*NOT*SUPPORTED;
./mca/dpm/base/dpm*base*null*fns.c:75:                                  char **hnp*uri, char **rml*uri, orte*rml*tag*t *tag)
./mca/dpm/base/dpm*base*null*fns.c:77:    return OMPI*ERR*NOT*SUPPORTED;
./mca/dpm/base/dpm*base*null*fns.c:80:int ompi*dpm*base*null*route*to*port(char *rml*uri, orte*process*name_t *rproc)
./mca/dpm/base/dpm*base*null*fns.c:82:    return OMPI*ERR*NOT*SUPPORTED;
./mca/dpm/base/dpm*base*null*fns.c:87:    return OMPI*ERR*NOT*SUPPORTED;
./mca/dpm/base/dpm*base*open.c:22:#include "orte/util/show_help.h"
./mca/dpm/base/dpm*base*open.c:25:#include "orte/util/show_help.h"
./mca/dpm/base/dpm*base*select.c:22:#include "orte/util/show_help.h"
./mca/dpm/dpm.h:42:#define OMPI*RML*TAG*INVALID                        ORTE*RML*TAG*INVALID
./mca/dpm/dpm.h:44:#define OMPI*RML*TAG*BASE                           ORTE*RML*TAG*MAX
./mca/dpm/dpm.h:118:typedef int (*ompi*dpm*base*module*open*port*fn*t)(char *port*name, orte*rml*tag_t tag);
./mca/dpm/dpm.h:125:                                                      orte*rml*tag_t *tag);
./mca/dpm/dpm.h:131:typedef int (*ompi*dpm*base*module*route*to*port*t)(char *rml*uri, orte*process*name_t *rproc);
./mca/dpm/orte/dpm*orte.c:28:#include "orte/util/show*help.h"
./mca/dpm/orte/dpm_orte.c:33:#include "orte/mca/errmgr/errmgr.h"
./mca/dpm/orte/dpm_orte.c:34:#include "orte/mca/grpcomm/grpcomm.h"
./mca/dpm/orte/dpm_orte.c:35:#include "orte/mca/plm/plm.h"
./mca/dpm/orte/dpm_orte.c:36:#include "orte/mca/rml/rml.h"
./mca/dpm/orte/dpm*orte.c:37:#include "orte/mca/rml/base/rml*contact.h"
./mca/dpm/orte/dpm_orte.c:38:#include "orte/mca/routed/routed.h"
./mca/dpm/orte/dpm*orte.c:39:#include "orte/util/name*fns.h"
./mca/dpm/orte/dpm*orte.c:40:#include "orte/runtime/orte*globals.h"
./mca/dpm/orte/dpm*orte.c:41:#include "orte/runtime/orte*data_server.h"
./mca/dpm/orte/dpm*orte.c:42:#include "orte/runtime/orte*wait.h"
./mca/dpm/orte/dpm*orte.c:51:#include "dpm*orte.h"
./mca/dpm/orte/dpm*orte.c:55:static orte*rml*tag*t next_tag;
./mca/dpm/orte/dpm*orte.c:58:static orte*process*name*t carport;
./mca/dpm/orte/dpm*orte.c:61:static void recv*cb(int status, orte*process*name_t* sender,
./mca/dpm/orte/dpm*orte.c:63:                    orte*rml*tag*t tag, void *cbdata);
./mca/dpm/orte/dpm*orte.c:78:static int open*port(char *port*name, orte*rml*tag*t given_tag);
./mca/dpm/orte/dpm*orte.c:80:                           orte*rml*tag*t *tag);
./mca/dpm/orte/dpm*orte.c:81:static int route*to*port(char *rml*uri, orte*process*name_t *rproc);
./mca/dpm/orte/dpm*orte.c:88:ompi*dpm*base*module*t ompi*dpm*orte*module = {
./mca/dpm/orte/dpm*orte.c:120:    orte*std*cntr*t num_vals;
./mca/dpm/orte/dpm*orte.c:121:    orte*std*cntr*t rnamebuflen = 0;
./mca/dpm/orte/dpm*orte.c:128:    orte*process*name*t port;
./mca/dpm/orte/dpm*orte.c:129:    orte*rml*tag*t tag=ORTE*RML*TAG_INVALID;
./mca/dpm/orte/dpm*orte.c:137:                         "%s dpm:orte:connect*accept with port %s %s",
./mca/dpm/orte/dpm*orte.c:138:                         ORTE*NAME*PRINT(ORTE*PROC*MY*NAME),
./mca/dpm/orte/dpm*orte.c:154:        if (ORTE*SUCCESS != (rc = parse*port*name(port*string, &hnp*uri, &rml_uri, &tag))) {
./mca/dpm/orte/dpm*orte.c:155:            ORTE*ERROR_LOG(rc);
./mca/dpm/orte/dpm*orte.c:159:        if (ORTE*SUCCESS != (rc = orte*rml*base*parse*uris(rml_uri, &port, NULL))) {
./mca/dpm/orte/dpm*orte.c:160:            ORTE*ERROR_LOG(rc);
./mca/dpm/orte/dpm*orte.c:165:        if (ORTE*SUCCESS != (rc = route*to*port(hnp_uri, &port))) {
./mca/dpm/orte/dpm*orte.c:166:            ORTE*ERROR_LOG(rc);
./mca/dpm/orte/dpm*orte.c:185:        if (ORTE*SUCCESS != (rc = opal*dss.pack(nbuf, &size, 1, OPAL*INT))) {
./mca/dpm/orte/dpm*orte.c:186:            ORTE*ERROR_LOG(rc);
./mca/dpm/orte/dpm*orte.c:199:                                 "%s dpm:orte:connect*accept adding %s to proc list",
./mca/dpm/orte/dpm*orte.c:200:                                 ORTE*NAME*PRINT(ORTE*PROC*MY*NAME),
./mca/dpm/orte/dpm*orte.c:201:                                 ORTE*NAME*PRINT(&proc*list[i]->proc_name)));
./mca/dpm/orte/dpm*orte.c:218:                                 "%s dpm:orte:connect*accept sending first to %s",
./mca/dpm/orte/dpm*orte.c:219:                                 ORTE*NAME*PRINT(ORTE*PROC*MY*NAME),
./mca/dpm/orte/dpm*orte.c:220:                                 ORTE*NAME_PRINT(&port)));
./mca/dpm/orte/dpm*orte.c:221:            rc = orte*rml.send_buffer(&port, nbuf, tag, 0);
./mca/dpm/orte/dpm*orte.c:224:                                 "%s dpm:orte:connect*accept waiting for response",
./mca/dpm/orte/dpm*orte.c:225:                                 ORTE*NAME*PRINT(ORTE*PROC*MY*NAME)));
./mca/dpm/orte/dpm*orte.c:227:            rc = orte*rml.recv*buffer*nb(ORTE*NAME*WILDCARD, tag,
./mca/dpm/orte/dpm*orte.c:228:                                         ORTE*RML*NON*PERSISTENT, recv_cb, NULL);
./mca/dpm/orte/dpm*orte.c:230:            ORTE*PROGRESSED*WAIT(recv*completed, 0, 1);
./mca/dpm/orte/dpm*orte.c:232:                                 "%s dpm:orte:connect*accept got data from %s",
./mca/dpm/orte/dpm*orte.c:233:                                 ORTE*NAME*PRINT(ORTE*PROC*MY*NAME),
./mca/dpm/orte/dpm*orte.c:234:                                 ORTE*NAME_PRINT(&carport)));
./mca/dpm/orte/dpm*orte.c:238:                                 "%s dpm:orte:connect*accept recving first",
./mca/dpm/orte/dpm*orte.c:239:                                 ORTE*NAME*PRINT(ORTE*PROC*MY*NAME)));
./mca/dpm/orte/dpm*orte.c:242:            rc = orte*rml.recv*buffer*nb(ORTE*NAME*WILDCARD, tag,
./mca/dpm/orte/dpm*orte.c:243:                                         ORTE*RML*NON*PERSISTENT, recv_cb, NULL);
./mca/dpm/orte/dpm*orte.c:245:            ORTE*PROGRESSED*WAIT(recv*completed, 0, 1);
./mca/dpm/orte/dpm*orte.c:248:                                 "%s dpm:orte:connect*accept sending info to %s",
./mca/dpm/orte/dpm*orte.c:249:                                 ORTE*NAME*PRINT(ORTE*PROC*MY*NAME),
./mca/dpm/orte/dpm*orte.c:250:                                 ORTE*NAME_PRINT(&carport)));
./mca/dpm/orte/dpm*orte.c:251:            rc = orte*rml.send_buffer(&carport, nbuf, tag, 0);
./mca/dpm/orte/dpm*orte.c:254:        if (ORTE*SUCCESS != (rc = opal_dss.unload(cabuf, &rnamebuf, &rnamebuflen))) {
./mca/dpm/orte/dpm*orte.c:255:            ORTE*ERROR_LOG(rc);
./mca/dpm/orte/dpm*orte.c:269:                         "%s dpm:orte:connect*accept bcast buffer length",
./mca/dpm/orte/dpm*orte.c:270:                         ORTE*NAME*PRINT(ORTE*PROC*MY*NAME)));
./mca/dpm/orte/dpm*orte.c:293:                         "%s dpm:orte:connect*accept bcast proc list",
./mca/dpm/orte/dpm*orte.c:294:                         ORTE*NAME*PRINT(ORTE*PROC*MY*NAME)));
./mca/dpm/orte/dpm*orte.c:305:    if ( ORTE*SUCCESS != ( rc = opal_dss.load(nrbuf, rnamebuf, rnamebuflen))) {
./mca/dpm/orte/dpm*orte.c:306:        ORTE*ERROR_LOG(rc);
./mca/dpm/orte/dpm*orte.c:311:    if (ORTE*SUCCESS != (rc = opal*dss.unpack(nrbuf, &rsize, &num*vals, OPAL_INT))) {
./mca/dpm/orte/dpm*orte.c:312:        ORTE*ERROR_LOG(rc);
./mca/dpm/orte/dpm*orte.c:322:                         "%s dpm:orte:connect*accept unpacked %d new procs",
./mca/dpm/orte/dpm*orte.c:323:                         ORTE*NAME*PRINT(ORTE*PROC*MY*NAME), new*proc*len));
./mca/dpm/orte/dpm*orte.c:329:        orte*namelist_t *name;
./mca/dpm/orte/dpm*orte.c:335:                name = OBJ*NEW(orte*namelist*t);
./mca/dpm/orte/dpm*orte.c:339:                                     "%s dpm:orte:connect*accept send first adding %s to allgather list",
./mca/dpm/orte/dpm*orte.c:340:                                     ORTE*NAME*PRINT(ORTE*PROC*MY*NAME),
./mca/dpm/orte/dpm*orte.c:341:                                     ORTE*NAME_PRINT(&name->name)));
./mca/dpm/orte/dpm*orte.c:344:                name = OBJ*NEW(orte*namelist*t);
./mca/dpm/orte/dpm*orte.c:348:                                     "%s dpm:orte:connect*accept send first adding %s to allgather list",
./mca/dpm/orte/dpm*orte.c:349:                                     ORTE*NAME*PRINT(ORTE*PROC*MY*NAME),
./mca/dpm/orte/dpm*orte.c:350:                                     ORTE*NAME_PRINT(&name->name)));
./mca/dpm/orte/dpm*orte.c:355:                name = OBJ*NEW(orte*namelist*t);
./mca/dpm/orte/dpm*orte.c:359:                                     "%s dpm:orte:connect*accept recv first adding %s to allgather list",
./mca/dpm/orte/dpm*orte.c:360:                                     ORTE*NAME*PRINT(ORTE*PROC*MY*NAME),
./mca/dpm/orte/dpm*orte.c:361:                                     ORTE*NAME_PRINT(&name->name)));
./mca/dpm/orte/dpm*orte.c:364:                name = OBJ*NEW(orte*namelist*t);
./mca/dpm/orte/dpm*orte.c:368:                                     "%s dpm:orte:connect*accept recv first adding %s to allgather list",
./mca/dpm/orte/dpm*orte.c:369:                                     ORTE*NAME*PRINT(ORTE*PROC*MY*NAME),
./mca/dpm/orte/dpm*orte.c:370:                                     ORTE*NAME_PRINT(&name->name)));
./mca/dpm/orte/dpm*orte.c:375:        if (OMPI*SUCCESS != (rc = orte*grpcomm.modex(&all*procs))) {
./mca/dpm/orte/dpm*orte.c:376:            ORTE*ERROR_LOG(rc);
./mca/dpm/orte/dpm*orte.c:499:    orte*job_t *jdata;
./mca/dpm/orte/dpm*orte.c:500:    orte*app*context*t *app;
./mca/dpm/orte/dpm*orte.c:528:    jdata = OBJ*NEW(orte*job*t);
./mca/dpm/orte/dpm*orte.c:533:        app = OBJ*NEW(orte*app*context_t);
./mca/dpm/orte/dpm*orte.c:535:            ORTE*ERROR*LOG(ORTE*ERR*OUT*OF_RESOURCE);
./mca/dpm/orte/dpm*orte.c:538:            return ORTE*ERR*OUT*OF_RESOURCE;
./mca/dpm/orte/dpm*orte.c:548:            ORTE*ERROR*LOG(ORTE*ERR*OUT*OF_RESOURCE);
./mca/dpm/orte/dpm*orte.c:551:            return ORTE*ERR*OUT*OF_RESOURCE;
./mca/dpm/orte/dpm*orte.c:572:            ORTE*ERROR*LOG(ORTE*ERR*OUT*OF_RESOURCE);
./mca/dpm/orte/dpm*orte.c:575:            return ORTE*ERR*OUT*OF_RESOURCE;
./mca/dpm/orte/dpm*orte.c:594:            ORTE*ERROR*LOG(ORTE*ERR*OUT*OF_RESOURCE);
./mca/dpm/orte/dpm*orte.c:597:            return ORTE*ERR*OUT*OF_RESOURCE;
./mca/dpm/orte/dpm_orte.c:632:             * behavior as --prefix option to orterun)
./mca/dpm/orte/dpm_orte.c:647:             * the specified app is to be launched by the local orted as a
./mca/dpm/orte/dpm*orte.c:652:                jdata->controls |= ORTE*JOB*CONTROL*LOCAL_SPAWN;
./mca/dpm/orte/dpm*orte.c:660:                jdata->controls |= ORTE*JOB*CONTROL*NON*ORTE*JOB;
./mca/dpm/orte/dpm*orte.c:669:                    jdata->stdin*target = ORTE*VPID*WILDCARD;
./mca/dpm/orte/dpm*orte.c:671:                    jdata->stdin*target = ORTE*VPID*INVALID;
./mca/dpm/orte/dpm*orte.c:682:                ORTE*ERROR_LOG(rc);
./mca/dpm/orte/dpm*orte.c:696:    rc = orte*plm.spawn(jdata);
./mca/dpm/orte/dpm*orte.c:699:    if (ORTE*SUCCESS != rc) {
./mca/dpm/orte/dpm*orte.c:700:        ORTE*ERROR_LOG(rc);
./mca/dpm/orte/dpm*orte.c:733:static int open*port(char *port*name, orte*rml*tag*t given_tag)
./mca/dpm/orte/dpm*orte.c:741:    if (NULL == orte*process*info.my*hnp_uri) {
./mca/dpm/orte/dpm*orte.c:742:        rc = ORTE*ERR*NOT*AVAILABLE;
./mca/dpm/orte/dpm*orte.c:743:        ORTE*ERROR_LOG(rc);
./mca/dpm/orte/dpm*orte.c:747:    if (NULL == (rml*uri = orte*rml.get*contact_info())) {
./mca/dpm/orte/dpm*orte.c:748:        rc = ORTE*ERROR;
./mca/dpm/orte/dpm*orte.c:749:        ORTE*ERROR_LOG(rc);
./mca/dpm/orte/dpm*orte.c:753:    if (ORTE*RML*TAG*INVALID == given_tag) {
./mca/dpm/orte/dpm*orte.c:761:    len = strlen(orte*process*info.my*hnp*uri) + strlen(rml*uri) + strlen(tag);
./mca/dpm/orte/dpm*orte.c:770:    snprintf(port*name, MPI*MAX*PORT*NAME, "%s+%s:%s", orte*process*info.my*hnp*uri, rml*uri, tag);
./mca/dpm/orte/dpm*orte.c:788:    orte*message*event*t *mev = (orte*message*event_t*)data;
./mca/dpm/orte/dpm*orte.c:793:static void recv*ack(int status, orte*process*name_t* sender,
./mca/dpm/orte/dpm*orte.c:794:                     opal*buffer*t* buffer, orte*rml*tag*t tag,
./mca/dpm/orte/dpm*orte.c:806:    ORTE*MESSAGE*EVENT(sender, buffer, tag, release*ack);    
./mca/dpm/orte/dpm*orte.c:809:static int route*to*port(char *rml*uri, orte*process*name_t *rproc)
./mca/dpm/orte/dpm*orte.c:812:    orte*rml*cmd*flag*t cmd = ORTE*RML*UPDATE*CMD;    
./mca/dpm/orte/dpm*orte.c:818:    if (ORTE*JOB*FAMILY(rproc->jobid) == ORTE*JOB*FAMILY(ORTE*PROC*MY*NAME->jobid)) {
./mca/dpm/orte/dpm*orte.c:821:                             ORTE*NAME*PRINT(ORTE*PROC*MY*NAME)));
./mca/dpm/orte/dpm*orte.c:824:        if (ORTE*SUCCESS != (rc = orte*rml.set*contact*info(rml*uri))) {
./mca/dpm/orte/dpm*orte.c:825:            ORTE*ERROR_LOG(rc);
./mca/dpm/orte/dpm*orte.c:828:        if (ORTE*SUCCESS != (rc = orte*routed.update*route(rproc, rproc))) {
./mca/dpm/orte/dpm*orte.c:829:            ORTE*ERROR_LOG(rc);
./mca/dpm/orte/dpm*orte.c:843:    opal*dss.pack(&route, &cmd, 1, ORTE*RML*CMD);
./mca/dpm/orte/dpm*orte.c:850:                         ORTE*NAME*PRINT(ORTE*PROC*MY*NAME),
./mca/dpm/orte/dpm*orte.c:851:                         ORTE*NAME_PRINT(rproc),
./mca/dpm/orte/dpm*orte.c:852:                         ORTE*NAME*PRINT(ORTE*PROC*MY*HNP)));
./mca/dpm/orte/dpm*orte.c:854:    if (0 > (rc = orte*rml.send*buffer(ORTE*PROC*MY*HNP, &route,
./mca/dpm/orte/dpm*orte.c:855:                                       ORTE*RML*TAG*RML*INFO*UPDATE, 0))) {
./mca/dpm/orte/dpm*orte.c:856:        ORTE*ERROR_LOG(rc);
./mca/dpm/orte/dpm*orte.c:865:    rc = orte*rml.recv*buffer*nb(ORTE*NAME*WILDCARD, ORTE*RML*TAG*UPDATE*ROUTE_ACK,
./mca/dpm/orte/dpm*orte.c:866:                                 ORTE*RML*NON*PERSISTENT, recv_ack, NULL);
./mca/dpm/orte/dpm*orte.c:868:    ORTE*PROGRESSED*WAIT(ack*recvd, 0, 1);
./mca/dpm/orte/dpm*orte.c:873:                         ORTE*NAME*PRINT(ORTE*PROC*MY*NAME)));
./mca/dpm/orte/dpm*orte.c:884:                           orte*rml*tag*t *ptag)
./mca/dpm/orte/dpm*orte.c:895:        rc = ORTE*ERR*NOT*FOUND;
./mca/dpm/orte/dpm*orte.c:908:        rc = ORTE*ERR*NOT*FOUND;
./mca/dpm/orte/dpm*orte.c:920:    return ORTE*SUCCESS;
./mca/dpm/orte/dpm*orte.c:956:                         "%s dpm:orte:dyn*init with port %s",
./mca/dpm/orte/dpm*orte.c:957:                         ORTE*NAME*PRINT(ORTE*PROC*MY*NAME),
./mca/dpm/orte/dpm*orte.c:997:static void recv*cb(int status, orte*process*name_t* sender,
./mca/dpm/orte/dpm*orte.c:999:                    orte*rml*tag*t tag, void *cbdata)
./mca/dpm/orte/dpm*orte.c:1010:    ORTE*MESSAGE*EVENT(sender, buffer, tag, process*cb);
./mca/dpm/orte/dpm*orte.c:1016:    orte*message*event*t *mev = (orte*message*event_t*)data;
./mca/dpm/orte/dpm*orte*component.c:22:#include "dpm_orte.h"
./mca/dpm/orte/dpm*orte*component.c:24:static int dpm*orte*component_open(void);
./mca/dpm/orte/dpm*orte*component.c:25:static int dpm*orte*component_close(void);
./mca/dpm/orte/dpm*orte*component.c:26:static int dpm*orte*component*query(mca*base*module*t **module, int *priority);
./mca/dpm/orte/dpm*orte*component.c:28:ompi*dpm*base*component*t mca*dpm*orte_component = {
./mca/dpm/orte/dpm*orte*component.c:35:      "orte", /* MCA component name */
./mca/dpm/orte/dpm*orte*component.c:39:      dpm*orte*component_open,  /* component open */
./mca/dpm/orte/dpm*orte*component.c:40:      dpm*orte*component_close, /* component close */
./mca/dpm/orte/dpm*orte*component.c:41:      dpm*orte*component_query  /* component query */
./mca/dpm/orte/dpm*orte*component.c:50:int dpm*orte*component_open(void)
./mca/dpm/orte/dpm*orte*component.c:55:int dpm*orte*component_close(void)
./mca/dpm/orte/dpm*orte*component.c:60:static int dpm*orte*component*query(mca*base*module*t **module, int *priority)
./mca/dpm/orte/dpm*orte*component.c:63:    *module = (mca*base*module*t *) &ompi*dpm*orte*module;
./mca/dpm/orte/dpm*orte*component.c:64:    return ORTE_SUCCESS;
./mca/dpm/orte/dpm*orte.h:19:#ifndef OMPI*DPM*ORTE*H
./mca/dpm/orte/dpm*orte.h:20:#define OMPI*DPM*ORTE*H
./mca/dpm/orte/dpm_orte.h:24:#include "orte/types.h"
./mca/dpm/orte/dpm*orte.h:31:extern ompi*dpm*base*module*t ompi*dpm*orte*module;
./mca/dpm/orte/dpm*orte.h:33:OMPI*MODULE*DECLSPEC extern ompi*dpm*base*component*t mca*dpm*orte*component;


./mca/io/base/io*base*delete.c:30:#include "orte/util/show_help.h"
./mca/io/base/io*base*file*select.c:29:#include "orte/util/show*help.h"
./mca/io/base/io*base*find*available.c:28:#include "orte/util/show*help.h"
./mca/io/base/io*base*open.c:24:#include "orte/util/show_help.h"
./mca/io/base/io*base*open.c:29:#include "orte/util/show_help.h"


./mca/mpool/rdma/mpool*rdma*module.c:27:#include "orte/util/proc_info.h"
./mca/mpool/rdma/mpool*rdma*module.c:28:#include "orte/util/name_fns.h"
./mca/mpool/rdma/mpool*rdma*module.c:29:#include "orte/runtime/orte_globals.h"
./mca/mpool/rdma/mpool*rdma*module.c:443:                ORTE*NAME*PRINT(ORTE*PROC*MY_NAME),
./mca/mpool/sm/mpool*sm*component.c:32:#include "orte/util/proc_info.h"
./mca/mpool/sm/mpool*sm*component.c:274:                    orte*process*info.job*session*dir,                                   <<<< Probably easy
./mca/mpool/sm/mpool*sm*component.c:275:                    orte*process*info.nodename );                                        <<<< Probably easy
./mca/mtl/base/mtl*base*component.c:23:#include "orte/util/show_help.h"
./mca/mtl/base/mtl*base*component.c:25:#include "orte/util/show_help.h"
./mca/mtl/mx/mtl*mx*component.c:23:#include "orte/util/show_help.h"
./mca/mtl/mx/mtl*mx*endpoint.c:24:#include "orte/util/show_help.h"
./mca/mtl/portals/mtl*portals*component.c:23:#include "orte/util/show_help.h" 
./mca/mtl/portals/mtl*portals*recv*short.c:23:#include "orte/util/show*help.h"
./mca/mtl/portals/mtl*portals*send*short.c:21:#include "orte/util/show*help.h"

# WHAT THE HECK????
./mca/mtl/psm/mtl*psm.c:91:    generated*key = getenv("OMPI*MCA*orte*precondition*transports");                        <<<< What's this env-var? Why do we do it this way???
./mca/mtl/psm/mtl*psm.c:97:        opal*output(0, "Error obtaining unique transport key from ORTE "
./mca/mtl/psm/mtl*psm.c:98:                       "(orte*precondition_transpots %s the environment)\n", 
./mca/mtl/psm/mtl*psm*component.c:24:#include "orte/util/show_help.h"
./mca/mtl/psm/mtl*psm*endpoint.c:25:#include "orte/mca/oob/base/base.h"
./mca/mtl/psm/mtl*psm*endpoint.c:26:#include "orte/mca/rml/rml.h"
./mca/mtl/psm/mtl*psm*endpoint.c:27:#include "orte/mca/errmgr/errmgr.h"
./mca/mtl/psm/mtl*psm*endpoint.c:28:#include "orte/util/show_help.h"
./mca/op/base/op*base*find*available.c:33:#include "orte/util/show*help.h"
./mca/op/base/op*base*op*select.c:38:#include "orte/util/show*help.h"
./mca/osc/base/osc*base*open.c:24:#include "orte/util/show_help.h"
./mca/osc/osc.h:65: * @retval ORTE_SUCCESS Component successfully initialized                                                    <<<< Why an ORTE-error?
./mca/osc/osc.h:66: * @retval ORTE_ERROR   An unspecified error occurred
./mca/osc/osc.h:80: * @retval ORTE_SUCCESS Component successfully finalized
./mca/osc/osc.h:81: * @retval ORTE_ERROR   An unspecified error occurred
./mca/osc/osc.h:132: * @retval ORTE_SUCCESS Component successfully selected
./mca/osc/osc.h:133: * @retval ORTE_ERROR   An unspecified error occurred
./mca/osc/osc.h:180: * @retval ORTE_SUCCESS Component successfully selected
./mca/osc/osc.h:181: * @retval ORTE_ERROR   An unspecified error occurred





./mca/osc/pt2pt/osc*pt2pt*data*move.c:26:#include "orte/util/show*help.h"                                                        <<<< Not necessary??
./mca/osc/rdma/osc*rdma*data*move.c:27:#include "orte/util/show*help.h"
./mca/pml/base/pml*base*open.c:29:#include "orte/util/show_help.h"
./mca/pml/base/pml*base*open.c:31:#include "orte/util/show_help.h"
./mca/pml/base/pml*base*select.c:23:#include "orte/util/show_help.h"                                                             <<<< Required here
./mca/pml/base/pml*base*select.c:29:#include "orte/mca/errmgr/errmgr.h"
./mca/pml/base/pml*base*select.c:30:#include "orte/util/name_fns.h"
./mca/pml/base/pml*base*select.c:31:#include "orte/runtime/orte_globals.h"
./mca/pml/base/pml*base*select.c:170:        orte*show*help("help-mca-base.txt", "find-available:none-found", true, "pml");
./mca/pml/base/pml*base*select.c:177:            orte*errmgr.abort(1, "PML %s cannot be selected", tmp*val);
./mca/pml/base/pml*base*select.c:180:            orte_errmgr.abort(2, "No pml component available.  This shouldn't happen.");
./mca/pml/base/pml*base*select.c:296:    if (modex*reqd && 0 == ORTE*PROC*MY*NAME->vpid) {
./mca/pml/base/pml*base*select.c:343:    if (0 == ORTE*PROC*MY_NAME->vpid) {
./mca/pml/base/pml*base*select.c:380:                        ORTE*NAME*PRINT(&ompi*proc*local()->proc_name),
./mca/pml/base/pml*base*select.c:381:                        my*pml, ORTE*NAME*PRINT(&procs[0]->proc*name),
./mca/pml/base/pml*base*select.c:386:                        ORTE*NAME*PRINT(&ompi*proc*local()->proc_name),
./mca/pml/base/pml*base*select.c:387:                        my*pml, ORTE*NAME*PRINT(&procs[0]->proc*name),
./mca/pml/crcpw/pml*crcpw*component.c:23:#include "orte/util/show_help.h"                                                        <<<< Not necessary??
./mca/pml/crcpw/pml*crcpw*module.c:30:#include "orte/mca/errmgr/errmgr.h"
./mca/pml/dr/pml*dr.c:37:#include "orte/util/name*fns.h"
./mca/pml/dr/pml*dr.c:38:#include "orte/runtime/orte*globals.h"
./mca/pml/dr/pml_dr.c:39:#include "orte/mca/errmgr/errmgr.h"
./mca/pml/dr/pml*dr.c:171:            return OMPI*ERR*NOT*SUPPORTED;
./mca/pml/dr/pml*dr.c:237:        if(orte*util*compare*name*fields(ORTE*NS*CMP*ALL,
./mca/pml/dr/pml*dr.c:238:                           ORTE*PROC*MY*NAME,
./mca/pml/dr/pml*dr*recvfrag.c:40:#include "orte/mca/errmgr/errmgr.h"
./mca/pml/dr/pml*dr*recvfrag.c:211:                        orte_errmgr.abort(-1, NULL);
./mca/pml/dr/pml*dr*recvfrag.c:244:                    orte_errmgr.abort(-1, NULL);
./mca/pml/dr/pml*dr*recvfrag.c:293:                    orte_errmgr.abort(-1, NULL);
./mca/pml/dr/pml*dr*recvreq.c:30:#include "orte/mca/errmgr/errmgr.h"
./mca/pml/dr/pml*dr*sendreq.c:30:#include "orte/mca/errmgr/errmgr.h" 
./mca/pml/dr/pml*dr*sendreq.c:123:            orte_errmgr.abort(-1, NULL);
./mca/pml/dr/pml*dr*vfrag.c:23:#include "orte/mca/errmgr/errmgr.h"
./mca/pml/dr/pml*dr*vfrag.c:171:        orte_errmgr.abort(-1, NULL);
./mca/pml/ob1/pml_ob1.c:41:#include "orte/mca/errmgr/errmgr.h"
./mca/pml/ob1/pml_ob1.c:42:#include "orte/mca/grpcomm/grpcomm.h"
./mca/pml/ob1/pml*ob1.c:43:#include "orte/runtime/orte*globals.h"
./mca/pml/ob1/pml_ob1.c:47:#include "orte/mca/rml/rml.h"
./mca/pml/ob1/pml*ob1.c:549:    orte*errmgr.abort(-1, NULL);
./mca/pml/ob1/pml*ob1.c:567:            orte*grpcomm.barrier();
./mca/pml/ob1/pml*ob1.c:578:                orte*grpcomm.barrier();
./mca/pml/ob1/pml*ob1.c:622:         *    orte*grpcomm.purge*proc*attrs();                                                  !!!!!! Why in comment???
./mca/pml/ob1/pml*ob1.c:665:            /* JJH Cannot barrier here due to progress engine -- orte*grpcomm.barrier();*/      !!!!!!
./mca/pml/ob1/pml*ob1.c:672:                orte*grpcomm.barrier();
./mca/pml/ob1/pml*ob1.c:682:            if (OMPI*SUCCESS != (ret = orte_grpcomm.modex(NULL))) {                             !!!!!!
./mca/pml/ob1/pml*ob1.c:699:            if (OMPI*SUCCESS != (ret = orte_grpcomm.barrier())) {
./mca/pml/ob1/pml*ob1.c:715:                orte*grpcomm.barrier();
./mca/pml/ob1/pml*ob1.c:728:        if (OMPI*SUCCESS != (ret = orte_grpcomm.modex(NULL))) {
./mca/pml/ob1/pml*ob1.c:745:        if (OMPI*SUCCESS != (ret = orte_grpcomm.barrier())) {
./mca/pml/ob1/pml*ob1*endpoint.h:24:#include "orte/util/show_help.h"                                                        <<<<< Not necessary!!!
./mca/pml/ob1/pml*ob1*rdma.c:24:#include "orte/util/proc_info.h"
./mca/pml/ob1/pml*ob1*rdma.c:28:#include "orte/types.h"
./mca/pml/ob1/pml*ob1*recvreq.c:32:#include "orte/mca/errmgr/errmgr.h"
./mca/pml/ob1/pml*ob1*recvreq.c:331:        ORTE*ERROR*LOG(status);                                                         <<<<< Why ORTE*ERROR*log?
./mca/pml/ob1/pml*ob1*recvreq.c:332:        orte_errmgr.abort(-1, NULL);
./mca/pml/ob1/pml*ob1*recvreq.c:398:            ORTE*ERROR*LOG(rc);
./mca/pml/ob1/pml*ob1*recvreq.c:399:            orte_errmgr.abort(-1, NULL);
./mca/pml/ob1/pml*ob1*recvreq.c:499:         ORTE*ERROR*LOG(rc);
./mca/pml/ob1/pml*ob1*recvreq.c:500:         orte_errmgr.abort(-1, NULL);
./mca/pml/ob1/pml*ob1*recvreq.c:522:        orte_errmgr.abort(-1, NULL);
./mca/pml/ob1/pml*ob1*sendreq.c:26:#include "orte/mca/errmgr/errmgr.h"
./mca/pml/ob1/pml*ob1*sendreq.c:212:        orte_errmgr.abort(-1, NULL);
./mca/pml/ob1/pml*ob1*sendreq.c:256:        orte_errmgr.abort(-1, NULL);
./mca/pml/ob1/pml*ob1*sendreq.c:333:        orte_errmgr.abort(-1, NULL);
./mca/pml/ob1/pml*ob1*sendreq.c:1130:        ORTE*ERROR*LOG(status);
./mca/pml/ob1/pml*ob1*sendreq.c:1131:        orte_errmgr.abort(-1, NULL);
./mca/pml/ob1/pml*ob1*sendreq.c:1214:            ORTE*ERROR*LOG(rc);
./mca/pml/ob1/pml*ob1*sendreq.c:1215:            orte_errmgr.abort(-1, NULL);
./mca/pml/ob1/pml*ob1*sendreq.c:1245:        ORTE*ERROR*LOG(rc);
./mca/pml/ob1/pml*ob1*sendreq.c:1246:        orte_errmgr.abort(-1, NULL);
./mca/pml/v/mca/vprotocol/pessimist/vprotocol*pessimist*eventlog.c:14:#include "orte/mca/rml/rml.h"
./mca/pml/v/mca/vprotocol/pessimist/vprotocol*pessimist*eventlog.c:15:#include "orte/mca/rml/base/rml_contact.h"
./mca/pml/v/mca/vprotocol/pessimist/vprotocol*pessimist*eventlog.c:16:#include "orte/mca/errmgr/errmgr.h"
./mca/pml/v/mca/vprotocol/pessimist/vprotocol*pessimist*eventlog.c:25:    orte*process*name*t el*proc;
./mca/pml/v/mca/vprotocol/pessimist/vprotocol*pessimist*eventlog.c:27:    orte*rml*tag*t el*tag;
./mca/pml/v/mca/vprotocol/pessimist/vprotocol*pessimist*eventlog.c:33:    if (ORTE*SUCCESS != (rc = ompi*dpm.parse*port(port, &hnp*uri, &rml*uri, &el*tag))) {
./mca/pml/v/mca/vprotocol/pessimist/vprotocol*pessimist*eventlog.c:34:        ORTE*ERROR*LOG(rc);
./mca/pml/v/mca/vprotocol/pessimist/vprotocol*pessimist*eventlog.c:38:    if (ORTE*SUCCESS != (rc = orte*rml*base*parse*uris(rml*uri, &el_proc, NULL))) {
./mca/pml/v/mca/vprotocol/pessimist/vprotocol*pessimist*eventlog.c:39:        ORTE*ERROR*LOG(rc);
./mca/pml/v/mca/vprotocol/pessimist/vprotocol*pessimist*eventlog.c:44:    if (ORTE*SUCCESS != (rc = ompi*dpm.route*to*port(hnp*uri, &el*proc))) {
./mca/pml/v/mca/vprotocol/pessimist/vprotocol*pessimist*eventlog.c:45:        ORTE*ERROR*LOG(rc);
./mca/pml/v/mca/vprotocol/pessimist/vprotocol*pessimist*eventlog.c:54:    rc = orte*rml.send*buffer(&el*proc, &buffer, el*tag+1, 0);
./mca/pml/v/mca/vprotocol/pessimist/vprotocol*pessimist*eventlog.c:56:        ORTE*ERROR*LOG(rc);
./mca/pml/v/mca/vprotocol/pessimist/vprotocol*pessimist*eventlog.c:64:        ORTE*ERROR*LOG(rc);
./mca/pml/v/mca/vprotocol/pessimist/vprotocol*pessimist*sender*based.c:25:#include "orte/util/proc*info.h"
./mca/pml/v/mca/vprotocol/pessimist/vprotocol*pessimist*sender*based.c:144:    asprintf(&path, "%s"OPAL*PATH*SEP"%s", orte*process*info.proc*session_dir, 
./mca/pml/v/pml*v*output.c:13:#include "orte/util/show_help.h"
./mca/pml/v/pml*v*output.h:14:#include "orte/util/show_help.h"
./mca/pubsub/base/pubsub*base*close.c:22:#include "orte/util/show_help.h"
./mca/pubsub/base/pubsub*base*open.c:22:#include "orte/util/show_help.h"
./mca/pubsub/base/pubsub*base*open.c:25:#include "orte/util/show_help.h"                                                     <<<< TWICE EVEN!!!
./mca/pubsub/base/pubsub*base*select.c:22:#include "orte/util/show_help.h"
./mca/pubsub/orte/pubsub*orte.c:27:#include "orte/util/show*help.h"
./mca/pubsub/orte/pubsub_orte.c:32:#include "orte/mca/errmgr/errmgr.h"
./mca/pubsub/orte/pubsub_orte.c:33:#include "orte/mca/grpcomm/grpcomm.h"
./mca/pubsub/orte/pubsub_orte.c:34:#include "orte/mca/plm/plm.h"
./mca/pubsub/orte/pubsub_orte.c:35:#include "orte/mca/rml/rml.h"
./mca/pubsub/orte/pubsub*orte.c:36:#include "orte/mca/rml/base/rml*contact.h"
./mca/pubsub/orte/pubsub_orte.c:37:#include "orte/mca/routed/routed.h"
./mca/pubsub/orte/pubsub*orte.c:38:#include "orte/util/name*fns.h"
./mca/pubsub/orte/pubsub*orte.c:39:#include "orte/runtime/orte*globals.h"
./mca/pubsub/orte/pubsub*orte.c:40:#include "orte/runtime/orte*data_server.h"
./mca/pubsub/orte/pubsub*orte.c:49:#include "pubsub*orte.h"
./mca/pubsub/orte/pubsub*orte.c:68:    orte*rml*cmd*flag*t cmd=ORTE*RML*UPDATE*CMD; /* irrelevant - will be ignored */

./mca/pubsub/orte/pubsub*orte.c:73:                         ORTE*NAME*PRINT(ORTE*PROC*MY*NAME),
./mca/pubsub/orte/pubsub*orte.c:74:                         (NULL == mca*pubsub*orte*component.server*uri) ? "NULL" : mca*pubsub*orte*component.server_uri));
./mca/pubsub/orte/pubsub*orte.c:79:    if (NULL == mca*pubsub*orte*component.server_uri) {
./mca/pubsub/orte/pubsub*orte.c:83:        mca*pubsub*orte*component.server_found = false;
./mca/pubsub/orte/pubsub*orte.c:92:    opal*dss.pack(&buf, &cmd, 1, ORTE*RML*CMD);
./mca/pubsub/orte/pubsub*orte.c:93:    opal*dss.pack(&buf, &mca*pubsub*orte*component.server*uri, 1, OPAL_STRING);
./mca/pubsub/orte/pubsub*orte.c:95:    if (ORTE*SUCCESS != (rc = orte*rml*base*parse*uris(mca*pubsub*orte*component.server*uri,
./mca/pubsub/orte/pubsub*orte.c:96:                                                       &mca*pubsub*orte*component.server, NULL))) {
./mca/pubsub/orte/pubsub*orte.c:97:        ORTE*ERROR_LOG(rc);
./mca/pubsub/orte/pubsub*orte.c:99:        mca*pubsub*orte*component.server_found = false;
./mca/pubsub/orte/pubsub*orte.c:103:    if (ORTE*SUCCESS != (rc = orte*routed.init*routes(mca*pubsub*orte_component.server.jobid, &buf))) {
./mca/pubsub/orte/pubsub*orte.c:104:        ORTE*ERROR_LOG(rc);
./mca/pubsub/orte/pubsub*orte.c:105:        mca*pubsub*orte*component.server_found = false;
./mca/pubsub/orte/pubsub*orte.c:112:    mca*pubsub*orte*component.server_found = true;
./mca/pubsub/orte/pubsub_orte.c:115:                         "%s pubsub:orte: server %s setup",
./mca/pubsub/orte/pubsub*orte.c:116:                         ORTE*NAME*PRINT(ORTE*PROC*MY*NAME),
./mca/pubsub/orte/pubsub*orte.c:117:                         ORTE*NAME*PRINT(&mca*pubsub*orte*component.server)));
./mca/pubsub/orte/pubsub*orte.c:137:    orte*process*name*t *info_host;
./mca/pubsub/orte/pubsub*orte.c:139:    orte*data*server*cmd*t cmd=ORTE*DATA*SERVER*PUBLISH;
./mca/pubsub/orte/pubsub*orte.c:140:    orte*std*cntr*t cnt;
./mca/pubsub/orte/pubsub*orte.c:149:        if (mca*pubsub*orte*component.server_found) {
./mca/pubsub/orte/pubsub*orte.c:151:            info*host = &mca*pubsub*orte_component.server;
./mca/pubsub/orte/pubsub*orte.c:155:            info*host = ORTE*PROC*MY_HNP;
./mca/pubsub/orte/pubsub*orte.c:159:        info*host = ORTE*PROC*MY_HNP;
./mca/pubsub/orte/pubsub*orte.c:168:        if (!mca*pubsub*orte*component.server_found) {
./mca/pubsub/orte/pubsub*orte.c:169:            orte*show_help("help-ompi-pubsub-orte.txt", "pubsub-orte:no-server",
./mca/pubsub/orte/pubsub*orte.c:170:                           true, (long)ORTE*PROC*MY*NAME->vpid, "publish to");
./mca/pubsub/orte/pubsub*orte.c:173:        info*host = &mca*pubsub*orte_component.server;
./mca/pubsub/orte/pubsub_orte.c:177:                         "%s pubsub:orte: publishing service %s scope %s",
./mca/pubsub/orte/pubsub*orte.c:178:                         ORTE*NAME*PRINT(ORTE*PROC*MY*NAME),
./mca/pubsub/orte/pubsub*orte.c:185:    if (ORTE*SUCCESS != (rc = opal*dss.pack(&buf, &cmd, 1, ORTE*DATA*SERVER*CMD))) {
./mca/pubsub/orte/pubsub*orte.c:186:        ORTE*ERROR_LOG(rc);
./mca/pubsub/orte/pubsub*orte.c:191:    if (ORTE*SUCCESS != (rc = opal*dss.pack(&buf, &service*name, 1, OPAL_STRING))) {
./mca/pubsub/orte/pubsub*orte.c:192:        ORTE*ERROR_LOG(rc);
./mca/pubsub/orte/pubsub*orte.c:197:    if (ORTE*SUCCESS != (rc = opal*dss.pack(&buf, &port*name, 1, OPAL_STRING))) {
./mca/pubsub/orte/pubsub*orte.c:198:        ORTE*ERROR_LOG(rc);
./mca/pubsub/orte/pubsub*orte.c:203:    if (0 > (rc = orte*rml.send*buffer(info*host, &buf, ORTE*RML*TAG*DATA*SERVER, 0))) {
./mca/pubsub/orte/pubsub*orte.c:204:        ORTE*ERROR_LOG(rc);
./mca/pubsub/orte/pubsub*orte.c:211:    if (0 > (rc = orte*rml.recv*buffer(ORTE*NAME*WILDCARD, &buf, ORTE*RML*TAG*DATA_CLIENT, 0))) {
./mca/pubsub/orte/pubsub*orte.c:212:        ORTE*ERROR_LOG(rc);
./mca/pubsub/orte/pubsub*orte.c:218:    if (ORTE*SUCCESS != (rc = opal*dss.unpack(&buf, &ret, &cnt, OPAL*INT))) {
./mca/pubsub/orte/pubsub*orte.c:219:        ORTE*ERROR_LOG(rc);
./mca/pubsub/orte/pubsub*orte.c:235:    orte*process*name*t *info_host;
./mca/pubsub/orte/pubsub*orte.c:237:    orte*data*server*cmd*t cmd=ORTE*DATA*SERVER*LOOKUP;
./mca/pubsub/orte/pubsub*orte.c:238:    orte*std*cntr*t cnt=0;
./mca/pubsub/orte/pubsub*orte.c:273:                    orte*show_help("help-ompi-pubsub-orte.txt",
./mca/pubsub/orte/pubsub_orte.c:274:                                   "pubsub-orte:too-many-orders",
./mca/pubsub/orte/pubsub*orte.c:275:                                   true, (long)ORTE*PROC*MY*NAME->vpid,
./mca/pubsub/orte/pubsub*orte.c:287:                            orte*show_help("help-ompi-pubsub-orte.txt",
./mca/pubsub/orte/pubsub_orte.c:288:                                           "pubsub-orte:unknown-order",
./mca/pubsub/orte/pubsub*orte.c:289:                                           true, (long)ORTE*PROC*MY*NAME->vpid);
./mca/pubsub/orte/pubsub*orte.c:304:            orte*show_help("help-ompi-pubsub-orte.txt",
./mca/pubsub/orte/pubsub_orte.c:305:                           "pubsub-orte:unknown-order",
./mca/pubsub/orte/pubsub*orte.c:306:                           true, (long)ORTE*PROC*MY*NAME->vpid);
./mca/pubsub/orte/pubsub*orte.c:317:        if (!mca*pubsub*orte*component.server_found) {
./mca/pubsub/orte/pubsub_orte.c:325:                         "%s pubsub:orte: lookup service %s scope %d",
./mca/pubsub/orte/pubsub*orte.c:326:                         ORTE*NAME*PRINT(ORTE*PROC*MY*NAME),
./mca/pubsub/orte/pubsub*orte.c:333:            info*host = ORTE*PROC*MY_HNP;
./mca/pubsub/orte/pubsub*orte.c:342:            if (!mca*pubsub*orte*component.server_found) {
./mca/pubsub/orte/pubsub*orte.c:343:                orte*show_help("help-ompi-pubsub-orte.txt",
./mca/pubsub/orte/pubsub_orte.c:344:                               "pubsub-orte:no-server",
./mca/pubsub/orte/pubsub*orte.c:345:                               true, (long)ORTE*PROC*MY*NAME->vpid,
./mca/pubsub/orte/pubsub*orte.c:349:            info*host = &mca*pubsub*orte_component.server;
./mca/pubsub/orte/pubsub*orte.c:354:            orte*show_help("help-ompi-pubsub-orte.txt",
./mca/pubsub/orte/pubsub_orte.c:355:                           "pubsub-orte:unknown-order",
./mca/pubsub/orte/pubsub*orte.c:356:                           true, (long)ORTE*PROC*MY*NAME->vpid);
./mca/pubsub/orte/pubsub*orte.c:365:        if (ORTE*SUCCESS != (ret = opal*dss.pack(&buf, &cmd, 1, ORTE*DATA*SERVER*CMD))) {
./mca/pubsub/orte/pubsub*orte.c:366:            ORTE*ERROR_LOG(ret);
./mca/pubsub/orte/pubsub*orte.c:371:        if (ORTE*SUCCESS != (ret = opal*dss.pack(&buf, &service*name, 1, OPAL_STRING))) {
./mca/pubsub/orte/pubsub*orte.c:372:            ORTE*ERROR_LOG(ret);
./mca/pubsub/orte/pubsub*orte.c:377:        if (0 > (ret = orte*rml.send*buffer(info*host, &buf, ORTE*RML*TAG*DATA*SERVER, 0))) {
./mca/pubsub/orte/pubsub*orte.c:378:            ORTE*ERROR_LOG(ret);
./mca/pubsub/orte/pubsub*orte.c:385:        if (0 > (ret = orte*rml.recv*buffer(ORTE*NAME*WILDCARD, &buf, ORTE*RML*TAG*DATA_CLIENT, 0))) {
./mca/pubsub/orte/pubsub*orte.c:386:            ORTE*ERROR_LOG(ret);
./mca/pubsub/orte/pubsub*orte.c:392:        if (ORTE*SUCCESS != (ret = opal*dss.unpack(&buf, &rc, &cnt, OPAL*INT))) {
./mca/pubsub/orte/pubsub*orte.c:393:            ORTE*ERROR_LOG(ret);
./mca/pubsub/orte/pubsub*orte.c:397:        if (ORTE*SUCCESS == rc) {
./mca/pubsub/orte/pubsub*orte.c:400:            if (ORTE*SUCCESS != (ret = opal*dss.unpack(&buf, &port*name, &cnt, OPAL_STRING))) {
./mca/pubsub/orte/pubsub*orte.c:401:                ORTE*ERROR_LOG(ret);
./mca/pubsub/orte/pubsub*orte.c:437:    orte*process*name*t *info_host;
./mca/pubsub/orte/pubsub*orte.c:439:    orte*data*server*cmd*t cmd=ORTE*DATA*SERVER*UNPUBLISH;
./mca/pubsub/orte/pubsub*orte.c:440:    orte*std*cntr*t cnt;
./mca/pubsub/orte/pubsub*orte.c:449:        if (mca*pubsub*orte*component.server_found) {
./mca/pubsub/orte/pubsub*orte.c:451:            info*host = &mca*pubsub*orte_component.server;
./mca/pubsub/orte/pubsub*orte.c:455:            info*host = ORTE*PROC*MY_HNP;
./mca/pubsub/orte/pubsub*orte.c:459:        info*host = ORTE*PROC*MY_HNP;
./mca/pubsub/orte/pubsub*orte.c:468:        if (!mca*pubsub*orte*component.server_found) {
./mca/pubsub/orte/pubsub*orte.c:469:            orte*show_help("help-ompi-pubsub-orte.txt", "pubsub-orte:no-server",
./mca/pubsub/orte/pubsub*orte.c:470:                           true, (long)ORTE*PROC*MY*NAME->vpid, "unpublish from");
./mca/pubsub/orte/pubsub*orte.c:473:        info*host = &mca*pubsub*orte_component.server;
./mca/pubsub/orte/pubsub_orte.c:477:                         "%s pubsub:orte: unpublish service %s scope %s",
./mca/pubsub/orte/pubsub*orte.c:478:                         ORTE*NAME*PRINT(ORTE*PROC*MY*NAME),
./mca/pubsub/orte/pubsub*orte.c:485:    if (ORTE*SUCCESS != (rc = opal*dss.pack(&buf, &cmd, 1, ORTE*DATA*SERVER*CMD))) {
./mca/pubsub/orte/pubsub*orte.c:486:        ORTE*ERROR_LOG(rc);
./mca/pubsub/orte/pubsub*orte.c:491:    if (ORTE*SUCCESS != (rc = opal*dss.pack(&buf, &service*name, 1, OPAL_STRING))) {
./mca/pubsub/orte/pubsub*orte.c:492:        ORTE*ERROR_LOG(rc);
./mca/pubsub/orte/pubsub*orte.c:497:    if (0 > (rc = orte*rml.send*buffer(info*host, &buf, ORTE*RML*TAG*DATA*SERVER, 0))) {
./mca/pubsub/orte/pubsub*orte.c:498:        ORTE*ERROR_LOG(rc);
./mca/pubsub/orte/pubsub*orte.c:505:    if (0 > (rc = orte*rml.recv*buffer(ORTE*NAME*WILDCARD, &buf, ORTE*RML*TAG*DATA_CLIENT, 0))) {
./mca/pubsub/orte/pubsub*orte.c:506:        ORTE*ERROR_LOG(rc);
./mca/pubsub/orte/pubsub*orte.c:512:    if (ORTE*SUCCESS != (rc = opal*dss.unpack(&buf, &ret, &cnt, OPAL*INT))) {
./mca/pubsub/orte/pubsub*orte.c:513:        ORTE*ERROR_LOG(rc);
./mca/pubsub/orte/pubsub*orte.c:536:ompi*pubsub*base*module*t ompi*pubsub*orte*module = {
./mca/pubsub/orte/pubsub*orte*component.c:22:#include "pubsub_orte.h"
./mca/pubsub/orte/pubsub*orte*component.c:24:static int pubsub*orte*component_open(void);
./mca/pubsub/orte/pubsub*orte*component.c:25:static int pubsub*orte*component_close(void);
./mca/pubsub/orte/pubsub*orte*component.c:26:static int pubsub*orte*component*query(mca*base*module*t **module, int *priority);
./mca/pubsub/orte/pubsub*orte*component.c:28:ompi*pubsub*orte*component*t mca*pubsub*orte_component = {
./mca/pubsub/orte/pubsub*orte*component.c:36:          "orte", /* MCA component name */
./mca/pubsub/orte/pubsub*orte*component.c:40:          pubsub*orte*component_open,  /* component open */
./mca/pubsub/orte/pubsub*orte*component.c:41:          pubsub*orte*component_close, /* component close */
./mca/pubsub/orte/pubsub*orte*component.c:42:          pubsub*orte*component_query  /* component query */
./mca/pubsub/orte/pubsub*orte*component.c:52:static int pubsub*orte*component_open(void)
./mca/pubsub/orte/pubsub*orte*component.c:57:static int pubsub*orte*component_close(void)
./mca/pubsub/orte/pubsub*orte*component.c:59:    if (NULL != mca*pubsub*orte*component.server*uri) {
./mca/pubsub/orte/pubsub*orte*component.c:60:        free(mca*pubsub*orte*component.server*uri);
./mca/pubsub/orte/pubsub*orte*component.c:61:        mca*pubsub*orte*component.server*uri = NULL;
./mca/pubsub/orte/pubsub*orte*component.c:66:static int pubsub*orte*component*query(mca*base*module*t **module, int *priority)
./mca/pubsub/orte/pubsub*orte*component.c:68:    mca*base*component*t *comp = &mca*pubsub*orte*component.super.base_version;
./mca/pubsub/orte/pubsub*orte*component.c:73:                              &mca*pubsub*orte*component.server*uri);
./mca/pubsub/orte/pubsub*orte*component.c:75:    mca*pubsub*orte*component.server*found = false;
./mca/pubsub/orte/pubsub*orte*component.c:78:    *module = (mca*base*module*t *) &ompi*pubsub*orte*module;
./mca/pubsub/orte/pubsub*orte*component.c:79:    return ORTE_SUCCESS;
./mca/pubsub/orte/pubsub*orte.h:19:#ifndef OMPI*PUBSUB*ORTE*H
./mca/pubsub/orte/pubsub*orte.h:20:#define OMPI*PUBSUB*ORTE*H
./mca/pubsub/orte/pubsub_orte.h:24:#include "orte/types.h"
./mca/pubsub/orte/pubsub*orte.h:36:    orte*process*name*t server;
./mca/pubsub/orte/pubsub*orte.h:39:} ompi*pubsub*orte*component_t;
./mca/pubsub/orte/pubsub*orte.h:42:extern ompi*pubsub*base*module*t ompi*pubsub*orte*module;
./mca/pubsub/orte/pubsub*orte.h:47:OMPI*MODULE*DECLSPEC extern ompi*pubsub*orte*component*t mca*pubsub*orte*component;

./mca/topo/base/topo*base*close.c:22:#include "orte/util/show_help.h"
./mca/topo/base/topo*base*comm*select.c:30:#include "orte/util/show*help.h"
./mca/topo/base/topo*base*find*available.c:26:#include "orte/util/show*help.h"
./mca/topo/base/topo*base*open.c:24:#include "orte/util/show_help.h"
./mca/topo/base/topo*base*open.c:29:#include "orte/util/show_help.h"
./mpi/c/abort.c:21:#include "orte/util/show_help.h"
./mpi/c/abort.c:53:    orte*show*help("help-mpi-api.txt", "mpi-abort", true,
./mpi/c/comm*join.c:39:#include "orte/util/name*fns.h"
./mpi/c/comm*spawn.c:22:#include "orte/util/show*help.h"
./mpi/c/comm*spawn*multiple.c:22:#include "orte/util/show_help.h"
./mpi/c/init.c:25:#include "orte/util/show_help.h"
./mpi/c/init.c:51:            orte*show*help("help-mpi-api.txt",
./mpi/c/init.c:59:            orte*show*help("help-mpi-api.txt", "mpi-initialize-twice",
./mpi/c/init*thread.c:21:#include "orte/util/show*help.h"
./mpi/c/init*thread.c:62:            orte*show_help("help-mpi-api.txt", "mpi-function-after-finalize",
./mpi/c/init*thread.c:69:            orte*show_help("help-mpi-api.txt", "mpi-initialize-twice",
./proc/proc.c:25:#include "orte/util/show_help.h"
./proc/proc.c:29:#include "orte/mca/errmgr/errmgr.h"
./proc/proc.c:30:#include "orte/mca/ess/ess.h"
./proc/proc.c:31:#include "orte/util/proc_info.h"
./proc/proc.c:32:#include "orte/util/name_fns.h"
./proc/proc.c:33:#include "orte/runtime/orte_globals.h"
./proc/proc.c:67:    proc->proc*arch = orte*process_info.arch;
./proc/proc.c:97:    orte*vpid*t i;
./proc/proc.c:103:    for( i = 0; i < orte*process*info.num_procs; i++ ) {
./proc/proc.c:107:        proc->proc*name.jobid = ORTE*PROC*MY*NAME->jobid;
./proc/proc.c:109:        if (i == ORTE*PROC*MY_NAME->vpid) {
./proc/proc.c:112:            proc->proc*hostname = orte*process_info.nodename;
./proc/proc.c:113:            proc->proc*arch = orte*process_info.arch;
./proc/proc.c:115:            if (orte*ess.proc*is*local(&proc->proc*name)) {
./proc/proc.c:119:            proc->proc*hostname = orte*ess.proc*get*hostname(&proc->proc_name);
./proc/proc.c:148:        if (proc->proc*name.vpid != ORTE*PROC*MY*NAME->vpid) {
./proc/proc.c:149:            proc->proc*arch = orte*ess.proc*get*arch(&proc->proc_name);
./proc/proc.c:151:            if (proc->proc*arch != orte*process_info.arch) {
./proc/proc.c:156:                orte*show*help("help-mpi-runtime",
./proc/proc.c:158:                               true, orte*process*info.nodename, 
./proc/proc.c:162:                return OMPI*ERR*NOT_SUPPORTED;
./proc/proc.c:210:    orte*ns*cmp*bitmask*t mask;
./proc/proc.c:211:    orte*process*name*t my*name;
./proc/proc.c:217:    mask = ORTE*NS*CMP_JOBID;
./proc/proc.c:225:        if (OPAL*EQUAL == orte*util*compare*name*fields(mask, &proc->proc*name, &my_name)) {
./proc/proc.c:242:        if (OPAL*EQUAL == orte*util*compare*name*fields(mask, &proc->proc*name, &my_name)) {
./proc/proc.c:315:ompi*proc*t * ompi*proc*find ( const orte*process*name_t * name )
./proc/proc.c:318:    orte*ns*cmp*bitmask*t mask;
./proc/proc.c:321:    mask = ORTE*NS*CMP*JOBID | ORTE*NS*CMP*VPID;
./proc/proc.c:326:        if (OPAL*EQUAL == orte*util*compare*name*fields(mask, &proc->proc*name, name)) {
./proc/proc.c:340:    orte*vpid*t i = 0;
./proc/proc.c:350:        proc->proc*name.jobid = ORTE*PROC*MY*NAME->jobid;
./proc/proc.c:355:        if (i == ORTE*PROC*MY_NAME->vpid) {
./proc/proc.c:358:            proc->proc*hostname = orte*process_info.nodename;
./proc/proc.c:359:            proc->proc*arch = orte*process_info.arch;
./proc/proc.c:361:            if (orte*ess.proc*is*local(&proc->proc*name)) {
./proc/proc.c:364:            proc->proc*hostname = orte*ess.proc*get*hostname(&proc->proc_name);
./proc/proc.c:365:            proc->proc*arch = orte*ess.proc*get*arch(&proc->proc_name);
./proc/proc.c:367:            if (proc->proc*arch != orte*process_info.arch) {
./proc/proc.c:372:                orte*show*help("help-mpi-runtime",
./proc/proc.c:374:                               true, orte*process*info.nodename, 
./proc/proc.c:378:                return OMPI*ERR*NOT_SUPPORTED;
./proc/proc.c:409:        rc = opal*dss.pack(buf, &(proclist[i]->proc*name), 1, ORTE_NAME);
./proc/proc.c:410:        if(rc != ORTE_SUCCESS) {
./proc/proc.c:411:            ORTE*ERROR*LOG(rc);
./proc/proc.c:416:        if(rc != ORTE_SUCCESS) {
./proc/proc.c:417:            ORTE*ERROR*LOG(rc);
./proc/proc.c:422:        if(rc != ORTE_SUCCESS) {
./proc/proc.c:423:            ORTE*ERROR*LOG(rc);
./proc/proc.c:433:ompi*proc*find*and*add(const orte*process*name_t * name, bool* isnew)
./proc/proc.c:436:    orte*ns*cmp*bitmask*t mask;
./proc/proc.c:439:    mask = ORTE*NS*CMP*JOBID | ORTE*NS*CMP*VPID;
./proc/proc.c:444:        if (OPAL*EQUAL == orte*util*compare*name*fields(mask, &proc->proc*name, name)) {
./proc/proc.c:497:        orte*std*cntr_t count=1;
./proc/proc.c:498:        orte*process*name*t new*name;
./proc/proc.c:504:        rc = opal*dss.unpack(buf, &new*name, &count, ORTE_NAME);
./proc/proc.c:505:        if (rc != ORTE_SUCCESS) {
./proc/proc.c:506:            ORTE*ERROR*LOG(rc);
./proc/proc.c:512:        if (rc != ORTE_SUCCESS) {
./proc/proc.c:513:            ORTE*ERROR*LOG(rc);
./proc/proc.c:519:        if (rc != ORTE_SUCCESS) {
./proc/proc.c:520:            ORTE*ERROR*LOG(rc);
./proc/proc.c:544:                orte*show*help("help-mpi-runtime",
./proc/proc.c:546:                               true, orte*process*info.nodename, 
./proc/proc.c:551:                return OMPI*ERR*NOT_SUPPORTED;
./proc/proc.c:561:            /* eventually, we will update the orte/mca/ess framework's data
./proc/proc.h:39:#include "orte/runtime/orte_globals.h"
./proc/proc.h:56:    orte*process*name*t             proc*name;
./proc/proc.h:234:OMPI*DECLSPEC ompi*proc*t * ompi*proc*find ( const orte*process*name*t* name );


# The Following is just from the Runtime side:
./runtime/ompi*cr.c:42:#include "orte/util/show*help.h"
./runtime/ompi*cr.c:48:#include "orte/util/proc*info.h"
./runtime/ompi_cr.c:49:#include "orte/mca/snapc/snapc.h"
./runtime/ompi_cr.c:50:#include "orte/mca/snapc/base/base.h"
./runtime/ompi_cr.c:51:#include "orte/runtime/runtime.h"
./runtime/ompi*cr.c:52:#include "orte/util/show*help.h"
./runtime/ompi_cr.c:53:#include "orte/mca/grpcomm/grpcomm.h"
./runtime/ompi*cr.c:296:    if( ORTE*SUCCESS != (ret = mca*pml.pml*ft*event(OPAL*CRS_CHECKPOINT))) {
./runtime/ompi*cr.c:319:    if( ORTE*SUCCESS != (ret = mca*pml.pml*ft*event(OPAL*CRS*RESTART*PRE))) {
./runtime/ompi*cr.c:340:        if( ORTE*SUCCESS != (ret = mca*pml.pml*ft*event(OPAL*CRS_CONTINUE))) {
./runtime/ompi*cr.c:384:    if( ORTE*SUCCESS != (ret = mca*pml.pml*ft*event(OPAL*CRS_RESTART))) {
./runtime/ompi*cr.c:413:    if( ORTE*SUCCESS != (ret = mca*pml.pml*ft*event(OPAL*CRS_CONTINUE))) {
./runtime/ompi*module*exchange.c:27:#include "orte/mca/grpcomm/grpcomm.h"
./runtime/ompi*module*exchange.c:44:    rc = orte*grpcomm.set*proc_attr(name, data, size);
./runtime/ompi*module*exchange.c:63:    rc = orte*grpcomm.get*proc*attr(proc->proc*name, name, buffer, size);
./runtime/ompi*module*exchange.c:72:    return orte*grpcomm.set*proc_attr(key, buffer, size);
./runtime/ompi*module*exchange.c:81:    return orte*grpcomm.get*proc*attr(source*proc->proc_name, key, buffer, size);
./runtime/ompi*module*exchange.h:59:#include "orte/types.h"
./runtime/ompi*mpi*abort.c:36:#include "orte/util/proc_info.h"
./runtime/ompi*mpi*abort.c:37:#include "orte/runtime/runtime.h"
./runtime/ompi*mpi*abort.c:38:#include "orte/runtime/orte_globals.h"
./runtime/ompi*mpi*abort.c:39:#include "orte/util/name_fns.h"
./runtime/ompi*mpi*abort.c:40:#include "orte/mca/errmgr/errmgr.h"
./runtime/ompi*mpi*abort.c:58:    orte*process*name*t *abort*procs;
./runtime/ompi*mpi*abort.c:59:    orte*std*cntr*t nabort*procs;
./runtime/ompi*mpi*abort.c:70:    if (orte_initialized) {
./runtime/ompi*mpi*abort.c:71:        host = orte*process*info.nodename;
./runtime/ompi*mpi*abort.c:137:    if (!orte*initialized || ompi*mpi*initialized || ompi*mpi_finalized) {
./runtime/ompi*mpi*abort.c:155:    abort*procs = (orte*process*name*t*)malloc(sizeof(orte*process*name*t) * nabort*procs);
./runtime/ompi*mpi*abort.c:158:        orte_errmgr.abort(errcode, "Abort unable to malloc memory to kill procs");
./runtime/ompi*mpi*abort.c:163:        if (OPAL*EQUAL != orte*util*compare*name*fields(ORTE*NS*CMP*ALL, 
./runtime/ompi*mpi*abort.c:165:                                 ORTE*PROC*MY_NAME)) {
./runtime/ompi*mpi*abort.c:177:            if (OPAL*EQUAL != orte*util*compare*name*fields(ORTE*NS*CMP*ALL, 
./runtime/ompi*mpi*abort.c:179:                                     ORTE*PROC*MY_NAME)) {
./runtime/ompi*mpi*abort.c:192:        int ret = orte*errmgr.abort*procs*request(abort*procs, nabort_procs);
./runtime/ompi*mpi*abort.c:194:            orte_errmgr.abort(ret, "Open MPI failed to abort procs as requested (%d). Exiting.", ret);
./runtime/ompi*mpi*abort.c:200:    orte_errmgr.abort(errcode, NULL);
./runtime/ompi*mpi*finalize.c:43:#include "orte/util/show_help.h"
./runtime/ompi*mpi*finalize.c:46:#include "orte/util/proc_info.h"
./runtime/ompi*mpi*finalize.c:47:#include "orte/mca/oob/base/base.h"
./runtime/ompi*mpi*finalize.c:48:#include "orte/mca/rml/rml.h"
./runtime/ompi*mpi*finalize.c:49:#include "orte/mca/errmgr/errmgr.h"
./runtime/ompi*mpi*finalize.c:50:#include "orte/mca/grpcomm/grpcomm.h"
./runtime/ompi*mpi*finalize.c:51:#include "orte/runtime/runtime.h"
./runtime/ompi*mpi*finalize.c:108:        orte*show*help("help-mpi-runtime.txt",
./runtime/ompi*mpi*finalize.c:146:    if (value != 0 && 0 == ORTE*PROC*MY_NAME->vpid) {
./runtime/ompi*mpi*finalize.c:156:    if (OMPI*SUCCESS != (ret = orte*grpcomm.barrier())) {
./runtime/ompi*mpi*finalize.c:157:        ORTE*ERROR*LOG(ret);
./runtime/ompi*mpi*finalize.c:163:    if (timing && 0 == ORTE*PROC*MY_NAME->vpid) {
./runtime/ompi*mpi*finalize.c:166:                    (long)ORTE*PROC*MY_NAME->vpid,
./runtime/ompi*mpi*finalize.c:175:        ORTE*ERROR*LOG(ret);
./runtime/ompi*mpi*finalize.c:249:        ORTE*ERROR*LOG(ret);
./runtime/ompi*mpi*finalize.c:342:    if (OMPI*SUCCESS != (ret = orte*finalize())) {
./runtime/ompi*mpi*init.c:51:#include "orte/util/proc_info.h"
./runtime/ompi*mpi*init.c:52:#include "orte/runtime/runtime.h"
./runtime/ompi*mpi*init.c:53:#include "orte/mca/grpcomm/grpcomm.h"
./runtime/ompi*mpi*init.c:54:#include "orte/runtime/orte_globals.h"
./runtime/ompi*mpi*init.c:55:#include "orte/util/show_help.h"
./runtime/ompi*mpi*init.c:56:#include "orte/mca/ess/ess.h"
./runtime/ompi*mpi*init.c:98:#include "orte/runtime/orte_globals.h"
./runtime/ompi*mpi*init.c:136:        orte*show*help("help-mpi-runtime.txt", "mpi_init:warn-fork", true,
./runtime/ompi*mpi*init.c:137:                       orte*process*info.nodename, getpid(),
./runtime/ompi*mpi*init.c:290:    bool orte_setup = false;
./runtime/ompi*mpi*init.c:295:    if (ORTE*SUCCESS != (ret = opal*init_util())) {
./runtime/ompi*mpi*init.c:300:    /* *After* opal*init*util() but *before* orte_init(), we need to
./runtime/ompi*mpi*init.c:308:                                         "Internal orted MCA param: tell opal_init() to use a specific mechanism in libevent",
./runtime/ompi*mpi*init.c:322:           side-effects with launching ORTE tools... */
./runtime/ompi*mpi*init.c:342:    /* Setup ORTE - note that we are not a tool  */
./runtime/ompi*mpi*init.c:343:    orte*process*info.mpi_proc = true;
./runtime/ompi*mpi*init.c:344:    if (ORTE*SUCCESS != (ret = orte*init(ORTE*NON*TOOL))) {
./runtime/ompi*mpi*init.c:345:        error = "ompi*mpi*init: orte_init failed";
./runtime/ompi*mpi*init.c:348:    orte_setup = true;
./runtime/ompi*mpi*init.c:351:    if (timing && 0 == ORTE*PROC*MY_NAME->vpid) {
./runtime/ompi*mpi*init.c:354:                    (long)ORTE*PROC*MY_NAME->vpid,
./runtime/ompi*mpi*init.c:397:    ret = opal*paffinity*base*slot*list*set((long)ORTE*PROC*MY*NAME->vpid);
./runtime/ompi*mpi*init.c:417:        orte*node*rank_t nrank;
./runtime/ompi*mpi*init.c:418:        if (ORTE*NODE*RANK*INVALID == (nrank = orte*ess.get*node*rank(ORTE*PROC*MY_NAME))) {
./runtime/ompi*mpi*init.c:630:    if (timing && 0 == ORTE*PROC*MY_NAME->vpid) {
./runtime/ompi*mpi*init.c:633:                    (long)ORTE*PROC*MY_NAME->vpid,
./runtime/ompi*mpi*init.c:642:    if (OMPI*SUCCESS != (ret = orte*grpcomm.modex(NULL))) {
./runtime/ompi*mpi*init.c:647:    if (timing && 0 == ORTE*PROC*MY_NAME->vpid) {
./runtime/ompi*mpi*init.c:650:                    (long)ORTE*PROC*MY_NAME->vpid,
./runtime/ompi*mpi*init.c:700:                                orte*process*info.nodename);
./runtime/ompi*mpi*init.c:710:    if (timing && 0 == ORTE*PROC*MY_NAME->vpid) {
./runtime/ompi*mpi*init.c:713:                    (long)ORTE*PROC*MY_NAME->vpid,
./runtime/ompi*mpi*init.c:720:    if (OMPI*SUCCESS != (ret = orte*grpcomm.barrier())) {
./runtime/ompi*mpi*init.c:727:    if (timing && 0 == ORTE*PROC*MY_NAME->vpid) {
./runtime/ompi*mpi*init.c:730:                    (long)ORTE*PROC*MY_NAME->vpid,
./runtime/ompi*mpi*init.c:845:        if (orte_setup) {
./runtime/ompi*mpi*init.c:846:            orte*show*help("help-mpi-runtime",
./runtime/ompi*mpi*init.c:877:    if (timing && 0 == ORTE*PROC*MY_NAME->vpid) {
./runtime/ompi*mpi*init.c:880:                    (long)ORTE*PROC*MY_NAME->vpid,
./runtime/ompi*mpi*params.c:32:#include "orte/util/show_help.h"
./runtime/ompi*mpi*params.c:83:            orte*show*help("help-mpi-runtime.txt", 
./runtime/ompi*mpi*params.c:253:        orte*show*help("help-mpi-runtime.txt", 
./runtime/ompi*mpi*params.c:285:            orte*show*help("help-mpi-runtime.txt", 
./tools/ompi_info/components.cc:29:#include "orte/runtime/runtime.h"
./tools/ompi_info/components.cc:88:#include "orte/mca/errmgr/errmgr.h"
./tools/ompi_info/components.cc:89:#include "orte/mca/errmgr/base/base.h"
./tools/ompi_info/components.cc:90:#include "orte/mca/grpcomm/grpcomm.h"
./tools/ompi_info/components.cc:91:#include "orte/mca/grpcomm/base/base.h"
./tools/ompi_info/components.cc:92:#include "orte/mca/ess/ess.h"
./tools/ompi_info/components.cc:93:#include "orte/mca/ess/base/base.h"
./tools/ompi*info/components.cc:94:#include "orte/util/show*help.h"
./tools/ompi*info/components.cc:95:#if ORTE*DISABLE*FULL*SUPPORT
./tools/ompi_info/components.cc:96:#include "orte/mca/iof/iof.h"
./tools/ompi_info/components.cc:97:#include "orte/mca/iof/base/base.h"
./tools/ompi_info/components.cc:98:#include "orte/mca/oob/oob.h"
./tools/ompi_info/components.cc:99:#include "orte/mca/oob/base/base.h"
./tools/ompi_info/components.cc:100:#include "orte/mca/odls/odls.h"
./tools/ompi_info/components.cc:101:#include "orte/mca/odls/base/base.h"
./tools/ompi_info/components.cc:102:#include "orte/mca/ras/ras.h"
./tools/ompi*info/components.cc:103:#include "orte/mca/ras/base/ras*private.h"
./tools/ompi_info/components.cc:104:#include "orte/mca/rmaps/rmaps.h"
./tools/ompi_info/components.cc:105:#include "orte/mca/rmaps/base/base.h"
./tools/ompi_info/components.cc:106:#include "orte/mca/rml/rml.h"
./tools/ompi_info/components.cc:107:#include "orte/mca/rml/base/base.h"
./tools/ompi_info/components.cc:108:#include "orte/mca/routed/routed.h"
./tools/ompi_info/components.cc:109:#include "orte/mca/routed/base/base.h"
./tools/ompi_info/components.cc:110:#include "orte/mca/plm/plm.h"
./tools/ompi_info/components.cc:111:#include "orte/mca/plm/base/base.h"
./tools/ompi_info/components.cc:113:#include "orte/mca/snapc/snapc.h"
./tools/ompi_info/components.cc:114:#include "orte/mca/snapc/base/base.h"
./tools/ompi_info/components.cc:116:#include "orte/mca/filem/filem.h"
./tools/ompi_info/components.cc:117:#include "orte/mca/filem/base/base.h"
./tools/ompi*info/components.cc:181:  if (ORTE*SUCCESS != opal*dss*open()) {
./tools/ompi*info/components.cc:202:  if (ORTE*SUCCESS != orte*register*params()) {
./tools/ompi*info/components.cc:277:  orte*process_info.hnp = true;
./tools/ompi*info/components.cc:279:  if (ORTE*SUCCESS != orte*errmgr*base_open()) {
./tools/ompi*info/components.cc:282:  component*map["errmgr"] = &orte*errmgr*base*components*available;
./tools/ompi*info/components.cc:284:  if (ORTE*SUCCESS != orte*grpcomm*base_open()) {
./tools/ompi*info/components.cc:289:  if (ORTE*SUCCESS != orte*ess*base_open()) {
./tools/ompi*info/components.cc:292:  component*map["ess"] = &orte*ess*base*components*available;
./tools/ompi*info/components.cc:294:#if ORTE*DISABLE*FULL*SUPPORT
./tools/ompi*info/components.cc:295:  if (ORTE*SUCCESS != mca*oob*base_open()) {
./tools/ompi*info/components.cc:300:  if (ORTE*SUCCESS != orte*odls*base_open()) {
./tools/ompi*info/components.cc:303:  component*map["odls"] = &orte*odls*base.available_components;
./tools/ompi*info/components.cc:305:  if (ORTE*SUCCESS != orte*iof*base_open()) {
./tools/ompi*info/components.cc:308:  component*map["iof"] = &orte*iof*base.iof*components*opened;
./tools/ompi*info/components.cc:310:  if (ORTE*SUCCESS != orte*ras*base_open()) {
./tools/ompi*info/components.cc:313:  component*map["ras"] = &orte*ras*base.ras_opened;
./tools/ompi*info/components.cc:315:  if (ORTE*SUCCESS != orte*rmaps*base_open()) {
./tools/ompi*info/components.cc:318:  component*map["rmaps"] = &orte*rmaps*base.available_components;
./tools/ompi*info/components.cc:320:  if (ORTE*SUCCESS != orte*rml*base_open()) {
./tools/ompi*info/components.cc:323:  component*map["rml"] = &orte*rml*base_components;
./tools/ompi*info/components.cc:325:  if (ORTE*SUCCESS != orte*routed*base_open()) {
./tools/ompi*info/components.cc:328:  component*map["routed"] = &orte*routed*base_components;
./tools/ompi*info/components.cc:330:  if (ORTE*SUCCESS != orte*plm*base_open()) {
./tools/ompi*info/components.cc:333:  component*map["plm"] = &orte*plm*base.available_components;
./tools/ompi*info/components.cc:336:  if (ORTE*SUCCESS != orte*snapc*base_open()) {
./tools/ompi*info/components.cc:339:  component*map["snapc"] = &orte*snapc*base*components*available;
./tools/ompi*info/components.cc:342:  if (ORTE*SUCCESS != orte*filem*base_open()) {
./tools/ompi*info/components.cc:345:  component*map["filem"] = &orte*filem*base*components*available;
./tools/ompi*info/components.cc:480:        (void) orte*grpcomm*base*close();
./tools/ompi*info/components.cc:481:        (void) orte*ess*base*close();
./tools/ompi*info/components.cc:482:        (void) orte*show*help*finalize();
./tools/ompi*info/components.cc:483:#if ORTE*DISABLE*FULL*SUPPORT
./tools/ompi*info/components.cc:485:        (void) orte*snapc*base*close();
./tools/ompi*info/components.cc:487:        (void) orte*filem*base*close();
./tools/ompi*info/components.cc:488:        (void) orte*iof*base*close();
./tools/ompi*info/components.cc:489:        (void) orte*plm*base*close();
./tools/ompi*info/components.cc:490:        (void) orte*odls*base*close();
./tools/ompi*info/components.cc:491:        (void) orte*rmaps*base*close();
./tools/ompi*info/components.cc:492:        (void) orte*ras*base*close();
./tools/ompi*info/components.cc:493:        (void) orte*rml*base*close();
./tools/ompi*info/components.cc:494:        (void) orte*routed*base*close();
./tools/ompi*info/components.cc:497:        (void) orte*errmgr*base*close();
./tools/ompi*info/ompi*info.cc:43:#include "orte/runtime/runtime.h"
./tools/ompi*info/ompi*info.cc:44:#include "orte/util/show_help.h"
./tools/ompi*info/ompi*info.cc:65:const string ompi*info::type*orte = "orte";
./tools/ompi*info/ompi*info.cc:83:    orte*show*help("help-ompi_info.txt", "lib-call-fail", true, 
./tools/ompi*info/ompi*info.cc:91:    orte*show*help("help-ompi_info.txt", "lib-call-fail", true, 
./tools/ompi*info/ompi*info.cc:140:      orte*show*help("help-ompi*info.txt", "lib-call-fail", true, "mca*base*open", **FILE*_, *_LINE*_ );
./tools/ompi*info/ompi*info.cc:159:      orte*show*help("help-ompi_info.txt", "usage", true, usage);
./tools/ompi*info/ompi*info.cc:185:  ompi*info::mca*types.push_back("orte");
./tools/ompi*info/ompi*info.cc:219:#if ORTE*DISABLE*FULL_SUPPORT
./tools/ompi*info/ompi*info.h:45:  extern const std::string type_orte;
./tools/ompi*info/param.cc:40:#include "orte/util/show*help.h"
./tools/ompi*info/param.cc:129:          orte*show*help("help-ompi*info.txt", "usage", true, usage);
./tools/ompi*info/param.cc:440:          orte*show*help("help-ompi*info.txt", "usage", true, usage);
./tools/ompi*info/param.cc:527:  const string mpirun*prefix*by*default(ORTE*WANT*ORTERUN*PREFIX*BY_DEFAULT ?
./tools/ompi_info/version.cc:29:#include "orte/version.h"
./tools/ompi*info/version.cc:142:  out("Open RTE", type*orte + ":version:full",
./tools/ompi*info/version.cc:144:                       ORTE*MAJOR*VERSION, ORTE*MINOR_VERSION, 
./tools/ompi*info/version.cc:145:                       ORTE*RELEASE_VERSION, 
./tools/ompi*info/version.cc:146:                       ORTE*GREEK_VERSION,
./tools/ompi*info/version.cc:147:                       ORTE*WANT*SVN, ORTE*SVN_R));
./tools/ompi*info/version.cc:149:      ORTE*SVN_R);
./tools/ompi*info/version.cc:151:      ORTE*RELEASE_DATE);
./tools/ompi-probe/ompi-probe.c:46:#include "orte/mca/errmgr/errmgr.h"
./tools/ompi-probe/ompi-probe.c:47:#include "orte/mca/rml/rml.h"
./tools/ompi-probe/ompi-probe.c:48:#include "orte/util/proc_info.h"
./tools/ompi-probe/ompi-probe.c:49:#include "orte/runtime/orte_globals.h"
./tools/ompi-profiler/ompi-profiler.c:58:} orte*profile*node_t;
./tools/ompi-profiler/ompi-profiler.c:59:static void node*constructor(orte*profile*node*t *ptr)
./tools/ompi-profiler/ompi-profiler.c:64:static void node*destructor(orte*profile*node*t *ptr)
./tools/ompi-profiler/ompi-profiler.c:71:OBJ*CLASS*INSTANCE(orte*profile*node_t,
./tools/ompi-profiler/ompi-profiler.c:82:} orte*profile*t;
./tools/ompi-profiler/ompi-profiler.c:83:static void profile*constructor(orte*profile_t *ptr)
./tools/ompi-profiler/ompi-profiler.c:90:static void profile*destructor(orte*profile_t *ptr)
./tools/ompi-profiler/ompi-profiler.c:102:OBJ*CLASS*INSTANCE(orte*profile*t,
./tools/ompi-profiler/ompi-profiler.c:152:    orte*profile*node_t *node;
./tools/ompi-profiler/ompi-profiler.c:153:    orte*profile*t *profile, *frame;
./tools/ompi-profiler/ompi-profiler.c:322:            node = (orte*profile*node_t*)item;
./tools/ompi-profiler/ompi-profiler.c:326:                profile = (orte*profile*t*)item2;
./tools/ompi-profiler/ompi-profiler.c:331:                    frame = (orte*profile*t*)itemold;
./tools/ompi-profiler/ompi-profiler.c:340:                frame = OBJ*NEW(orte*profile_t);
./tools/ompi-profiler/ompi-profiler.c:353:            frame = (orte*profile*t*)itemold;
./tools/ompi-profiler/ompi-profiler.c:381:    orte*profile*node_t *node;
./tools/ompi-profiler/ompi-profiler.c:382:    orte*profile*t *profile;
./tools/ompi-profiler/ompi-profiler.c:413:            node = (orte*profile*node_t*)item;
./tools/ompi-profiler/ompi-profiler.c:420:        node = OBJ*NEW(orte*profile*node*t);
./tools/ompi-profiler/ompi-profiler.c:438:            profile = (orte*profile*t*)item;
./tools/ompi-profiler/ompi-profiler.c:446:        profile = OBJ*NEW(orte*profile_t);
./tools/ompi-server/ompi-server.c:22:#include "orte_config.h"
./tools/ompi-server/ompi-server.c:23:#include "orte/constants.h"
./tools/ompi-server/ompi-server.c:44:#include "orte/util/show_help.h"
./tools/ompi-server/ompi-server.c:52:#include "orte/util/name_fns.h"
./tools/ompi-server/ompi-server.c:53:#include "orte/mca/errmgr/errmgr.h"
./tools/ompi-server/ompi-server.c:54:#include "orte/mca/rml/rml.h"
./tools/ompi-server/ompi-server.c:56:#include "orte/runtime/runtime.h"
./tools/ompi-server/ompi-server.c:57:#include "orte/runtime/orte_globals.h"
./tools/ompi-server/ompi-server.c:58:#include "orte/runtime/orte*data*server.h"
./tools/ompi-server/ompi-server.c:87:    { "orte", "no_daemonize", NULL, '\0', NULL, "no-daemonize", 0,
./tools/ompi-server/ompi-server.c:109:        fprintf(stderr, "OPAL failed to initialize -- orted aborting\n");
./tools/ompi-server/ompi-server.c:117:    if (ORTE*SUCCESS != (ret = opal*cmd*line*parse(cmd_line, false,
./tools/ompi-server/ompi-server.c:121:        orte*show*help("help-ompi-server.txt", "ompiserver:usage", false,
./tools/ompi-server/ompi-server.c:131:        orte*show*help("help-ompi-server.txt", "ompiserver:usage", false,
./tools/ompi-server/ompi-server.c:143:    /* if debug is set, then set orte*debug*flag so that the data server
./tools/ompi-server/ompi-server.c:147:        putenv("OMPI*MCA*orte_debug=1");
./tools/ompi-server/ompi-server.c:186:    if (ORTE*SUCCESS != (ret = orte*init(ORTE_TOOL))) {
./tools/ompi-server/ompi-server.c:195:        rml*uri = orte*rml.get*contact*info();
./tools/ompi-server/ompi-server.c:208:                orte_finalize();
./tools/ompi-server/ompi-server.c:218:    if (ORTE*SUCCESS != (ret = orte*data*server*init())) {
./tools/ompi-server/ompi-server.c:220:        orte_finalize();
./tools/ompi-server/ompi-server.c:264:        opal*output(0, "%s ompi-server: up and running!", ORTE*NAME*PRINT(ORTE*PROC*MY*NAME));
./tools/ompi-server/ompi-server.c:273:    if (ORTE*SUCCESS != (ret = orte*finalize())) {
./tools/ompi-server/ompi-server.c:274:        ORTE*ERROR*LOG(ret);
./tools/ompi-server/ompi-server.c:284:        opal*output(0, "%s ompi-server: finalizing", ORTE*NAME*PRINT(ORTE*PROC*MY*NAME));
./tools/ompi-server/ompi-server.c:288:    if (ORTE*SUCCESS != (ret = orte*finalize())) {
./tools/ompi-server/ompi-server.c:289:        ORTE*ERROR*LOG(ret);
```