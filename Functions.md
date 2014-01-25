Streams can be populated be processing functions of other streams. For example, a stream may be formed from the *mean* of other input streams. Whenever a data point is added to one of its predefined input streams, the most recent value is taken from each input and the mean of them all is taken.

The current predefined functions are:
* mean
* median
* min
* max