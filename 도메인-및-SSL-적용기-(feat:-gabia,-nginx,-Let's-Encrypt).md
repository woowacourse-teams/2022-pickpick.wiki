# 1. 프로젝트 구조 
 
 Web Server의 위치를 Spring 프로젝트가 존재하는 인스턴스에 둘 것이냐, Web Server용 인스턴스에 둘 것이냐는 논쟁이 벌어졌다. 결론부터 말하자면 우리는 Web Server용 인스턴스를 따로 생성했다.


![image](https://user-images.githubusercontent.com/53105735/182012342-9e63fe91-b8ba-4135-9e5f-30e3ac9237e1.png)


Web Server용 인스턴스를 따로 생성한 이유는 아래와 같다.

- access logging을 따로 관리할 수 있다.
- Spring project가 동작하는 IP나 port 정보를 숨길 수 있다.
- 인스턴스가 분리되어 시스템 안정성 측면에서 더 훌륭하다.
 

<br><br>

# 2. nginx 설치
> 설치 환경 - ubuntu jammy 22.04  
> 이 포스팅은 EC2 인스턴스 생성 및 환경 설정이 완료되었다는 가정 하에 진행합니다.

<br> 

### 1. 설치 명령어 실행
```
$ sudo apt update
$ sudo apt install nginx
```

<br>

### 2. IP 주소에 접속해 설치 확인

![무사히 설치가 완료된 화면](https://user-images.githubusercontent.com/53105735/182012359-c7b89acd-7370-4bef-83ad-6e85e24ad382.png)

<br><br>

# 3. 도메인 연동

### 1. 가비아 - 도메인 구매
- gabia. : https://www.gabia.com/
- 원하는 도메인을 검색해서 구매
- 서비스 관리에서 구매한 도메인 확인 가능

<br>

![image](https://user-images.githubusercontent.com/53105735/182012383-36ad3c6f-d9bc-451d-8b13-6cbd2335b748.png)

<br>

### 2. 가비아 - 레코드 설정
- My가비아 > DNS 관리툴 > 설정 > 레코드 수정
- Web Server가 설치된 인스턴스 IP로 레코드 등록

![레코드 수정 위치](https://user-images.githubusercontent.com/53105735/182012395-c169323c-7b2a-4f3a-8489-20c4a2141bb5.png)  
![레코드 추가](https://user-images.githubusercontent.com/53105735/182012400-6b882897-342e-4afb-8322-923f8e2d0bdb.png)

<br>

### 3. nginx - /etc/nginx/sites-available에 설정 파일 생성
- nginx 설정 파일은 /etc/conf/nginx.conf에 존재
- 해당 설정 파일에서는 /etc/nginx/sites-enabled의 파일들을 include함
- sites-enabled의 파일들은 sites-available의 파일들을 심볼릭 링크한 것

<br>
 
설정 파일 생성
```
$ vi /etc/nginx/sites-available/도메인명

# 예제: vi /etc/nginx/sites-available/jupjup.site
```

<br>

설정 파일
```
server {
	server_name 도메인명;

	access_log 액세스_로그파일_위치/로그파일명.log;
	error_log 에러_로그파일_위치/로그파일명.log;

	location / {
		proxy_pass 스프링_프로젝트_인스턴스의_IP주소;
		proxy_set_header X-Real-IP $remote_addr;
		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
		proxy_set_header Host $http_host;
	}
}
```

<br>

<details>
<summary>🔻 심볼릭 링크란?</summary>
<div markdown="1">

- 링크를 연결해 원본 파일을 직접 사용하는 것과 같은 효과를 내는 링크
- Windows의 바로가기와 유사한 개념
- 특정 폴더에 링크를 걸어 NAS, library 원본 파일을 사용하기 위해 사용

</div>
</details>

<br>

<details>
<summary>🔻 nginx.conf의 일부</summary>
<div markdown="1">
sites-enabled의 파일들을 include 하고 있다.

```
http {
  ...
  
  ##
  # Virtual Host Configs
  ##
  include /etc/nginx/conf.d/*.conf;
  include /etc/nginx/sites-enabled/*;
  
  ...
}
```

</div>
</details>

<br>

### 4. nginx - /etc/nginx/sites-enabled에 심볼릭 링크 생성
```
$ sudo ln -s /etc/nginx/sites-available/3에서_생성한_파일명 /etc/nginx/sites-enabled/3에서_생성한_파일명
```

<br>

### 5. nginx - 설정 파일 확인
```
$ sudo nginx -t
```
![설정 파일이 정상인 경우](https://user-images.githubusercontent.com/53105735/182013918-a0dd6681-5976-41ed-8af7-73838c5b96dc.png)

<br>
 

### 6. nginx - 재시작
```
$ sudo service nginx restart
```

<br><br>

# 4. SSL 적용
> 설치 환경 - ubuntu jammy 22.04
 
### 1. certbot 설치
- Ubuntu 18.04 이하: python-certbot-nginx 설치
- Ubuntu 18.04 이상: python3-certbot-nginx 설치
```
$ apt-get update
$ sudo apt-get install certbot
$ apt-get install python3-certbot-nginx
```

<br>

### 2. SSL/TLS 인증서 발급
- -d 도메인을 나열해 여러 도메인에 대해 인증서 발급 가능
- 해당 명령어 실행 후 아까 추가했던 설정 파일(/etc/nginx/sites-available/도메인명)을 보면 `# managed by Certbot` 주석이 달린 코드들이 추가된 것을 볼 수 있음
```
$ sudo certbot --nginx -d 도메인
$ sudo certbot --nginx -d 도메인 -d 서브도메인2 -d 서브도메인3
```
![인증서 발급 완료 화면 - 재발급인 상황이라 문구가 다를 수 있음](https://user-images.githubusercontent.com/53105735/182013952-62adc363-e9f8-4ed6-9d92-4074e3311487.png)

<br>

<details>
<summary>🔻 2-1. Could not automatically find a matching server block for 도메인명. Set the `server_name` directive to use the Nginx installer. 에러</summary>
<div markdown="1">
nginx에서 생성했던 설정 파일에 server_name이라는 필드가 있다. 해당 부분에 유효하지 않은 도메인명을 세팅하기 때문에 발생하는 에러다.

- (가비아의 경우) 레코드 추가 시 nginx 서버 IP 주소 오타 확인
- 도메인명에 오타 확인

</div>
</details>

<br>

<details>
<summary>🔻 2-2. The certificate was saved, but could not be installed (installer: nginx). After fixing the error shown below, try installing it again by running: 에러</summary>
<div markdown="1">
nginx 설정 파일 오류일 확률이 높다. 아래 명령어를 통해 nginx 설정 파일이 정상인지 확인해보자.

```
$ sudo nginx -t
```

또는 certbot 명령어를 통해 SSL/TLS 인증서를 발급 시 `certonly` 옵션을 넣지는 않았는지 확인해보자. 해당 옵션을 사용하는 경우 nginx 설정 파일에 SSL 적용을 위해 꼭 필요한, `# managed by Certbot` 주석과 함께 달린 코드들이 추가되지 않는다.
</div>
</details>
<details>

<br>

<summary>🔻 2-3. Client with the currently selected authenticator does not support any combination of challenges that will satisfy the CA. You may need to use an authenticator plugin that can do challenges over DNS. 에러</summary>
<div markdown="1">

`-d 도메인` 추가 시 와일드카드를 사용했을 때 발생한 문제이다. 와일드카드를 사용하지 않고 직접 도메인 목록을 나열하여 해결했다. 와일드카드를 꼭 사용하고 싶다면 [해당 링크](https://community.letsencrypt.org/t/failed-to-renew-certificate-client-with-the-currently-selected-authenticator-does-not-support-any-combination-of-challenges-that-will-satisfy-the-ca/128469/2)를 참고하기를 바란다.

```
# AS-IS
$ sudo certbot --nginx -d jupjup.site -d *.jupjup.site

# TO-DO
$ sudo certbot --nginx -d jupjup.site -d prod.jupjup.site -d dev.jupjup.site
```

</div>
</details>

<br>

### 3. nginx 재시작
```
$ sudo service nginx restart
```

<br>

***

참고

- https://ubuntu.com/tutorials/install-and-configure-nginx#2-installing-nginx
- https://velog.io/@juwon9733/가비아gabia를-이용한-도메인-서브-도메인-적용
- https://www.nginx.com/blog/using-free-ssltls-certificates-from-lets-encrypt-with-nginx/