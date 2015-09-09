<!--
Original-Author: jesse 2014-11-19
Revised-by:
Reviewed-by:
Work in progress
-->

\markright{unfoldingWord \hfill Server Updates \hfill}


Server Updates
==========


Scheduling
----------

Preferred time is Sunday, 10PM Mountain, according to https://github.com/Door43/d43-en/graphs/punch-card.  Although anytime Sunday night should be acceptable as long as advance notice is given.

If there are kernel updates pending then you will need to notify users of downtime.  Use the [Information Messages plugin in Door43](https://door43.org/home?do=admin&page=message) and note downtime like so:

    The Door43 server may be unavailable for about 5 minutes starting at 5AM UTC (12AM EST).


Running
----------

With cssh:

    cssh us.door43.org jp.door43.org uk.door43.org


With mussh:

    # Review updates
    mussh -h us.door43.org jp.door43.org uk.door43.org -m 0 -b -c sudo yum check-update

    # Run updates
    mussh -h us.door43.org jp.door43.org uk.door43.org -m 0 -b -c sudo yum -y update
