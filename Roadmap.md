I am aiming to make enhancements/fixes that fall in line with the priorities below.  Pull requests are welcome!

* Wider distribution
  Looking to package heapSpank leak detection functionality with existing/popular monitoring frameworks or containers.  See enhancements #7, #8 and #10 for details.
* More definitive leak identification.  If it takes days to fill up and clear your old generation, heapSpank spank will show the 'leaky percentage' as 100% until the old gen is finally collected.  That's a classic false positive leak detection.  Hopefully work on enhancements #4 and #15 will help this situation.
  