Jan/Feb 2015 OMPI Developer's Meeting
=====

Developers:

Please answer this Doodle to help us pick the date for the meeting:

  [http://doodle.com/poll/fzr9vebqpsh37ii6](http://doodle.com/poll/fzr9vebqpsh37ii6)

The location will be in Dallas, TX, USA at the IBM facilities.  More details to follow, but hotels and the IBM facilities are apparently within a taxi ride of the hotel (i.e., significantly closer than the Cisco facilities).

  [IBM Dallas Innovation Center](https://www-304.ibm.com/partnerworld/wps/servlet/ContentHandler/isv_inv_tsp_iic_dallas_overview)  [gmap](https://www.google.com/maps/place/1177+S+Belt+Line+Rd,+Coppell,+TX+75019/@32.9287846,-97.002822,13.42z/data=!4m2!3m1!1s0x864c296f709543e3:0x966c0fc04fc6fb79)

1177 South Beltline Road
Coppell, Texas 75019

  We've been told there are a number of hotels that will shuttle both to/from DFW and the IBM Innovation Center.  Geoff Paulsen is working on a list now, and will update once he has a list of hotels.

## Suggested topics:

1. Now that high-speed networks can be accessed via multiple network stacks (and multiple Open MPI components), users are getting confused about how to (un)select specific networks.  We need to figure out a better / easier way for users to convey what they want.  See http://www.open-mpi.org/community/lists/devel/2015/10/18154.php for more detail.
1. Mellanox/LANL have raised a good point that customers do not want to have multiple different Open MPI installations in their environments (e.g., Vendor A OMPI and Vendor B OMPI and community OMPI).
   1. How can a customer have a single OMPI installation, but still have vendor/distribution-specific enhancements?
   1. Or is that the wrong question -- should we really be working to enable individual component distribution?  This would disallow vendors from distributing patches to core.
1. Can we double check that all vendor Open MPI distributions are appropriately marked?  E.g., via `--with-ident-string`?  Not sure how to do this other than to ask each vendor/distribution -- perhaps we should default to "Unknown distribution" and have the nightly/release scripts set the official strings...?