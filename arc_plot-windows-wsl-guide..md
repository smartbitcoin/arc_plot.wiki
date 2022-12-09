arc_plot ubuntu 22.04 can run under windows wsl ( windows sub system for linux ).

1.  install wsl
run powershell as administrator

```
wsl --install
```
reboot after done.

2.  install ubuntu from microsoft store.

3.  allocate 128G ram to ubuntu
create a file: .wslconfig in your c:\users\yourname folder, and set as following , ( your memory config for run arc_plot, suggest 128GB)
```
[wsl2]
memory=128GB
```
in powershell:
```
wsl --shutdown
```
to make this config take effect.

4. all done ,restart your ubuntu 22.04 in app,
 arc_plot can run as same as in ubunut linux.

5. if you need add cuda support in WSL, please check nvidia's official method.

https://docs.nvidia.com/cuda/wsl-user-guide/index.html

hint:

in powershell
```
GET-CimInstance -query "SELECT * from Win32_DiskDrive"
```
will show the windows 's disk mapping name to wsl.  It will get much better performance using spare disk mount natively into wsl.
