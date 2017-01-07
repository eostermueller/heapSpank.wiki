This page is a place holder for some small Java test programs that leak memory.
Compile and run these yourself and hook up heapSpank to see how quickly you can identify a leak.

##  Exhibit A

This is a classic memory leak -- probably the most common one, too.

> package com.post.memory.leak;
> 
> import java.util.Map;
> 
> public class MemLeak {
>     public final String key;
>     
>     public MemLeak(String key) {
>         this.key =key;
>     }
>     
>     public static void main(String args[]) {
>         try {
>             Map map = System.getProperties();
>             
>             for(;;) {
>                 map.put(new MemLeak("key"), "value");
>             }
>         } catch(Exception e) {
>             e.printStackTrace();
>         }
>     }
> }

taken from [here](https://www.toptal.com/java/hunting-memory-leaks-in-java).  

##  Exhibit B

[This](http://stackoverflow.com/questions/6470651/creating-a-memory-leak-with-java) stackoverflow question shows a number of different examples of memory leaks.  I've got it on my todo list to package these up nicely for display and heapSpank demos.