*BatchManager* is a class used to control batch dispatch to Splunk HEC.

# BatchManager

*BatchManager* was designed to hold log events until *BatchIntervalInMilliseconds* or *BatchSizeCount* (see [configuration wiki](https://github.com/vtex/SplunkLogger/wiki/Configurations)) reach their limits.

We recommend start using *BatchIntervalInMilliseconds* equal 5000 and *BatchSizeCount* equal 10, that way after 10 logs or 5 seconds that will be send to Splunk