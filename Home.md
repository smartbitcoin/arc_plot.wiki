Welcome to the arc_plot wiki!

Benchmark:

Hardware:

CPU :AMD Ryzen Threadripper 3970X 32-Core

RAM: 32G x 8 ddr4 3200

NIC: 10G x 2

SSD: Solidigm P41 plus 512G x 2 

NRD: 128G PC with 10G NIC  x 2


Operation system:

ubuntu server 22.04

![image](https://user-images.githubusercontent.com/5984485/203686279-40040b15-7b91-4d30-a3cf-b7ff92597888.png)

details:

1. arc_plot pure SSD
```
****************************************************************************************
**                                 Phase 1: creating plot                             **
****************************************************************************************
[P1] Table 1 took 5.51479 sec
[P1] Table 2 took 42.6492 sec, found 4294893547 matches
[P1] Table 3 took 68.4493 sec, found 4294938264 matches
[P1] Table 4 took 117.731 sec, found 4295005521 matches
[P1] Table 5 took 87.9599 sec, found 4295065726 matches
[P1] Table 6 took 90.1143 sec, found 4294982689 matches
[P1] Table 7 took 55.8487 sec, found 4295108712 matches
Phase 1 took 468.29 sec

****************************************************************************************
**                                 Phase 2: compressing plot                          **
****************************************************************************************
[prescan] took 57.0832 sec
[P2] Table 2.a took 21.8227 sec, wrote 3428875723 right entries
[P2] Table 2.b took 23.7209 sec, wrote 3429398865 left entries, 3429398865 final
[P2] Table 3.a took 38.3869 sec, wrote 3439441152 right entries
[P2] Table 3.b took 23.0038 sec, wrote 3439966417 left entries, 3439966417 final
[P2] Table 4.a took 41.3585 sec, wrote 3466170921 right entries
[P2] Table 4.b took 23.2038 sec, wrote 3466223691 left entries, 3466223691 final
[P2] Table 5.a took 67.7095 sec, wrote 3532737553 right entries
[P2] Table 5.b took 23.4739 sec, wrote 3533115052 left entries, 3533115052 final
[P2] Table 6.a took 38.3463 sec, wrote 3713483684 right entries
[P2] Table 6.b took 24.5758 sec, wrote 3713766798 left entries, 3713766798 final
[P2] Table 7.a took 30.1715 sec, wrote 4293601384 right entries
[P2] Table 7.b took 27.9555 sec, wrote 4295108712 left entries, 4294967296 final
Phase 2 took 454.9 sec, wrote 21877438119 entries to final plot

****************************************************************************************
**                                 Phase 3: writting plot                             **
****************************************************************************************
[P3] Starting to write C1 and C3 tables
[P3] Finished writing C1 and C3 tables
[P3] Writing C2 table
[P3] Finished writing C2 table
Phase 3 took 68.0923 sec, final plot size is 108836692910 bytes
Total plot creation time was 991.298 sec (16.5216 min)

****************************************************************************************
**                                 Plotting Done!                                     **
****************************************************************************************
```

2. arc_plot 32G ram, 256G NRD
```
****************************************************************************************
**                                 Phase 1: creating plot                             **
****************************************************************************************
[P1] Table 1 took 5.39076 sec
[P1] Table 2 took 42.7377 sec, found 4294834121 matches
[P1] Table 3 took 65.919 sec, found 4294621334 matches
[P1] Table 4 took 70.0787 sec, found 4294229591 matches
[P1] Table 5 took 66.389 sec, found 4293591875 matches
[P1] Table 6 took 61.3797 sec, found 4292276823 matches
[P1] Table 7 took 56.5156 sec, found 4289480701 matches
Phase 1 took 368.431 sec

****************************************************************************************
**                                 Phase 2: compressing plot                          **
****************************************************************************************
[prescan] took 57.0274 sec
[P2] Table 2.a took 7.90927 sec, wrote 3428122844 right entries
[P2] Table 2.b took 23.5248 sec, wrote 3429116726 left entries, 3429116726 final
[P2] Table 3.a took 32.7736 sec, wrote 3439105146 right entries
[P2] Table 3.b took 22.8106 sec, wrote 3439262453 left entries, 3439262453 final
[P2] Table 4.a took 33.6844 sec, wrote 3464823760 right entries
[P2] Table 4.b took 22.73 sec, wrote 3465035106 left entries, 3465035106 final
[P2] Table 5.a took 33.6922 sec, wrote 3531131105 right entries
[P2] Table 5.b took 23.5921 sec, wrote 3531185118 left entries, 3531185118 final
[P2] Table 6.a took 35.8406 sec, wrote 3710437456 right entries
[P2] Table 6.b took 24.0929 sec, wrote 3710607122 left entries, 3710607122 final
[P2] Table 7.a took 13.519 sec, wrote 4288628733 right entries
[P2] Table 7.b took 26.3847 sec, wrote 4289480701 left entries, 4289480701 final
Phase 2 took 370.167 sec, wrote 21864687226 entries to final plot

****************************************************************************************
**                                 Phase 3: writting plot                             **
****************************************************************************************
[P3] Starting to write C1 and C3 tables
[P3] Finished writing C1 and C3 tables
[P3] Writing C2 table
[P3] Finished writing C2 table
Phase 3 took 65.679 sec, final plot size is 108760500645 bytes
Total plot creation time was 804.292 sec (13.4049 min)

****************************************************************************************
**                                 Plotting Done!                                     **
****************************************************************************************
```

3. arc_plot 110G local ram + SSD
```
****************************************************************************************
**                                 Phase 1: creating plot                             **
****************************************************************************************
[P1] Table 1 took 5.32608 sec
[P1] Table 2 took 42.0602 sec, found 4294845518 matches
[P1] Table 3 took 62.9052 sec, found 4294729229 matches
[P1] Table 4 took 67.167 sec, found 4294407627 matches
[P1] Table 5 took 62.6725 sec, found 4293815454 matches
[P1] Table 6 took 58.9387 sec, found 4292753776 matches
[P1] Table 7 took 56.6716 sec, found 4290463780 matches
Phase 1 took 355.749 sec

****************************************************************************************
**                                 Phase 2: compressing plot                          **
****************************************************************************************
[prescan] took 56.7361 sec
[P2] Table 2.a took 16.8891 sec, wrote 3428514105 right entries
[P2] Table 2.b took 24.9613 sec, wrote 3429195086 left entries, 3429195086 final
[P2] Table 3.a took 31.5139 sec, wrote 3439257263 right entries
[P2] Table 3.b took 23.739 sec, wrote 3439466981 left entries, 3439466981 final
[P2] Table 4.a took 31.8489 sec, wrote 3465179334 right entries
[P2] Table 4.b took 23.2509 sec, wrote 3465285413 left entries, 3465285413 final
[P2] Table 5.a took 32.4846 sec, wrote 3531422203 right entries
[P2] Table 5.b took 24.0105 sec, wrote 3531529869 left entries, 3531529869 final
[P2] Table 6.a took 34.517 sec, wrote 3710804627 right entries
[P2] Table 6.b took 25.186 sec, wrote 3711143970 left entries, 3711143970 final
[P2] Table 7.a took 11.1048 sec, wrote 4288825380 right entries
[P2] Table 7.b took 26.3145 sec, wrote 4290463780 left entries, 4290463780 final
Phase 2 took 376.468 sec, wrote 21867085099 entries to final plot

****************************************************************************************
**                                 Phase 3: writting plot                             **
****************************************************************************************
[P3] Starting to write C1 and C3 tables
[P3] Finished writing C1 and C3 tables
[P3] Writing C2 table
[P3] Finished writing C2 table
Phase 3 took 68.478 sec, final plot size is 108774635831 bytes
Total plot creation time was 800.709 sec (13.3451 min)

****************************************************************************************
**                                 Plotting Done!                                     **
****************************************************************************************
```
4. arc_plot 256G ramdisk

```
****************************************************************************************
**                                 Phase 1: creating plot                             **
****************************************************************************************
[P1] Table 1 took 5.33066 sec
[P1] Table 2 took 41.9503 sec, found 4294799863 matches
[P1] Table 3 took 61.562 sec, found 4294531277 matches
[P1] Table 4 took 64.7935 sec, found 4294066410 matches
[P1] Table 5 took 61.8058 sec, found 4293143696 matches
[P1] Table 6 took 58.0425 sec, found 4291248566 matches
[P1] Table 7 took 55.2932 sec, found 4287582883 matches
Phase 1 took 348.786 sec

****************************************************************************************
**                                 Phase 2: compressing plot                          **
****************************************************************************************
[prescan] took 56.4062 sec
[P2] Table 2.a took 9.79171 sec, wrote 3427904105 right entries
[P2] Table 2.b took 22.7524 sec, wrote 3429055846 left entries, 3429055846 final
[P2] Table 3.a took 30.9993 sec, wrote 3438944442 right entries
[P2] Table 3.b took 22.9796 sec, wrote 3439206411 left entries, 3439206411 final
[P2] Table 4.a took 31.2938 sec, wrote 3464606437 right entries
[P2] Table 4.b took 22.7766 sec, wrote 3464765454 left entries, 3464765454 final
[P2] Table 5.a took 32.0287 sec, wrote 3530489502 right entries
[P2] Table 5.b took 22.6896 sec, wrote 3530597319 left entries, 3530597319 final

[P2] Table 6.a took 33.4513 sec, wrote 3709362915 right entries
[P2] Table 6.b took 24.1914 sec, wrote 3709476298 left entries, 3709476298 final
[P2] Table 7.a took 10.9935 sec, wrote 4285551267 right entries
[P2] Table 7.b took 24.7312 sec, wrote 4287582883 left entries, 4287582883 final
Phase 2 took 359.345 sec, wrote 21860684211 entries to final plot

****************************************************************************************
**                                 Phase 3: writting plot                             **
****************************************************************************************
[P3] Starting to write C1 and C3 tables
[P3] Finished writing C1 and C3 tables
[P3] Writing C2 table
[P3] Finished writing C2 table
Phase 3 took 54.4701 sec, final plot size is 108735832202 bytes
Total plot creation time was 762.615 sec (12.7102 min)

****************************************************************************************
**                                 Plotting Done!                                     **
****************************************************************************************
```
5. madmax 32G + NRD
```
[P1] Table 1 took 5.79455 sec
[P1] Table 2 took 49.1147 sec, found 4294916065 matches
[P1] Table 3 took 64.1874 sec, found 4294796909 matches
[P1] Table 4 took 74.7921 sec, found 4294715013 matches
[P1] Table 5 took 71.5422 sec, found 4294447992 matches
[P1] Table 6 took 68.8861 sec, found 4293898220 matches
[P1] Table 7 took 55.2064 sec, found 4292819672 matches
Phase 1 took 389.545 sec
[P2] max_table_size = 4294967296
[P2] Table 7 scan took 5.18224 sec
[P2] Table 7 rewrite took 27.5337 sec, dropped 0 entries (0 %)
[P2] Table 6 scan took 12.9717 sec
[P2] Table 6 rewrite took 27.1066 sec, dropped 581410761 entries (13.5404 %)
[P2] Table 5 scan took 12.368 sec
[P2] Table 5 rewrite took 25.0034 sec, dropped 762096854 entries (17.7461 %)
[P2] Table 4 scan took 12.5399 sec
[P2] Table 4 rewrite took 24.6379 sec, dropped 828903246 entries (19.3005 %)
[P2] Table 3 scan took 16.4577 sec
[P2] Table 3 rewrite took 26.1244 sec, dropped 855090188 entries (19.9099 %)
[P2] Table 2 scan took 16.4375 sec
[P2] Table 2 rewrite took 25.6028 sec, dropped 865600453 entries (20.1541 %)
Phase 2 took 244.91 sec
Wrote plot header with 252 bytes
[P3-1] Table 2 took 25.192 sec, wrote 3429315612 right entries
[P3-2] Table 2 took 27.639 sec, wrote 3429315612 left entries, 3429315612 final
[P3-1] Table 3 took 23.8974 sec, wrote 3439706721 right entries
[P3-2] Table 3 took 27.5758 sec, wrote 3439706721 left entries, 3439706721 final
[P3-1] Table 4 took 23.1264 sec, wrote 3465811767 right entries
[P3-2] Table 4 took 25.8885 sec, wrote 3465811767 left entries, 3465811767 final
[P3-1] Table 5 took 30.2932 sec, wrote 3532351138 right entries
[P3-2] Table 5 took 31.253 sec, wrote 3532351138 left entries, 3532351138 final
[P3-1] Table 6 took 28.8651 sec, wrote 3712487459 right entries
[P3-2] Table 6 took 29.4849 sec, wrote 3712487459 left entries, 3712487459 final
[P3-1] Table 7 took 140.037 sec, wrote 4292819672 right entries
[P3-2] Table 7 took 38.9045 sec, wrote 4292819672 left entries, 4292819672 final
Phase 3 took 456.069 sec, wrote 21872492369 entries to final plot
[P4] Starting to write C1 and C3 tables
[P4] Finished writing C1 and C3 tables
[P4] Writing C2 table
[P4] Finished writing C2 table
Phase 4 took 70.9819 sec, final plot size is 108807066654 bytes
Total plot creation time was 1161.55 sec (19.3592 min)
```
6 madmax 110G + SSD
```
[P1] Table 1 took 5.63703 sec
[P1] Table 2 took 46.6336 sec, found 4295128199 matches
[P1] Table 3 took 58.4611 sec, found 4295155488 matches
[P1] Table 4 took 67.9397 sec, found 4295153626 matches
[P1] Table 5 took 66.7835 sec, found 4295193527 matches
[P1] Table 6 took 64.7482 sec, found 4295134892 matches
[P1] Table 7 took 54.7547 sec, found 4295198598 matches
Phase 1 took 364.965 sec
[P2] max_table_size = 4295198598
[P2] Table 7 scan took 5.20845 sec
[P2] Table 7 rewrite took 22.6104 sec, dropped 0 entries (0 %)
[P2] Table 6 scan took 12.5477 sec
[P2] Table 6 rewrite took 25.8998 sec, dropped 581359765 entries (13.5353 %)
[P2] Table 5 scan took 11.963 sec
[P2] Table 5 rewrite took 25.2211 sec, dropped 762136457 entries (17.7439 %)
[P2] Table 4 scan took 12.1058 sec
[P2] Table 4 rewrite took 24.4444 sec, dropped 828977823 entries (19.3003 %)
[P2] Table 3 scan took 11.7442 sec
[P2] Table 3 rewrite took 24.9095 sec, dropped 855199754 entries (19.9108 %)
[P2] Table 2 scan took 11.9389 sec
[P2] Table 2 rewrite took 24.5588 sec, dropped 865674096 entries (20.1548 %)
Phase 2 took 225.492 sec
Wrote plot header with 252 bytes
[P3-1] Table 2 took 20.7226 sec, wrote 3429454103 right entries
[P3-2] Table 2 took 20.2793 sec, wrote 3429454103 left entries, 3429454103 final
[P3-1] Table 3 took 20.7476 sec, wrote 3439955734 right entries
[P3-2] Table 3 took 20.22 sec, wrote 3439955734 left entries, 3439955734 final
[P3-1] Table 4 took 20.6146 sec, wrote 3466175803 right entries
[P3-2] Table 4 took 20.2352 sec, wrote 3466175803 left entries, 3466175803 final
[P3-1] Table 5 took 21.2944 sec, wrote 3533057070 right entries
[P3-2] Table 5 took 20.575 sec, wrote 3533057070 left entries, 3533057070 final
[P3-1] Table 6 took 22.7089 sec, wrote 3713775127 right entries
[P3-2] Table 6 took 21.4139 sec, wrote 3713775127 left entries, 3713775127 final
[P3-1] Table 7 took 23.3481 sec, wrote 4295198598 right entries
[P3-2] Table 7 took 25.062 sec, wrote 4294967296 left entries, 4294967296 final
Phase 3 took 260.892 sec, wrote 21877385133 entries to final plot
[P4] Starting to write C1 and C3 tables
[P4] Finished writing C1 and C3 tables
[P4] Writing C2 table
[P4] Finished writing C2 table
Phase 4 took 76.0771 sec, final plot size is 108836482634 bytes
Total plot creation time was 927.476 sec (15.4579 min)
```
7 bladebit 96G ram cache + SSD
```
[Bladebit Disk Plotter]
 Heap size      : 11.56 GiB ( 11840.27 MiB )
 Cache size     : 96.00 GiB ( 98304.00 MiB )
 Bucket count   : 64
 Alternating I/O: true
 F1  threads    : 32
 FP  threads    : 32
 C   threads    : 32
 P2  threads    : 32
 P3  threads    : 32
 I/O threads    : 1
 Temp1 block sz : 4096
 Temp2 block sz : 4096
 Temp1 path     : /ssd/tmp/
 Temp2 path     : /ssd/tmp/
 I/O metrices enabled.
 Allocating memory
WARNING: Forcing warm start for testing.
Warm start: Pre-faulting memory pages...
Memory initialized.

Generating plot 1 / 1: 80c19f94c403a101ee153171e02bb0545426d24ca41257e81ac6fc51b05a8ec9

Started plot.
Running Phase 1
Table 1: F1 generation
Generating f1...
Finished f1 generation in 5.60 seconds. 
Table 1 I/O wait time: 5.60 seconds.
 Table 1 Disk Write Metrics:
  Average write throughput 5901.02 MiB ( 6187.67 MB ) or 5.76 GiB ( 6.19 GB ).
  Total size written: 32799.71 MiB ( 34392.99 MB ) or 32.03 GiB ( 34.39 GB ).
  Total write commands: 8193.

Table 2
 Sorting      : Completed in 15.50 seconds.
 Distribution : Completed in 3.43 seconds.
 Matching     : Completed in 10.66 seconds.
 Fx           : Completed in 16.78 seconds.
Completed table 2 in 47.95 seconds with 4294918721 entries.
Table 2 I/O wait time: 0.56 seconds.
 Table 2 I/O Metrics:
  Average read throughput 7494.61 MiB ( 7858.67 MB ) or 7.32 GiB ( 7.86 GB ).
  Total size read: 32799.71 MiB ( 34392.99 MB ) or 32.03 GiB ( 34.39 GB ).
  Total read commands: 8192.
  Average write throughput 3294.24 MiB ( 3454.26 MB ) or 3.22 GiB ( 3.45 GB ).
  Total size written: 100398.60 MiB ( 105275.56 MB ) or 98.05 GiB ( 105.28 GB ).
  Total write commands: 12417.

Table 3
 Sorting      : Completed in 23.34 seconds.
 Distribution : Completed in 5.71 seconds.
 Matching     : Completed in 12.16 seconds.
 Fx           : Completed in 13.73 seconds.
Completed table 3 in 72.59 seconds with 4294896024 entries.
Table 3 I/O wait time: 0.92 seconds.
 Table 3 I/O Metrics:
  Average read throughput 4280.48 MiB ( 4488.41 MB ) or 4.18 GiB ( 4.49 GB ).
  Total size read: 65582.80 MiB ( 68768.56 MB ) or 64.05 GiB ( 68.77 GB ).
  Total read commands: 12288.
  Average write throughput 2566.45 MiB ( 2691.11 MB ) or 2.51 GiB ( 2.69 GB ).
  Total size written: 146477.27 MiB ( 153592.55 MB ) or 143.04 GiB ( 153.59 GB ).
  Total write commands: 16450.

Table 4
 Sorting      : Completed in 24.03 seconds.
 Distribution : Completed in 6.23 seconds.
 Matching     : Completed in 14.18 seconds.
 Fx           : Completed in 16.48 seconds.
Completed table 4 in 69.51 seconds with 4294689744 entries.
Table 4 I/O wait time: 2.61 seconds.
 Table 4 I/O Metrics:
  Average read throughput 8941.64 MiB ( 9375.99 MB ) or 8.73 GiB ( 9.38 GB ).
  Total size read: 98349.91 MiB ( 103127.35 MB ) or 96.04 GiB ( 103.13 GB ).
  Total read commands: 12288.
  Average write throughput 2514.08 MiB ( 2636.20 MB ) or 2.46 GiB ( 2.64 GB ).
  Total size written: 146471.43 MiB ( 153586.42 MB ) or 143.04 GiB ( 153.59 GB ).
  Total write commands: 16450.

Table 5
 Sorting      : Completed in 24.38 seconds.
 Distribution : Completed in 5.69 seconds.
 Matching     : Completed in 12.43 seconds.
 Fx           : Completed in 14.95 seconds.
Completed table 5 in 74.19 seconds with 4294466509 entries.
Table 5 I/O wait time: 0.56 seconds.
 Table 5 I/O Metrics:
  Average read throughput 5839.32 MiB ( 6122.97 MB ) or 5.70 GiB ( 6.12 GB ).
  Total size read: 98345.11 MiB ( 103122.32 MB ) or 96.04 GiB ( 103.12 GB ).
  Total read commands: 12288.
  Average write throughput 2559.43 MiB ( 2683.76 MB ) or 2.50 GiB ( 2.68 GB ).
  Total size written: 146464.02 MiB ( 153578.66 MB ) or 143.03 GiB ( 153.58 GB ).
  Total write commands: 16450.

Table 6
 Sorting      : Completed in 23.83 seconds.
 Distribution : Completed in 4.33 seconds.
 Matching     : Completed in 13.98 seconds.
 Fx           : Completed in 16.13 seconds.
Completed table 6 in 66.84 seconds with 4293976409 entries.
Table 6 I/O wait time: 2.38 seconds.
 Table 6 I/O Metrics:
  Average read throughput 8789.54 MiB ( 9216.50 MB ) or 8.58 GiB ( 9.22 GB ).
  Total size read: 98340.09 MiB ( 103117.05 MB ) or 96.04 GiB ( 103.12 GB ).
  Total read commands: 12288.
  Average write throughput 2047.46 MiB ( 2146.92 MB ) or 2.00 GiB ( 2.15 GB ).
  Total size written: 113688.71 MiB ( 119211.25 MB ) or 111.02 GiB ( 119.21 GB ).
  Total write commands: 16450.

Table 7
 Sorting      : Completed in 22.46 seconds.
 Distribution : Completed in 1.79 seconds.
 Matching     : Completed in 12.93 seconds.
 Fx           : Completed in 14.17 seconds.
Completed table 7 in 60.57 seconds with 4292866571 entries.
Table 7 I/O wait time: 0.45 seconds.
 Table 7 I/O Metrics:
  Average read throughput 6676.32 MiB ( 7000.63 MB ) or 6.52 GiB ( 7.00 GB ).
  Total size read: 65568.42 MiB ( 68753.47 MB ) or 64.03 GiB ( 68.75 GB ).
  Total read commands: 12288.
  Average write throughput 1596.00 MiB ( 1673.53 MB ) or 1.56 GiB ( 1.67 GB ).
  Total size written: 80895.81 MiB ( 84825.41 MB ) or 79.00 GiB ( 84.83 GB ).
  Total write commands: 12354.

Sorting F7 & Writing C Tables
Completed F7 tables in 33.79 seconds.
F7/C Tables I/O wait time: 21.34 seconds.
Finished Phase 1 in 431.07 seconds ( 7.2 minutes ).
Running Phase 2
Finished marking table 6 in 16.74 seconds.
Table 6 I/O wait time: 0.00 seconds.
Finished marking table 5 in 51.40 seconds.
Table 5 I/O wait time: 0.00 seconds.
Finished marking table 4 in 52.20 seconds.
Table 4 I/O wait time: 0.00 seconds.
Finished marking table 3 in 50.02 seconds.
Table 3 I/O wait time: 0.00 seconds.
Finished marking table 2 in 50.14 seconds.
Table 2 I/O wait time: 0.00 seconds.
 Phase 2 Total I/O wait time: 0.00 seconds.
Finished Phase 2 in 220.75 seconds ( 3.7 minutes ).
Running Phase 3
Compressing tables 1 and 2.
Step 1 Allocated 9830.69 / 11840.27 MiB
Step 2 using 6.80 / 11.56 GiB.
Table 1 now has 3429322370 / 4294918721 ( 79.85% ) entries.
Table 1 I/O wait time: 44.51 seconds.
Finished compressing tables 1 and 2 in 110.71 seconds.
Compressing tables 2 and 3.
Step 1 Allocated 11840.27 / 11840.27 MiB
Step 2 using 6.75 / 11.56 GiB.
Table 2 now has 3439722451 / 4294896024 ( 80.09% ) entries.
Table 2 I/O wait time: 39.48 seconds.
Finished compressing tables 2 and 3 in 112.43 seconds.
Compressing tables 3 and 4.
Step 1 Allocated 11840.27 / 11840.27 MiB
Step 2 using 6.75 / 11.56 GiB.
Table 3 now has 3465745188 / 4294689744 ( 80.70% ) entries.
Table 3 I/O wait time: 41.19 seconds.
Finished compressing tables 3 and 4 in 113.62 seconds.
Compressing tables 4 and 5.
Step 1 Allocated 11840.27 / 11840.27 MiB
Step 2 using 6.75 / 11.56 GiB.
Table 4 now has 3532371764 / 4294466509 ( 82.25% ) entries.
Table 4 I/O wait time: 41.95 seconds.
Finished compressing tables 4 and 5 in 114.95 seconds.
Compressing tables 5 and 6.
Step 1 Allocated 11840.27 / 11840.27 MiB
Step 2 using 6.75 / 11.56 GiB.
Table 5 now has 3712543696 / 4293976409 ( 86.46% ) entries.
Table 5 I/O wait time: 44.07 seconds.
Finished compressing tables 5 and 6 in 119.73 seconds.
Compressing tables 6 and 7.
Step 1 Allocated 11840.27 / 11840.27 MiB
Step 2 using 6.77 / 11.56 GiB.
Table 6 now has 4292866571 / 4292866571 ( 100.00% ) entries.
Table 6 I/O wait time: 54.94 seconds.
Finished compressing tables 6 and 7 in 125.04 seconds.
Writing P7 parks.
Finished writing P7 parks in 18.56 seconds.
P7 I/O wait time: 7.79 seconds
Finished Phase 3 in 715.06 seconds ( 11.9 minutes ).
Total plot I/O wait time: 305.81 seconds.
Waiting for plot file to complete pending writes...
Completed pending writes in 0.00 seconds.
Finished writing plot plot-k32-2022-11-15-15-07-80c19f94c403a101ee153171e02bb0545426d24ca41257e81ac6fc51b05a8ec9.plot.tmp.
Final plot table pointers: 
 Table 1:       1289578580 ( 0x000000004cdd6854 )
 Table 2:      16128767168 ( 0x00000003c15974c0 )
 Table 3:      30111037568 ( 0x0000000702c1f880 )
 Table 4:      44199093743 ( 0x0000000a4a78a5ef )
 Table 5:      58557978818 ( 0x0000000da253d8c2 )
 Table 6:      73649255768 ( 0x0000001125d67558 )
 Table 7:      91099513043 ( 0x0000001535f440d3 )
 C 1    :              252 ( 0x00000000000000fc )
 C 2    :          1717404 ( 0x00000000001a349c )
 C 3    :          1717580 ( 0x00000000001a354c )

Finished plotting in 1366.88 seconds ( 22.8 minutes ).
```

