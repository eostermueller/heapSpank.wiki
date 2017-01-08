I'd like the priorities below to guide enhancements/fixes.  Pull requests are welcome!

## Wider Distribution
Looking to package heapSpank leak detection functionality with existing/popular monitoring frameworks or containers.  See enhancements [#7](https://github.com/eostermueller/heapSpank/issues/7), [#8](https://github.com/eostermueller/heapSpank/issues/8) and [#10](https://github.com/eostermueller/heapSpank/issues/10) for details.

## More Definitive Leak Identification
If it takes days to fill up and clear your old generation, heapSpank spank will show the 'leaky percentage' as 100% until the old gen is finally collected.  That's a classic false positive leak detection.  Hopefully work on enhancements [#4](https://github.com/eostermueller/heapSpank/issues/4) and [#15](https://github.com/eostermueller/heapSpank/issues/15) will help this situation.

## Personalization
Which classes eat up most of your heap?  Perhaps a large cache?  Coming soon, heapSpank will let you create a  'watch list' of the class names you care about the most.  In addition to the leakiest classes, the heapSpank watch list will show instance counts and byte consumption for the list of classes you configure.  Check out Issue #5.

## Low Overhead and High Ease of Use
Monitoring is useless if a tool causes too much overhead.  Likewise, memory leaks and other problems linger when easy to use, easy to install monitoring isn't available.
