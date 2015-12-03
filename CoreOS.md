# vmware에 설치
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

# 도커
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
```

```
core@localhost ~ $ docker run -it --entrypoint="/opt/julia/bin/julia" julialang/julia:v0.5.0-dev
               _
   _       _ _(_)_     |  A fresh approach to technical computing
  (_)     | (_) (_)    |  Documentation: http://docs.julialang.org
   _ _   _| |_  __ _   |  Type "?help" for help.
  | | | | | | |/ _` |  |
  | | |_| | | | (_| |  |  Version 0.5.0-dev+1266 (2015-11-13 15:10 UTC)
 _/ |\__'_|_|_|\__'_|  |  Commit 7cda13f (19 days old master)
|__/                   |  x86_64-unknown-linux-gnu

julia> Pkg.add("Distributions")

julia> using Distributions
INFO: Precompiling module Distributions...
```

* 새 이미지 추가
```
core@localhost ~ $ docker ps
CONTAINER ID        IMAGE                        COMMAND                  CREATED             STATUS              PORTS               NAMES
c3dd787365b6        julialang/julia:v0.5.0-dev   "/opt/julia/bin/julia"   9 minutes ago       Up 9 minutes

core@localhost ~ $ docker commit c3dd787365b6 julia-0.5dev
19e507d3209e7af3c33af0c132c41d39816e5f4160578e057c8d596de2016fa7
```

* 새 이미지로 실행
```
core@localhost ~ $ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
julia-0.5dev        latest              19e507d3209e        5 minutes ago       795.8 MB
julialang/julia     v0.4.1              5775fe1b170e        2 weeks ago         813.6 MB
julialang/julia     v0.5.0-dev          6b8f6d6dd657        2 weeks ago         788.7 MB
```

```
core@localhost ~ $ docker run -it --entrypoint="/opt/julia/bin/julia" julia-0.5dev
               _
   _       _ _(_)_     |  A fresh approach to technical computing
  (_)     | (_) (_)    |  Documentation: http://docs.julialang.org
   _ _   _| |_  __ _   |  Type "?help" for help.
  | | | | | | |/ _` |  |
  | | |_| | | | (_| |  |  Version 0.5.0-dev+1266 (2015-11-13 15:10 UTC)
 _/ |\__'_|_|_|\__'_|  |  Commit 7cda13f (19 days old master)
|__/                   |  x86_64-unknown-linux-gnu

julia> using Distributions
```