I am aiming to make enhancements/fixes that fall in line with the priorities below.  Pull requests are welcome!

## Wider Distribution
Looking to package heapSpank leak detection functionality with existing/popular monitoring frameworks or containers.  See enhancements [#7](https://github.com/eostermueller/heapSpank/issues/7), [#8](https://github.com/eostermueller/heapSpank/issues/8) and [#10](https://github.com/eostermueller/heapSpank/issues/10) for details.
## More Definitive Leak Identification.
If it takes days to fill up and clear your old generation, heapSpank spank will show the 'leaky percentage' as 100% until the old gen is finally collected.  That's a classic false positive leak detection.  Hopefully work on enhancements [#4](https://github.com/eostermueller/heapSpank/issues/4) and [#15](https://github.com/eostermueller/heapSpank/issues/15) will help this situation.

## Low Overhead and High Easy of Use
Monitoring is useless if the tools causes too much overhead.  Likewise, memory leaks and other problems linger when easy to use, easy to install monitoring isn't available.
