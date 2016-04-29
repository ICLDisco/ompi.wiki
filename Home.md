Using Git and Github
====================

* [[GitHub migration notes|GithubMigration]]

* [[Initial Git setup|InitialGitSetup]]
* [[Initial GitHub setup|InitialGitHubSetup]]
* [[Open MPI's Git repositories on Github|GithubRepos]]
* [[Open MPI Git best practices|GitBestPractices]]
* [Awesome flow chart on how to get out of Git messes](http://justinhileman.info/article/git-pretty/)
* ["How to undo almost anything in Git"](https://github.com/blog/2019-how-to-undo-almost-anything-with-git)
* [[How to make Git (Github) commit messages affect Github issues|GithubCommitMessages]]
* [[How to submit a bug or enhancement|SubmittingBugs]]
* [[How to submit a pull request (i.e., move code to a release branch)|SubmittingPullRequests]]
* [[How to submit an RFC|SubmittingRFCs]]
* [[How bugs will be managed by the Release Managers|RMManagementOfBugs]]
* [[How pull requests get processed by the Gatekeeper(s)|ProcessingPullRequests]]
* [[How to test pull request with Jenkins|PRJenkins]]
* [[How to use "bot:" commands in issues and pull requests|OmpiReleaseBotCommands]]

* [[Cheat sheet of Github emoji|http://www.emoji-cheat-sheet.com/]] :+1: :bowtie:

Development Documents
=====================

* DRAFT: [[User Migration Guide: 1.8.x and v1.10.x to v2.0.0]]
* DRAFT: [[Developer Migration Guide: v1.8.x and v1.10.x to v2.x]]
* [[Are you a new developer to the Open MPI project?|NewDeveloper]]
* [[Open MPI project infrastructure|infrastructure]]
* [[Mailing lists used by the Open MPI development team|MailingLists]]
* [[Development Process|DevProcess]]
* [[Coding Style|CodingStyle]]
* [[Developer Configure Options|developer-ConfigureOptions]]
* [[Using Compiler Attributes|CompilerAttributes]]
* [[Development Docs|DevelDocs]]
* [[Technical Guidelines (draft)|TechnicalGuidelines]]
* [[MPI Conformance|MPIConformance]]
* [[Coverity Prevent web tool guidelines|Coverity]]
* [[Everything you wanted to know about linkers but were too afraid to ask|Linkers]]
* [[How to write / add FAQ entries to the Open MPI web site|OMPIFAQEntries]]
* [[The role of autogen.pl in components and frameworks|devel-Autogen]]
* [[How to add a new component to Open MPI|devel-CreateComponent]]
* [[How to add a new framework to Open MPI|devel-CreateFramework]]
* [[How to add an experimental MPI interface in Open MPI|MPIExtensions]]
* [[Guidelines for MCA / MPI_T parameter levels|MCAParamLevels]]
* [[Owners of each component (i.e., owner.txt file table)|ComponentOwners]]

Weekly Telecon Agendas / Meetings
=================================
* [[Weekly Telecons - 2016|WeeklyTelcon-2016]]
* [[Weekly Telecons - 2015|WeeklyTelcon-2015]]

Engineering / developer meetings
================================

* [[Feb 22-25, 2016, Dallas, TX USA|Meeting-2016-02]]
   * [[Meeting Minutes - Geoff|Meeting-2016-02-Minutes]]
* [[June 22-25, 2015, San Jose, CA USA|Meeting-2015-06]]
* [[January 27-29, 2015, Dallas, TX USA|Meeting-2015-01]]
* [[June 24-26, 2014, Chicago, IL USA|Meeting-2014-06]]
* [[December 12-13, 2013, Chicago, IL USA|Meeting-2013-12]]
* [[June 3-4, 2013, San Jose CA USA|Meeting-2014-06]]
* [[December 2012, San Jose CA USA|Meeting-2012-12]]
* [[June 6-8 2012, San Jose, CA USA|Meeting-2012-06]]
* [[May 3-5 2011, Oak Ridge, TN, USA|Meeting-2011-05]]
* [[Sep 8-10 2010, Stuttgart, Germany|Meeting-2010-09]]
* [[Feb 25-27 2009, Louisville, KY, USA|Meeting-2009-02]]
* [[Feb 11, 2009, San Jose, CA USA|Meeting-2009-02-sjc]]
* [[Dec 2008, Menlo Park, CA, USA|Meeting-2008-12]]
  * [[Meeting notes|Meeting-2008-12-notes]]
* [[September 1-2 2008, Dublin, Ireland|Meeting-2008-09]]
* [[mid-July 2008, Louisville, KY, USA|Meeting-2008-07]]
* [[June-July 2008, Menlo Park, CA, USA|Meeting-2008-06]]

Periodic maintenance / logistics
================================

* [[2014 SVN write access summer cleaning|2014-SVN-summer-cleaning]]
* [[2012 SVN write access summer cleaning|2012-SVN-summer-cleaning]]

Open MPI Portability
====================

* [[General notes on writing portable code|GeneralPortability]]
* [[Escape sequences for printf()-like functions|PrintfCodes]]
* Specific Ports:
  * [[Microsoft Windows|WindowsPort]]
  * [[Cray XT-3/XT-4|CrayXT3]]

Features
========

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

Design Documents
================

* [[CPU / Network Topology Description|OnHostTopologyDescription]]
* [[BTL Semantics Description (or Discovery, as the case may be)|BTLSemantics]]
* [[Error Messages|ErrorMessages]] How to handle error messages in the Open MPI stack. Also known as OPAL_SOS
* [[Network Failover Support for IB Networks|HCAFailover]]
* [[Hierarchical Topology Framework|HiTopo]]
* [[Cray XE Port|CrayXEPort]]
* [[Runtime Interposition Project|Runtime_Interposition]] (Code named: Pineapple)
* [[ORTE Out-of-Band v2.0|OOBv2.0]]

Release documents
=================

* General information
  * [[Release methodology|ReleaseMethodology]]
  * [[Release procedures|ReleaseProcedures]]
    * [[Manual tests to conduct before releasing|ManualReleaseTests]]
  * [[Release Manager management of bugs|RMManagementOfBugs]] (in general, may be superseded by individual release managers/series requirements)
  * [[How to submit Pull Requests|InitialGitSetup#workflow-for-cherry-pick-model]]
* [[v1.7 series|Releasev17]]
* [[v2.0 series|Releasev20]]

Administrative documents
========================

* [[Administrative rules|Admistrative-rules]]

ORTE documents
==============

* [[Hostfile Usage Plan|HostFilePlan]]
* [[Design for IOF 2.0|IOFDesign]]

Runtime environment
===================

* [[Requirements for a RTE used with Open MPI|RTERequirements]]
* Current state of the runtime
  * [[List of current frameworks and what they do, and diagram of how they interact|OrteFrameworks]]
  * [[Sample use cases showing how frameworks are used|OrteUseCases]]
* [[ORTE Scalability Plan and Measurements|ORTEScalabilityTesting]]