# AddVsIncrement: Use roTimeSpan microseconds instead of roDateTime milliseconds

Source: [rokucommunity/bsbench#10](https://github.com/rokucommunity/bsbench/pull/10), 2026-04-03. Copied from the PR description.

The device and Roku OS version weren't recorded, so these numbers aren't part of the structured results or the website.

**roDateTime**
```
********************************************************************
           AddVsIncrement 
********************************************************************
‌
add (Warming up)
add (Running 1,662,898 iterations x 5 samples)
add (sample 1 of 5: 3,319,157 ops/sec,  501ms)
add (sample 2 of 5: 3,299,400 ops/sec,  504ms)
add (sample 3 of 5: 3,359,389 ops/sec,  495ms)
add (sample 4 of 5: 3,352,617 ops/sec,  496ms)
add (sample 5 of 5: 3,345,871 ops/sec,  497ms)
add (Done: avg 3,335,287 ops/sec)
‌
increment (Warming up)
increment (Running 1,677,500 iterations x 5 samples)
increment (sample 1 of 5: 3,375,251 ops/sec,  497ms)
increment (sample 2 of 5: 3,382,056 ops/sec,  496ms)
increment (sample 3 of 5: 3,388,888 ops/sec,  495ms)
increment (sample 4 of 5: 3,382,056 ops/sec,  496ms)
increment (sample 5 of 5: 3,382,056 ops/sec,  496ms)
increment (Done: avg 3,382,062 ops/sec)
‌‌
AddVsIncrement -- RESULTS:
__________________________________________________
add: --------- 3,335,287 ops/sec (slowest)
increment: --- 3,382,062 ops/sec (fastest)
```

**roTimeSpan**
```
********************************************************************

           AddVsIncrement 
********************************************************************
‌
add (Warming up)
add (Running 1,675,404 iterations x 5 samples)
add (sample 1 of 5: 3,339,447 ops/sec,  501ms)
add (sample 2 of 5: 3,369,895 ops/sec,  497ms)
add (sample 3 of 5: 3,363,515 ops/sec,  498ms)
add (sample 4 of 5: 3,370,600 ops/sec,  497ms)
add (sample 5 of 5: 3,354,155 ops/sec,  499ms)
add (Done: avg 3,359,522 ops/sec)
‌
increment (Warming up)
increment (Running 1,677,361 iterations x 5 samples)
increment (sample 1 of 5: 3,361,532 ops/sec,  498ms)
increment (sample 2 of 5: 3,364,748 ops/sec,  498ms)
increment (sample 3 of 5: 3,355,554 ops/sec,  499ms)
increment (sample 4 of 5: 3,357,717 ops/sec,  499ms)
increment (sample 5 of 5: 3,354,386 ops/sec,  500ms)
increment (Done: avg 3,358,787 ops/sec)
‌
‌AddVsIncrement -- RESULTS:
__________________________________________________
add: --------- 3,359,522 ops/sec (fastest)
increment: --- 3,358,787 ops/sec (slowest)
```
