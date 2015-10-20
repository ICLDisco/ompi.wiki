Jan/Feb 2016 OMPI Developer's Meeting
=====

[Per the Doodle poll](http://doodle.com/poll/fzr9vebqpsh37ii6), we're looking at **February 23-25 (Tue-Thu)**.  IBM is trying to reserve space at their facility.  If they can do that, we'll be locked in to that week.

The goal would be to start first thing Tuesday morning (9am), and go until early afternoon Thursday.  Some people will be able to fly out Thursday afternoon; others can fly out Friday morning.

Location:

* [IBM Dallas Innovation Center web site](https://www-304.ibm.com/partnerworld/wps/servlet/ContentHandler/isv_inv_tsp_iic_dallas_overview)
* [Google Maps](https://www.google.com/maps/place/1177+S+Belt+Line+Rd,+Coppell,+TX+75019/@32.9287846,-97.002822,13.42z/data=!4m2!3m1!1s0x864c296f709543e3:0x966c0fc04fc6fb79)
* Street address: 1177 South Beltline Road, Coppell, Texas 75019 USA

We've been told there are a number of hotels that will shuttle both to/from DFW and the IBM Innovation Center.  Geoff Paulsen (@gpaulsen) is working on a list now, and will update once he has a list of hotels.

Attendees
-----

Local attendees:
 1. Jeff Squyres - Cisco
 1. Ralph Castain - Intel

## Suggested topics:

1. Now that high-speed networks can be accessed via multiple network stacks (and multiple Open MPI components), users are getting confused about how to (un)select specific networks.  We need to figure out a better / easier way for users to convey what they want.  See http://www.open-mpi.org/community/lists/devel/2015/10/18154.php for more detail.
1. Mellanox/LANL have raised a good point that customers do not want to have multiple different Open MPI installations in their environments (e.g., Vendor A OMPI and Vendor B OMPI and community OMPI).
   1. How can a customer have a single OMPI installation, but still have vendor/distribution-specific enhancements?
   1. Or is that the wrong question -- should we really be working to enable individual component distribution?  This would disallow vendors from distributing patches to core.
1. Can we double check that all vendor Open MPI distributions are appropriately marked?  E.g., via `--with-ident-string`?  Not sure how to do this other than to ask each vendor/distribution -- perhaps we should default to "Unknown distribution" and have the nightly/release scripts set the official strings...?
1. Re-discuss the separation of our libraries into libmpi, libopen-rte, and libopen-pal. Jeff and I recall that there was a reason we originally did this, but darned if we can remember it. However, when upstream projects are trying to link against portions of our project, and then also support apps that link against all of it, we run into conflicts (e.g., the ORTE being used by the upstream project may be different than the one being used by the OMPI installation). Slurping it all up into one library would resolve the problem - but we cannot recall if there are undesirable side-effects.
