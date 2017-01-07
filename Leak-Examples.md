This page is a place holder for some small Java test programs that leak memory.

Here is Exhibit A, the leaker.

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
