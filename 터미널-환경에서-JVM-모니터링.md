

- Application Usage
```shell
ps -o pid,%mem,rss,vsize,command -C java | grep 443 | awk '{print $1, $2, $3/1024/1024 "GB", $4/1024/1024 "GB", $5}'
```

- gc count
```shell
jstat -gcutil 21877 1000 10
```

- Max Heap size
```shell
jhsdb jmap --heap --pid 21877
```

- java process id 확인
```shell
jps
```

- java process detail
```
jinfo [PID]
```

- jcmd
```
jcmd [PID] VM.info
jcmd [PID] GC.run
jcmd [PID] Thread.print
jcmd [PID] GC.heap_dump [파일 경로]
```

- jcmd - JFR
```
jcmd 12345 JFR.start name=MyRecording duration=10m filename=/tmp/myrecording.jfr
```