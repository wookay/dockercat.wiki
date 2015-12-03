* coreos_production_vmware_ova.ova
 - https://coreos.com/os/docs/latest/booting-on-vmware.html

* 부팅
 - http://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=2104303
```
coreos.autologin
```

* 패스워드 설정
```
$ sudo passwd core
```

* 접속
```
$ ssh core@
```

* Docker Hub
 - https://hub.docker.com/r/julialang/julia/tags/

```
core@localhost ~ $ docker run -it --entrypoint="/opt/julia/bin/julia" julialang/julia:v0.4.1
               _
   _       _ _(_)_     |  A fresh approach to technical computing
  (_)     | (_) (_)    |  Documentation: http://docs.julialang.org
   _ _   _| |_  __ _   |  Type "?help" for help.
  | | | | | | |/ _` |  |
  | | |_| | | | (_| |  |  Version 0.4.1 (2015-11-08 10:33 UTC)
 _/ |\__'_|_|_|\__'_|  |  Official http://julialang.org/ release
|__/                   |  x86_64-unknown-linux-gnu

core@localhost ~ $ docker run -it --entrypoint="/opt/julia/bin/julia" julialang/julia:v0.5.0-dev
               _
   _       _ _(_)_     |  A fresh approach to technical computing
  (_)     | (_) (_)    |  Documentation: http://docs.julialang.org
   _ _   _| |_  __ _   |  Type "?help" for help.
  | | | | | | |/ _` |  |
  | | |_| | | | (_| |  |  Version 0.5.0-dev+1266 (2015-11-13 15:10 UTC)
 _/ |\__'_|_|_|\__'_|  |  Commit 7cda13f (19 days old master)
|__/                   |  x86_64-unknown-linux-gnu

julia>
```