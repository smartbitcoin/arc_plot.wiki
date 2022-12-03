test setup.

cpu: i9 13900KF ( default clock )

ram: ddr4 128G ( frequency from 2400 -  3900,  3200 downclock or over clock )

ssd: p41 plus x 2

result:

![Screenshot from 2022-12-02 22-01-21](https://user-images.githubusercontent.com/5984485/205419404-309e1db5-a138-423c-9a62-35878b5353e9.png)


details:


1. MM 110G ramdisk ( ddr4-3900 )
```
[P1] Table 1 took 5.92474 sec
[P1] Table 2 took 50.7041 sec, found 4294948869 matches
[P1] Table 3 took 74.3809 sec, found 4294906117 matches
[P1] Table 4 took 91.6956 sec, found 4294795114 matches
[P1] Table 5 took 89.9955 sec, found 4294665979 matches
[P1] Table 6 took 85.4419 sec, found 4294451770 matches
[P1] Table 7 took 59.6059 sec, found 4293992807 matches
Phase 1 took 457.754 sec
[P2] max_table_size = 4294967296
[P2] Table 7 scan took 4.32813 sec
[P2] Table 7 rewrite took 12.2623 sec, dropped 0 entries (0 %)
[P2] Table 6 scan took 21.9217 sec
[P2] Table 6 rewrite took 107.957 sec, dropped 581321524 entries (13.5366 %)
[P2] Table 5 scan took 31.8825 sec
[P2] Table 5 rewrite took 85.8171 sec, dropped 762016134 entries (17.7433 %)
[P2] Table 4 scan took 28.9649 sec
[P2] Table 4 rewrite took 36.9308 sec, dropped 828882633 entries (19.2997 %)
[P2] Table 3 scan took 29.0143 sec
[P2] Table 3 rewrite took 40.0664 sec, dropped 855106033 entries (19.9098 %)
[P2] Table 2 scan took 37.8253 sec
[P2] Table 2 rewrite took 35.2069 sec, dropped 865586778 entries (20.1536 %)
Phase 2 took 479.482 sec
Wrote plot header with 252 bytes
[P3-1] Table 2 took 16.5866 sec, wrote 3429362091 right entries
[P3-2] Table 2 took 23 sec, wrote 3429362091 left entries, 3429362091 final
[P3-1] Table 3 took 21.8443 sec, wrote 3439800084 right entries
[P3-2] Table 3 took 19.9104 sec, wrote 3439800084 left entries, 3439800084 final
[P3-1] Table 4 took 22.291 sec, wrote 3465912481 right entries
[P3-2] Table 4 took 17.5823 sec, wrote 3465912481 left entries, 3465912481 final
[P3-1] Table 5 took 22.7538 sec, wrote 3532649845 right entries
[P3-2] Table 5 took 18.9348 sec, wrote 3532649845 left entries, 3532649845 final
[P3-1] Table 6 took 25.7001 sec, wrote 3713130246 right entries
[P3-2] Table 6 took 19.6477 sec, wrote 3713130246 left entries, 3713130246 final
[P3-1] Table 7 took 16.1207 sec, wrote 4293992807 right entries
[P3-2] Table 7 took 23.0506 sec, wrote 4293992807 left entries, 4293992807 final
Phase 3 took 249.577 sec, wrote 21874847554 entries to final plot
[P4] Starting to write C1 and C3 tables
[P4] Finished writing C1 and C3 tables
[P4] Writing C2 table
[P4] Finished writing C2 table
Phase 4 took 28.3727 sec, final plot size is 108821847931 bytes
Total plot creation time was 1215.22 sec (20.2536 min)
```

2. arc_plot 110G ddr4-2400
```
****************************************************************************************
**                                 Phase 1: creating plot                             **
****************************************************************************************
[P1] Table 1 took 4.04782 sec
[P1] Table 2 took 46.4827 sec, found 4294896552 matches
[P1] Table 3 took 102.24 sec, found 4294806163 matches
[P1] Table 4 took 114.989 sec, found 4294567710 matches
[P1] Table 5 took 112.02 sec, found 4294229978 matches
[P1] Table 6 took 96.4061 sec, found 4293564321 matches
[P1] Table 7 took 75.9352 sec, found 4292276827 matches
Phase 1 took 552.653 sec

****************************************************************************************
**                                 Phase 2: compressing plot                          **
****************************************************************************************
[prescan] took 129.075 sec
[P2] Table 2.a took 13.0655 sec, wrote 3428988173 right entries
[P2] Table 2.b took 40.1547 sec, wrote 3429250001 left entries, 3429250001 final
[P2] Table 3.a took 94.2078 sec, wrote 3439651474 right entries
[P2] Table 3.b took 40.1354 sec, wrote 3439651474 left entries, 3439651474 final
[P2] Table 4.a took 94.7786 sec, wrote 3465565443 right entries
[P2] Table 4.b took 40.652 sec, wrote 3465618425 left entries, 3465618425 final
[P2] Table 5.a took 96.8906 sec, wrote 3531954194 right entries
[P2] Table 5.b took 41.3195 sec, wrote 3532115977 left entries, 3532115977 final
[P2] Table 6.a took 99.3681 sec, wrote 3712077492 right entries
[P2] Table 6.b took 44.0585 sec, wrote 3712134289 left entries, 3712134289 final
[P2] Table 7.a took 16.1691 sec, wrote 4292014683 right entries
[P2] Table 7.b took 29.0573 sec, wrote 4292276827 left entries, 4292276827 final
Phase 2 took 783.304 sec, wrote 21871046993 entries to final plot

****************************************************************************************
**                                 Phase 3: writting plot                             **
****************************************************************************************
[P3] Starting to write C1 and C3 tables
[P3] Finished writing C1 and C3 tables
[P3] Writing C2 table
[P3] Finished writing C2 table
Phase 3 took 29.7548 sec, final plot size is 108798779409 bytes
Total plot creation time was 1365.73 sec (22.7621 min)
```


3 arc_plot 110G ddr4-3200
```
****************************************************************************************
**                                 Phase 1: creating plot                             **
****************************************************************************************
[P1] Table 1 took 6.16934 sec
[P1] Table 2 took 41.7132 sec, found 4294764028 matches
[P1] Table 3 took 85.8268 sec, found 4294611348 matches
[P1] Table 4 took 95.5099 sec, found 4294233206 matches
[P1] Table 5 took 91.8381 sec, found 4293468319 matches
[P1] Table 6 took 78.7525 sec, found 4292175360 matches
[P1] Table 7 took 59.4412 sec, found 4289416751 matches
Phase 1 took 459.274 sec

****************************************************************************************
**                                 Phase 2: compressing plot                          **
****************************************************************************************
[prescan] took 101.009 sec
[P2] Table 2.a took 12.1696 sec, wrote 3428995908 right entries
[P2] Table 2.b took 30.1605 sec, wrote 3429048190 left entries, 3429048190 final
[P2] Table 3.a took 74.3761 sec, wrote 3439157626 right entries
[P2] Table 3.b took 30.6374 sec, wrote 3439314910 left entries, 3439314910 final
[P2] Table 4.a took 77.6131 sec, wrote 3464807751 right entries
[P2] Table 4.b took 30.777 sec, wrote 3465071850 left entries, 3465071850 final
[P2] Table 5.a took 79.0744 sec, wrote 3530995105 right entries
[P2] Table 5.b took 31.3872 sec, wrote 3531156599 left entries, 3531156599 final
[P2] Table 6.a took 82.4984 sec, wrote 3710386187 right entries
[P2] Table 6.b took 33.3751 sec, wrote 3710555873 left entries, 3710555873 final
[P2] Table 7.a took 17.1906 sec, wrote 4288826927 right entries
[P2] Table 7.b took 23.5789 sec, wrote 4289416751 left entries, 4289416751 final
Phase 2 took 628.174 sec, wrote 21864564173 entries to final plot

****************************************************************************************
**                                 Phase 3: writting plot                             **
****************************************************************************************
[P3] Starting to write C1 and C3 tables
[P3] Finished writing C1 and C3 tables
[P3] Writing C2 table
[P3] Finished writing C2 table
Phase 3 took 24.9281 sec, final plot size is 108759691646 bytes
Total plot creation time was 1112.39 sec (18.5398 min)
```

4. arc_plot 110G ddr4-3444
```
****************************************************************************************
**                                 Phase 1: creating plot                             **
****************************************************************************************
[P1] Table 1 took 5.92188 sec
[P1] Table 2 took 39.88 sec, found 4294892272 matches
[P1] Table 3 took 81.558 sec, found 4294780781 matches
[P1] Table 4 took 91.3235 sec, found 4294558106 matches
[P1] Table 5 took 88.1485 sec, found 4294151661 matches
[P1] Table 6 took 75.8139 sec, found 4293298411 matches
[P1] Table 7 took 57.4651 sec, found 4291588689 matches
Phase 1 took 440.129 sec

****************************************************************************************
**                                 Phase 2: compressing plot                          **
****************************************************************************************
[prescan] took 98.0479 sec
[P2] Table 2.a took 11.318 sec, wrote 3429072332 right entries
[P2] Table 2.b took 29.4219 sec, wrote 3429229108 left entries, 3429229108 final
[P2] Table 3.a took 72.9982 sec, wrote 3439568869 right entries
[P2] Table 3.b took 29.9069 sec, wrote 3439568869 left entries, 3439568869 final
[P2] Table 4.a took 75.8162 sec, wrote 3465546681 right entries
[P2] Table 4.b took 30.1034 sec, wrote 3465546681 left entries, 3465546681 final
[P2] Table 5.a took 77.5059 sec, wrote 3531929390 right entries
[P2] Table 5.b took 30.7301 sec, wrote 3531929390 left entries, 3531929390 final
[P2] Table 6.a took 81.1871 sec, wrote 3711696809 right entries
[P2] Table 6.b took 32.5443 sec, wrote 3711809728 left entries, 3711809728 final
[P2] Table 7.a took 16.3378 sec, wrote 4291261009 right entries
[P2] Table 7.b took 23.1804 sec, wrote 4291588689 left entries, 4291588689 final
Phase 2 took 613.549 sec, wrote 21869672465 entries to final plot

****************************************************************************************
**                                 Phase 3: writting plot                             **
****************************************************************************************
[P3] Starting to write C1 and C3 tables
[P3] Finished writing C1 and C3 tables
[P3] Writing C2 table
[P3] Finished writing C2 table
Phase 3 took 25.2806 sec, final plot size is 108790133835 bytes
Total plot creation time was 1078.97 sec (17.9829 min)
```

5. arc_plot 110G ddr4-3800
```
****************************************************************************************
**                                 Phase 1: creating plot                             **
****************************************************************************************
[P1] Table 1 took 3.4523 sec
[P1] Table 2 took 38.7097 sec, found 4294829369 matches
[P1] Table 3 took 73.1916 sec, found 4294796975 matches
[P1] Table 4 took 83.0203 sec, found 4294670172 matches
[P1] Table 5 took 81.3765 sec, found 4294393733 matches
[P1] Table 6 took 70.6808 sec, found 4293871077 matches
[P1] Table 7 algo c,  took 58.5519 sec, found 4292725384 matches
Phase 1 took 409.492 sec

****************************************************************************************
**                                 Phase 2: compressing plot                          **
****************************************************************************************
[prescan] took 83.5966 sec
[P2] Table 2.a took 10.7185 sec, wrote 3429031847 right entries
[P2] Table 2.b took 27.0702 sec, wrote 3429241098 left entries, 3429241098 final
[P2] Table 3.a took 64.3639 sec, wrote 3439430414 right entries
[P2] Table 3.b took 27.1426 sec, wrote 3439640092 left entries, 3439640092 final
[P2] Table 4.a took 66.8986 sec, wrote 3465342322 right entries
[P2] Table 4.b took 26.9413 sec, wrote 3465711952 left entries, 3465711952 final
[P2] Table 5.a took 68.0824 sec, wrote 3531838755 right entries
[P2] Table 5.b took 27.4252 sec, wrote 3532270309 left entries, 3532270309 final
[P2] Table 6.a took 71.3814 sec, wrote 3712335709 right entries
[P2] Table 6.b took 29.2068 sec, wrote 3712448950 left entries, 3712448950 final
[P2] Table 7.a took 13.6306 sec, wrote 4292266632 right entries
[P2] Table 7.b took 21.9743 sec, wrote 4292725384 left entries, 4292725384 final
Phase 2 took 543.288 sec, wrote 21872037785 entries to final plot

****************************************************************************************
**                                 Phase 3: writting plot                             **
****************************************************************************************
[P3] Starting to write C1 and C3 tables
[P3] Finished writing C1 and C3 tables
[P3] Writing C2 table
[P3] Finished writing C2 table
Phase 3 took 28.0967 sec, final plot size is 108804791853 bytes
Total plot creation time was 980.89 sec (16.3482 min)
```

6. arc_plot 110G ddr4-3900
```
****************************************************************************************
**                                 Phase 1: creating plot                             **
****************************************************************************************
[P1] Table 1 took 3.42744 sec
[P1] Table 2 took 38.2986 sec, found 4294747745 matches
[P1] Table 3 took 71.5574 sec, found 4294518168 matches
[P1] Table 4 took 81.6359 sec, found 4294004464 matches
[P1] Table 5 took 79.7312 sec, found 4293106163 matches
[P1] Table 6 took 69.7001 sec, found 4291232561 matches
[P1] Table 7 algo c,  took 57.2541 sec, found 4287492281 matches
Phase 1 took 402.14 sec

****************************************************************************************
**                                 Phase 2: compressing plot                          **
****************************************************************************************
[prescan] took 81.9079 sec
[P2] Table 2.a took 10.7815 sec, wrote 3428655283 right entries
[P2] Table 2.b took 26.3922 sec, wrote 3428969658 left entries, 3428969658 final
[P2] Table 3.a took 62.6454 sec, wrote 3438798703 right entries
[P2] Table 3.b took 26.6356 sec, wrote 3439113351 left entries, 3439113351 final
[P2] Table 4.a took 65.2385 sec, wrote 3464643174 right entries
[P2] Table 4.b took 26.4762 sec, wrote 3464696013 left entries, 3464696013 final
[P2] Table 5.a took 66.612 sec, wrote 3530247678 right entries
[P2] Table 5.b took 27.0078 sec, wrote 3530570994 left entries, 3530570994 final
[P2] Table 6.a took 70.1748 sec, wrote 3709067675 right entries
[P2] Table 6.b took 28.6538 sec, wrote 3709464339 left entries, 3709464339 final
[P2] Table 7.a took 13.3887 sec, wrote 4286378169 right entries
[P2] Table 7.b took 21.4834 sec, wrote 4287492281 left entries, 4287492281 final
Phase 2 took 532.41 sec, wrote 21860306636 entries to final plot

****************************************************************************************
**                                 Phase 3: writting plot                             **
****************************************************************************************
[P3] Starting to write C1 and C3 tables
[P3] Finished writing C1 and C3 tables
[P3] Writing C2 table
[P3] Finished writing C2 table
Phase 3 took 27.0636 sec, final plot size is 108733870775 bytes
Total plot creation time was 961.633 sec (16.0272 min)

```
