# 리눅스 일반계정으로 443, 80 (well known) port 열기

Linux에서 일반 계정으로 Tomcat을 80이나 443과 같은 낮은 포트로 실행하려면 몇 가지 방법을 사용할 수 있습니다. 이러한 포트는 일반적으로 루트 사용자만 사용할 수 있기 때문에 추가 설정이 필요합니다.

1. 포트 전달 (Port Forwarding)

iptables 또는 firewalld를 사용하여 80 또는 443 포트를 고급 포트(예: 8080, 8443)로 전달합니다.

예제: iptables를 사용하는 방법

### 80번 포트를 8080번으로 전달
sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080

### 443번 포트를 8443번으로 전달
sudo iptables -t nat -A PREROUTING -p tcp --dport 443 -j REDIRECT --to-port 8443

### 변경사항 저장
sudo apt-get install iptables-persistent
sudo netfilter-persistent save

장점

	•	Tomcat은 일반 사용자로 실행하되 고급 포트를 사용할 수 있습니다.
	•	기존의 Tomcat 설정을 크게 변경하지 않아도 됩니다.

단점

	•	iptables 설정에 대한 관리가 필요합니다.
	•	포트 전달이 제대로 작동하는지 확인해야 합니다.

2. CAP_NET_BIND_SERVICE 기능 사용

Linux의 capabilities 기능을 활용하여 Tomcat의 Java 실행 파일에 1024 이하 포트를 바인딩할 수 있는 권한을 부여합니다.

단계:

	1.	libcap 설치 (대부분의 배포판에 기본 설치되어 있음)

sudo apt-get install libcap2-bin # Ubuntu/Debian
sudo yum install libcap # CentOS/Red Hat

	2.	Java 실행 파일에 권한 추가

sudo setcap 'cap_net_bind_service=+ep' /path/to/java

	3.	Tomcat 실행

	•	일반 사용자 계정으로 Tomcat을 실행합니다.
	•	이제 Tomcat은 루트 권한 없이 80 또는 443 포트를 사용할 수 있습니다.

권한 확인

getcap /path/to/java

3. authbind 사용

authbind는 특정 포트를 일반 사용자에게 사용할 수 있게 하는 유틸리티입니다.

설정 방법:

	1.	authbind 설치

sudo apt-get install authbind

	2.	포트 접근 허용

	•	예를 들어, 80번 포트를 허용하려면:

sudo touch /etc/authbind/byport/80
sudo chmod 500 /etc/authbind/byport/80
sudo chown <user>:<group> /etc/authbind/byport/80

	3.	Tomcat 시작 스크립트 수정

	•	startup.sh 또는 직접 실행 시 authbind를 추가합니다.

authbind --deep ./startup.sh

4. 프록시 서버 사용

Apache, Nginx와 같은 프록시 서버를 앞단에 두고 Tomcat이 사용하는 포트(예: 8080, 8443)로 요청을 전달합니다.

Nginx 예제:

	1.	Nginx 설치

sudo apt-get install nginx

	2.	Nginx 설정 (/etc/nginx/sites-available/default)

server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}

	3.	Nginx 재시작

sudo systemctl restart nginx

5. Tomcat 포트 설정 변경

Tomcat의 기본 포트를 80과 443으로 변경한 뒤, 루트 권한으로 실행하는 방법이 있습니다. 하지만 이는 보안상 권장되지 않습니다. 대신 위의 방법 중 하나를 사용하는 것이 좋습니다.

요약

가장 추천되는 방법은 CAP_NET_BIND_SERVICE 또는 **authbind**를 사용하는 것입니다. 이 방법은 보안성을 유지하면서도 일반 사용자로 Tomcat을 실행할 수 있도록 해줍니다.