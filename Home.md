
Open MPI Bug and Resource tracker
=====

 * [Login](https://svn.open-mpi.org/trac/ompi/login)
 * [Register for an account](https://svn.open-mpi.org/trac/ompi/register) (if you have an SVN account, use your SVN username/password to login)
 * [Reset your password](https://svn.open-mpi.org/trac/ompi/reset_password)

 * Known Issues
    * [["1.7 series"|KnownIssues1.7]]

Developer Information
-----

 * Engineering / developer meetings
   * [[June 24-26, 2014, Chicago, IL USA|Jun14Meeting]]
   * [[December 12-13, 2013, Chicago, IL USA|Dec13Meeting]]
   * [[June 3-4, 2013, San Jose CA USA|Jun13Meeting]]
   * [[December 2012, San Jose CA USA|Dec12Meeting]]
   * [[June 6-8 2012, San Jose, CA USA|June12Meeting]]
   * [[May 3-5 2011, Oak Ridge, TN, USA|May11Meeting]]
   * [[Sep 8-10 2010, Stuttgart, Germany|Sep10Meeting]]
   * [[Feb 25-27 2009, Louisville, KY, USA|Feb09Meeting]]
   * [[Feb 11, 2009, San Jose, CA USA|Feb09Meetingsjc]]
   * [[Dec 2008, Menlo Park, CA, USA|Dec08Meeting]]
     * [[Meeting notes|Dec08MeetingNotes]]
   * [[September 1-2 2008, Dublin, Ireland|Sep08Meeting]]
   * [[mid-July 2008, Louisville, KY, USA|July08Meeting]]
   * [[June-July 2008, Menlo Park, CA, USA|June08Meeting]]

 * [[2014 SVN write access summer cleaning|2014-SVN-summer-cleaning]]
 * [[2012 SVN write access summer cleaning|2012-SVN-summer-cleaning]]

 * Open MPI Portability
   * [[General notes on writing portable code|GeneralPortability]]
   * [[Escape sequences for printf()-like functions|PrintfCodes]]
   * Specific Ports:
     * [[Microsoft Windows|WindowsPort]]
     * [[Cray XT-3/XT-4|CrayXT3]]
   * [[Cross Compiling|CrossCompiling]]

 * Features
   * [[Generic symbol visibility support|Visibility]]
   * [[Heterogeneous support|Heterogeneous]]
   * [[multi-lib support|MultiLib]]
     * [[Creating wrapper compilers with 32 & 64 bit support|compilerwrapper3264]]
   * [[Fault Tolerance|FaultTolerance]]
     * [[Checkpoint/Restart Process Fault Tolerance|ProcessFT_CR]]
     * [[Multi Automatic Protocols Fault Tolerant Framework|EventLog_CR]]
     * [[On-the-fly Recovery with the Recovery Supervisor/Service (RecoS) Framework|RecoS]]
   * [[IPv6 Support|IPv6Support]]
   * [[Thread Safety Support|ThreadSafetySupport]]
   * [[Implementing Progress Threads|ProgressThreads]]
   * [[OpenMPI and Process Affinity: A primer for the hopelessly confused|ProcessAffinity]]
   * [[Modex-less Launches: How to get faster and more scalable launches|ModexlessLaunch]]
   * [[Process placement|ProcessPlacement]]

 * Using Trac and Subversion
   * [[How to make SVN commit messages affect Trac tickets|TracSVNCommitMessages]]
   * [[How to submit a bug or enhancement|SubmittingBugs]]
   * [[How to submit a changeset move request (CMR)|SubmittingChangesetMoveReqs]]
   * [[How bugs will be managed by the Release Managers|RMManagementOfBugs]]
   * [[How CMRs get processed by the Gatekeeper(s)|ProcessingChangesetMoveReqs]]

 * Development Documents
   * [[Are you a new developer to the Open MPI project?|NewDeveloper]]
   * [[Open MPI project infrastructure|infrastructure]]
   * [[How to maintain a tmp branch|TmpBranchMaint]] (see also the [[Mercurial|UsingMercurial]] wiki page)
   * [[Mailing lists used by the Open MPI development team|MailingLists]]
   * [[Development Process|DevProcess]]
   * [[Coding Style|CodingStyle]]
   * [[Developer Configure Options|developer-ConfigureOptions]]
   * [[Using Compiler Attributes|CompilerAttributes]]
   * [[Development Docs|DevelDocs]]
   * [[Importing 3rd Party Code into Open MPI|VendorImport]]
   * [[Technical Guidelines (draft)|TechnicalGuidelines]]
   * [[Coverity Prevent web tool guidelines|Coverity]]
   * [[Everything you wanted to know about linkers but were too afraid to ask|Linkers]]
   * [Open MPI's Certifying Authority SSL certificate](http://www.cs.indiana.edu/Facilities/FAQ/Mail/csci.crt) (import this into your browser to avoid SSL certificate warnings)
   * [[How to write / add FAQ entries to the Open MPI web site|OMPIFAQEntries]]
   * [[How to use Mercurial with Subversion for Open MPI development|UsingMercurial]]
   * [[The role of autogen.pl in components and frameworks|devel-Autogen]]
   * [[How to add a new component to Open MPI|devel-CreateComponent]]
   * [[How to add a new framework to Open MPI|devel-CreateFramework]]
   * [[How to add an experimental MPI interface in Open MPI|MPIExtensions]]
   * [[How to test a branch before merging back into trunk of Open MPI|HowtoTesting]]
   * [[Guidelines for MCA / MPI_T parameter levels|MCAParamLevels]]
 
 * Design Documents 
   * [[CPU / Network Topology Description|OnHostTopologyDescription]]
   * [[BTL Semantics Description (or Discovery as the case may be)|BTLSemantics]]
   * [[Plans for extracting BTLs into an independent layer|BTLExtraction]]
   * [[Error Messages|ErrorMessages]] How to handle error messages in the Open MPI stack. Also known as OPAL_SOS
   * [[Network Failover Support for IB Networks|HCAFailover]]
   * [[Hierarchical Topology Framework|HiTopo]]
   * [[Cray XE Port|CrayXEPort]]
   * [[Runtime Interposition Project|Runtime_Interposition]] (Code named: Pineapple)
   * [[ORTE Out-of-Band v2.0|OOBv2.0]]

 * [[MPI Conformance|MPIConformance]]

 * Release documents
   * General information
     * [[Release methodology|ReleaseMethodology]]
     * [[Release procedures|ReleaseProcedures]]
       * [[Manual tests to conduct before releasing|ManualReleaseTests]]
     * [[Release Manager management of bugs|RMManagementOfBugs]] (in general, may be superseded by individual release managers/series requirements)
     * [[How to submit Changeset Move Requests (CMRs)|SubmittingChangesetMoveReqs]]
   * v1.8 series
     * [milestone:"Open MPI 1.8" v1.8 milestone]
     * [milestone:"Open MPI 1.8.1" v1.8.1 milestone]
   * [[v1.7 series|Releasev17]]
     * [milestone:"Open MPI 1.7" v1.7 milestone]
     * [milestone:"Open MPI 1.7.1" v1.7.1 milestone]
     * [milestone:"Open MPI 1.7.2" v1.7.2 milestone]
     * [milestone:"Open MPI 1.7.3" v1.7.3 milestone]
     * [milestone:"Open MPI 1.7.4" v1.7.4 milestone]
     * [milestone:"Open MPI 1.7.5" v1.7.5 milestone]
   * v1.6 series
     * [milestone:"Open MPI 1.6" v1.6 milestone]
     * [milestone:"Open MPI 1.6.1" v1.6.1 milestone]
     * [milestone:"Open MPI 1.6.2" v1.6.2 milestone]
     * [milestone:"Open MPI 1.6.3" v1.6.3 milestone]
     * [milestone:"Open MPI 1.6.4" v1.6.4 milestone]
     * [milestone:"Open MPI 1.6.5" v1.6.5 milestone]
     * [milestone:"Open MPI 1.6.6" v1.6.6 milestone]
   * v1.5 series
     * [milestone:"Open MPI 1.5" v1.5 milestone]
     * [milestone:"Open MPI 1.5.1" v1.5.1 milestone]
     * [milestone:"Open MPI 1.5.2" v1.5.2 milestone]
     * [milestone:"Open MPI 1.5.3" v1.5.3 milestone]
     * [milestone:"Open MPI 1.5.4" v1.5.4 milestone]
     * [milestone:"Open MPI 1.5.5" v1.5.5 milestone]
    * v1.4 series
     * [milestone:"Open MPI 1.4" v1.4 milestone]
     * [milestone:"Open MPI 1.4.1" v1.4.1 milestone]
     * [milestone:"Open MPI 1.4.2" v1.4.2 milestone]
     * [milestone:"Open MPI 1.4.3" v1.4.3 milestone]
     * [milestone:"Open MPI 1.4.4" v1.4.4 milestone]
     * [milestone:"Open MPI 1.4.5" v1.4.5 milestone]
    * v1.3 series
     * [milestone:"Open MPI 1.3" v1.3 milestone]
     * [milestone:"Open MPI 1.3.1" v1.3.1 milestone]
     * [milestone:"Open MPI 1.3.2" v1.3.2 milestone]
     * [milestone:"Open MPI 1.3.3" v1.3.3 milestone]
     * [milestone:"Open MPI 1.3.4" v1.3.4 milestone]
   * v1.2 series
     * [milestone:"Open MPI 1.2" v1.2 milestone]
     * [milestone:"Open MPI 1.2.1" 1.2.1 milestone]
     * [milestone:"Open MPI 1.2.2" 1.2.2 milestone]
     * [milestone:"Open MPI 1.2.3" 1.2.3 milestone]
     * [milestone:"Open MPI 1.2.4" 1.2.4 milestone]
     * [milestone:"Open MPI 1.2.5" 1.2.5 milestone]
     * [milestone:"Open MPI 1.2.6" 1.2.6 milestone]
     * [milestone:"Open MPI 1.2.7" 1.2.7 milestone]
     * [milestone:"Open MPI 1.2.8" 1.2.8 milestone]
     * [milestone:"Open MPI 1.2.9" 1.2.9 milestone]
   * v1.1 series
     * [milestone:"Open MPI 1.1" v1.1 milestone]
     * [milestone:"Open MPI 1.1.1" v1.1.1 milestone]
     * [milestone:"Open MPI 1.1.2" v1.1.2 milestone]
     * [milestone:"Open MPI 1.1.3" v1.1.3 milestone]
     * [milestone:"Open MPI 1.1.4" v1.1.4 milestone]

 * Administrative documents
   * [[Administrative rules|Admistrative-rules]]

 * ORTE documents
   * [[Hostfile Usage Plan|HostFilePlan]]
   * [[Design for IOF 2.0|IOFDesign]]
 
 * Runtime environment
   * [[Requirements for a RTE used with Open MPI|RTERequirements]]
   * Current state of the runtime
       * [[List of current frameworks and what they do, and diagram of how they interact|OrteFrameworks]]
       * [[Sample use cases showing how frameworks are used|OrteUseCases]]
   * [[ORTE Scalability Plan and Measurements|ORTEScalabilityTesting]]