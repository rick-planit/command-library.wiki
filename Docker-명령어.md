### Docker 명령어 
```shell
$docker system info
$docker search pgadmin
$docker pull
$docker stats 
```

### Container 관련
```shell
$docker container list
$docker container logs ac8ac037b9e7
$docker container exec -it ac8ac037b9e7 /bin/sh
$docker container stop ac8ac037b9e7
$docker container start ac8ac037b9e7
$docker container rm ac8ac037b9e7
```

### Image 관련
```shell
$docker image ls dpage/pgadmin4
$docker image rm dpage/pgadmin4
$docker cp ${컨테이터명}:/tmp/test.txt ./test.txt
$docker run ${컨테이너명} --entrypoint /bin/bash
#image export 
$docker save -o myimage.tar myimage:latest
#image import
$docker load -i /home/user/myimage.tar

```