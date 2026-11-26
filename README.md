# Docker 개발 워크스테이션 구축 및 검증

> 실습일: 2026-11-14  
> 추가 실행 검증일: 2026-11-26<br>
> 실습 환경: Windows · PowerShell · VS Code · Docker Desktop · Git  
> 확인 범위: 파일 생성·이동·삭제, 컨테이너 파일 권한, Docker 데몬, 웹 서버, 볼륨, Git 기록

초기 실습 화면과 추가 검증 결과를 구분해 기록했다. 2026-11-26에 실행한 명령, 출력, 검사 결과는 [추가 실행 검증 기록](<evidence/추가 실행 검증 기록.txt>)에 보관했다. 컨테이너·이미지 수와 Git 상태는 확인 시점에 따라 달라질 수 있다.

## 1. 프로젝트 개요

### 1.1 프로젝트 목적

본 프로젝트는 Windows PowerShell 환경에서 Docker와 Git을 사용하여 재현 가능한 개발 환경을 구성하고 그 작동을 검증하는 실습이다. Dockerfile을 통해 Nginx 이미지를 빌드하고 컨테이너를 실행하여 웹 접속과 포트 매핑을 검증한다. 별도의 Docker 볼륨을 이용해 임시 컨테이너 삭제 후에도 데이터가 유지되는지 확인하고, 발생한 문제의 원인과 해결 과정을 기록한다.

### 1.2 수행 내용

- VS Code와 PowerShell 작업 디렉터리 준비
- Docker Desktop 엔진 연결 확인과 장애 해결
- Dockerfile, `index.html` 작성 및 이미지 빌드
- 컨테이너 실행, 포트 연결, HTTP 로그 검증
- Docker 볼륨의 데이터 유지 확인
- Git 저장소 초기화, 파일 등록 및 첫 커밋
- 실행 화면과 트러블슈팅 증빙 정리

### 1.3 실제 디렉터리 구조와 설계 이유 (평가 #10)

```text
docker-workspace/
├── Dockerfile
├── index.html
├── README.md
└── evidence/
```

[Dockerfile](Dockerfile)은 이미지 제작법, [index.html](index.html)은 웹 서버가 제공하는 정적 페이지, [README](README.md)는 실습 절차와 분석을 담는다. [evidence/](evidence/)에는 캡처와 명령 실행 기록을 모아 실행 파일과 구분한다. 작은 정적 웹 프로젝트이므로 빌드 입력 두 파일을 루트에 두어 같은 위치에서 `docker build -t my-nginx .`를 실행할 수 있도록 했다. 로컬에는 Git 관리용 숨김 폴더도 있다.

실제 구조는 다음 명령으로 확인했다. 전체 파일 목록은 [평가 보완 실행 기록의 10번 항목](evidence/verification-terminal-2026-11-26.txt)에 있다.

```powershell
Get-ChildItem -Force | Select-Object Mode, Name
git ls-files --cached --others --exclude-standard
```

루트 목록의 실제 출력:

```text
Mode   Name
----   ----
d--h-- .git
d----- evidence
-a---- Dockerfile
-a---- index.html
-a---- README.md
```

현재 소스·문서·로그용 별도 폴더는 만들지 않았다. 프로그램이 커지면 역할별 폴더를 추가할 수 있지만, 현재 구조만으로 빌드 입력과 증빙을 찾을 수 있다.

## 2. 실행 환경

| 항목 | 확인 내용 |
|---|---|
| 호스트 운영체제 | Microsoft Windows 11 Pro, 빌드 `26300` (2026-11-26 확인) |
| 개발 도구 | Visual Studio Code |
| 터미널/셸 | Windows PowerShell `5.1.26100.9818` (2026-11-26 확인) |
| Docker 클라이언트/서버 버전 | 29.9.2 |
| Docker 실행 환경 | Docker Desktop · Linux 컨테이너 (WSL2 커널 사용) |
| Git 버전 | `2.56.0.windows.4` |
| 웹 서버 기반 이미지 | `nginx:alpine` |
| 프로젝트 디렉터리 | `docker-workspace` |

Docker 클라이언트만 보이던 시점에는 서버 연결이 실패했고, Docker Desktop을 시작한 뒤 같은 명령어에서 Server 정보가 출력되었다.

**오류 당시 화면**

![Docker 엔진 연결 실패](<evidence/Docker 엔진 연결 실패.png>)

**해결 후 `docker info` 화면**

![Docker 서버 정보 정상 출력](<evidence/Docker 서버 정보 정상 출력.png>)

### 2.1 Docker 클라이언트 버전 및 데몬 상태 명령

Docker 클라이언트(CLI)는 입력한 명령을 API 요청으로 Docker 데몬에 전달한다. 데몬은 이미지·컨테이너·네트워크·볼륨의 생성과 실행을 관리한다. 따라서 Docker Desktop 엔진이 꺼져 있으면 CLI 명령은 인식되더라도 데몬 연결이 실패할 수 있다. [Docker Engine 구조](https://docs.docker.com/engine/)를 참고했다.

Docker CLI 버전과 Docker 데몬 연결 상태를 별도로 확인했다. `docker --version`은 클라이언트 버전을 출력하고, `docker info`는 실행 중인 Docker 데몬의 서버 버전과 운영체제, 컨테이너·이미지 수를 출력한다. CLI 버전 출력만으로는 데몬이 실행 중이라고 판단할 수 없으므로 두 명령의 성공을 모두 확인했다.

```powershell
docker --version
docker info --format 'ServerVersion={{.ServerVersion}} OperatingSystem={{.OperatingSystem}} Containers={{.Containers}} Images={{.Images}}'
```

2026-11-26 실행 결과:

```text
Docker version 29.9.2, build a82e528
ServerVersion=29.9.2 OperatingSystem=Docker Desktop Containers=3 Images=2
```

클라이언트와 데몬 모두 Docker `29.9.2`이며 두 명령의 종료 코드가 `0`이었다. `docker info`가 서버 정보를 반환하므로 데몬 연결이 정상임을 확인했다. 이번 실행의 명령과 실제 출력은 [추가 실행 검증 기록](<evidence/추가 실행 검증 기록.txt>)에 있다. 이전 [요약 기록](<evidence/요약 기록.txt>)과 [보완 이미지](<evidence/보완 이미지.png>)의 컨테이너·이미지 수는 이번 결과와 구분한다.

평가 #3을 위해 요약 옵션 없는 `docker info`도 실행했다. Client와 Server 영역, Linux/WSL2 실행 환경을 포함한 **전체 출력**을 [평가 보완 실행 기록의 03번 항목](evidence/verification-terminal-2026-11-26.txt)에 저장했다.

```powershell
docker --version
docker info
```

### 2.2 hello-world 실행과 이미지 다운로드 흐름 (평가 #4)

```powershell
docker run --rm hello-world
```

실제 출력의 첫 안내문:

```text
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

종료 코드는 `0`이었다. 안내문 전체는 [평가 보완 실행 기록의 04번 항목](evidence/verification-terminal-2026-11-26.txt)에 있다. Docker는 실행에 필요한 이미지가 로컬에 없으면 레지스트리에서 내려받고, 그 이미지로 컨테이너를 생성해 프로그램을 실행한 뒤 출력을 CLI로 전달한다. 이번 `hello-world` 실행에서는 이미 로컬 이미지가 있어 다운로드 진행 메시지가 나오지 않았다. 이후 볼륨 실습에서는 로컬에 없던 `alpine:latest`의 다운로드 과정이 실제로 기록되었다.

`--rm`은 실행이 끝난 테스트 컨테이너를 자동 삭제한다. 이미지 자체를 삭제하는 옵션은 아니므로 `hello-world:latest` 이미지는 아래 목록에 남는다.

### 2.3 이미지와 컨테이너 전체 상태 (평가 #5)

이미지는 컨테이너 생성에 사용하는 읽기 전용 템플릿이고, 컨테이너는 그 이미지로 만든 실행 인스턴스다. 하나의 이미지로 여러 컨테이너를 만들 수 있으며, 종료된 컨테이너도 삭제하기 전까지 목록에 남는다. [Docker 객체 설명](https://docs.docker.com/get-started/docker-overview)을 참고했다.

```powershell
docker images
docker ps -a
```

2026-11-26 15:23에 실습용 임시 컨테이너를 정리한 뒤 확인한 전체 출력:

```text
IMAGE                ID             DISK USAGE   CONTENT SIZE   EXTRA
alpine:latest        f59abe656b69         13MB         3.94MB
hello-world:latest   1e4c05b897a7       25.9kB         9.49kB   U
my-nginx:latest      31eade5e6014       93.7MB         26.4MB   U
```

```text
CONTAINER ID   IMAGE                COMMAND                  CREATED          STATUS                      PORTS                                     NAMES
6099a05d68ef   hello-world:latest   "/hello"                 32 minutes ago   Exited (0) 32 minutes ago                                             strange_galois
747b9bad045e   hello-world          "/hello"                 9 days ago       Exited (0) 9 days ago                                                 sleepy_napier
ef1cbc572d7f   my-nginx             "/docker-entrypoint.…"   9 days ago       Up 31 minutes               0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   my-web
```

`docker ps`는 실행 중인 컨테이너만, `docker ps -a`는 종료된 컨테이너도 보여 준다. 위 두 `Exited (0)` 컨테이너는 이번 `--rm` 실습 전부터 있던 컨테이너이며, `my-web`은 실행 중이다. 정확한 실행 시점과 원본 출력은 [평가 보완 실행 기록의 05번 항목](evidence/verification-terminal-2026-11-26.txt)에 있다.

## 3. 수행 항목 체크리스트

- [x] PowerShell 터미널에서 프로젝트 폴더 확인 (`pwd`)
- [x] Docker 버전 및 서버 연결 확인 (`docker info`)
- [x] Dockerfile과 웹페이지 파일 작성
- [x] 이미지 빌드 완료
- [x] 컨테이너 생성 및 웹페이지 접속 성공
- [x] 포트 `8080:80` 연결 확인
- [x] Nginx 접근 로그 HTTP 200 확인
- [x] Docker 볼륨 생성과 컨테이너 간 데이터 유지 확인
- [x] 새 Docker 볼륨 내부에서 파일 생성·이동·삭제 실행 및 검사
- [x] 호스트 PowerShell에서 파일 생성·이동·삭제와 각 단계의 경로 확인 및 캡처 보관
- [x] 장애 발생/원인 확인/조치/재검증 문서화
- [x] Git 저장소 초기화 및 첫 커밋
- [x] Linux 컨테이너에서 `chmod 644` 실행과 최종 파일 권한 확인
- [x] 별도 임시 컨테이너에서 `chmod 755`와 `chmod 644`, `ls -l`, `stat` 검증
- [x] `hello-world`, 이미지·컨테이너 전체 목록 검증
- [x] Git 사용자 설정·원격 주소 및 프로젝트 구조 확인
- [x] 네트워크·경로·권한 숫자·포트 진단·저장 방식 설명 보완
- [x] GitHub 원격 저장소와 기존 문서·증빙 업로드 확인
- [ ] 최신 원격 변경과 이번 보완본을 통합하고 커밋·업로드
- [ ] 다른 PC 또는 클린 환경에서 재현성 재검증

완료 표시는 명령 실행 또는 기존 증빙을 확인했다는 의미이며 재평가 점수를 뜻하지 않는다. 호스트 파일 작업과 Docker 볼륨 내부 파일 작업은 별도로 검증했다.

### 3.1 평가항목별 보완 위치

기존 PASS 항목 6~8, 11, 12, 18의 본문과 캡처를 유지했다. 아래 표는 FAIL 12개 항목의 보완 위치이며, 채점기의 재평가 결과를 뜻하지 않는다.

| 평가 번호 | 보완 내용 | 본문 위치 | 실행 근거 |
|---|---|---|---|
| 1 | Docker 볼륨 내부 파일 생성·이동·삭제 | 5.5절 | [01번 로그](evidence/verification-terminal-2026-11-26.txt) |
| 2 | 실제 chmod 실행과 목적 | 8.3절 | [02·15번 로그](evidence/verification-terminal-2026-11-26.txt) |
| 3 | CLI와 데몬의 차이·연결 확인 | 2.1절 | [03번 전체 로그](evidence/verification-terminal-2026-11-26.txt) |
| 4 | hello-world 실행·다운로드 흐름 | 2.2절 | [04번 전체 로그](evidence/verification-terminal-2026-11-26.txt) |
| 5 | 이미지와 실행·종료 컨테이너 구별 | 2.3절 | [05번 전체 목록](evidence/verification-terminal-2026-11-26.txt) |
| 9 | Git 사용자 설정·원격 연결 | 7.3절 | [09번 설정 전후 로그](evidence/verification-terminal-2026-11-26.txt) |
| 10 | 실제 디렉터리 설계 | 1.3절 | [10번 파일 목록](evidence/verification-terminal-2026-11-26.txt) |
| 13 | 네트워크 네임스페이스·포트 퍼블리싱 | 4.6절 | [13번 네트워크 조회](evidence/verification-terminal-2026-11-26.txt) |
| 14 | 빌드 컨텍스트·절대경로·상대경로 | 4.7절 | [Dockerfile](Dockerfile), [14번 조회](evidence/verification-terminal-2026-11-26.txt) |
| 15 | rwx와 755·644 계산 | 8.3절 | [02·15번 문자·숫자 권한](evidence/verification-terminal-2026-11-26.txt) |
| 16 | PID 확인과 포트 충돌 해결 순서 | 6.4절 | [16번 예방 진단](evidence/verification-terminal-2026-11-26.txt) |
| 17 | Bind Mount와 Named Volume 비교 | 5.6절 | [17번 읽기 전용 Bind Mount](evidence/verification-terminal-2026-11-26.txt) |

## 4. Docker 웹 서버 구축 및 검증

### 4.1 Dockerfile 작성

프로젝트 루트의 `Dockerfile`:

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

`FROM`은 기반 이미지를 설정하고, `COPY`는 빌드 시 웹페이지를 이미지 내부 경로로 복사한다. `EXPOSE 80`은 컨테이너에서 사용할 포트를 문서화하지만, 호스트 포트 연결을 자동으로 만들지는 않는다.

### 4.2 이미지 빌드

```powershell
docker build -t my-nginx .
```

실제 출력에서 `Building ... (8/8) FINISHED`와 `my-nginx:latest` 이름 부여를 확인했다.

![Docker 이미지 빌드 완료](<evidence/Docker 이미지 빌드 완료.png>)

### 4.3 컨테이너 실행 및 포트 확인

```powershell
docker run -d --name my-web -p 8080:80 my-nginx
docker ps
```

`-d`는 백그라운드 실행, `--name`은 컨테이너 이름 지정, `-p 8080:80`은 호스트의 8080번 포트를 컨테이너의 80번 포트와 연결한다. `docker ps`에서 `my-web`이 `Up` 상태이고 포트가 `8080->80/tcp`로 표시되었다.

브라우저에서 `http://localhost:8080`에 접속해 **“Docker 웹 서버 실행 성공!”** 문구를 확인했다.

![Docker 웹 서버 접속 성공](<evidence/Docker 웹 서버 접속 성공.png>)

2026-11-26에는 `my-web`의 `running` 상태와 `8080->80/tcp` 연결을 다시 확인했다. PowerShell의 `Invoke-WebRequest` 응답은 HTTP `200`이었고, 응답 본문을 UTF-8로 해석해 위 성공 문구와 favicon 선언도 확인했다. 명령과 실제 출력은 [추가 실행 검증 기록](<evidence/추가 실행 검증 기록.txt>)에 있다.

### 4.4 컨테이너 로그 검증

```powershell
docker logs my-web
```

접근 로그의 `GET /?... HTTP/1.1" 200`에서 HTTP 응답 상태 코드 **200**을 확인했다. 요청 URL에 `utm_source` 쿼리 문자열이 포함될 수 있으나, 웹페이지의 정상 응답 여부 판단은 동일하다.

![Nginx 접근 로그의 HTTP 200](<evidence/로그 화면.png>)

### 4.5 수정 후 이미지 재빌드

`index.html`의 favicon 지정 내용을 바꾸고 다음을 실행했다.

```powershell
docker build -t my-nginx .
docker stop my-web
docker rm my-web
docker run -d --name my-web -p 8080:80 my-nginx
```

이미지 빌드 시점에 `COPY`가 처리되므로, 로컬 HTML 수정 후에는 이미지를 다시 만들고 컨테이너를 교체해야 변경이 반영된다.

![Docker 이미지 재빌드 및 컨테이너 교체](<evidence/Docker 이미지 재빌드 및 컨테이너 교체.png>)

### 4.6 네트워크 네임스페이스와 포트 퍼블리싱 (평가 #13)

Linux 컨테이너의 기본 bridge 네트워크에서는 네트워크 네임스페이스가 인터페이스, IP 주소, 라우팅 테이블과 포트 공간을 분리한다. 이 환경의 Linux 컨테이너는 Windows와 분리된 Docker Desktop의 Linux 실행 환경에서 동작한다. 컨테이너 내부의 80번 포트를 사용한다고 해서 Windows의 8080번 포트에 자동 연결되지는 않는다. [컨테이너 네트워크 설명](https://docs.docker.com/engine/network/)을 참고했다.

```mermaid
flowchart LR
    B["Windows 브라우저<br/>localhost:8080"] --> D["Docker Desktop 포트 전달<br/>호스트 8080 → 컨테이너 80"]
    D --> N["my-web · bridge 네트워크<br/>Nginx :80"]
```

`-p 8080:80`은 왼쪽의 호스트 포트를 오른쪽의 컨테이너 포트로 연결한다. [Dockerfile](Dockerfile)의 `EXPOSE 80`은 서비스 포트를 문서화하며, 호스트 포트 공개는 실행할 때 `-p`로 지정한다. 현재 매핑은 다음 명령으로 별도 조회했다.

```powershell
docker inspect my-web --format 'NetworkMode={{.HostConfig.NetworkMode}} PortBindings={{json .HostConfig.PortBindings}}'
docker port my-web
```

실제 출력:

```text
NetworkMode=bridge PortBindings={"80/tcp":[{"HostIp":"","HostPort":"8080"}]}
80/tcp -> 0.0.0.0:8080
80/tcp -> [::]:8080
```

출력에서 IPv4·IPv6 호스트 주소의 8080번 포트가 컨테이너의 `80/tcp`에 연결된 것을 확인했다. [실행 기록의 13번 항목](evidence/verification-terminal-2026-11-26.txt)과 기존 4.3절의 접속 캡처를 함께 볼 수 있다.

### 4.7 절대경로·상대경로와 빌드 컨텍스트 (평가 #14)

현재 [Dockerfile](Dockerfile)의 `COPY index.html /usr/share/nginx/html/index.html`을 기준으로 구분한다.

| 경로 | 기준 | 이 프로젝트에서의 의미 |
|---|---|---|
| `docker build -t my-nginx .`의 `.` | 명령을 실행하는 호스트 디렉터리 | 프로젝트 루트를 빌드 컨텍스트로 전송 |
| `COPY`의 소스 `index.html` | 빌드 컨텍스트 루트에 대한 상대경로 | 프로젝트에 있는 [index.html](index.html)을 선택 |
| `COPY`의 대상 `/usr/share/nginx/html/index.html` | 이미지 파일시스템의 `/`에서 시작하는 절대경로 | Nginx가 제공할 고정 위치에 설치 |

프로젝트 내부 파일은 다른 PC에서도 같은 구조로 찾을 수 있도록 상대경로를 사용했다. 이미지 내부의 설치 위치는 작업 디렉터리에 따라 바뀌지 않도록 절대경로를 사용했다. `WORKDIR`을 추가하면 `RUN`의 작업 위치와 상대적인 `COPY` **대상**에 영향을 주지만, 일반적인 `COPY` **소스**는 계속 빌드 컨텍스트 기준이다. `../`를 이용해 컨텍스트 밖의 호스트 파일을 임의로 가져올 수는 없다. [Dockerfile COPY 문서](https://docs.docker.com/reference/dockerfile/#copy)를 참고했다.

실제 파일 내용은 [실행 기록의 14번 항목](evidence/verification-terminal-2026-11-26.txt)에 남겼다.

## 5. Docker 볼륨의 데이터 유지 검증

### 5.1 검증 목적과 생성

컨테이너는 일시적으로 만들어지고 삭제될 수 있다. 별도 Docker 볼륨을 연결하면 컨테이너 삭제 후에도 저장된 데이터를 재사용할 수 있는지 실험할 수 있다.

이 절의 생성·읽기 결과는 2026-11-14 [볼륨 실습 화면](<evidence/볼륨 실습 화면.png>)에 기록된 결과다.

```powershell
docker volume create my-data
docker volume ls
```

실제 출력:

```text
DRIVER    VOLUME NAME
local     my-data
```

### 5.2 임시 컨테이너에서 데이터 저장

```powershell
docker run --rm -v my-data:/data alpine sh -c "echo Docker-volume-test > /data/test.txt"
```

`-v my-data:/data`는 `my-data` 볼륨을 컨테이너의 `/data`에 연결한다. `--rm`은 명령 종료 후 해당 임시 컨테이너를 자동 삭제한다. 저장 파일은 볼륨에 남는다.

### 5.3 새 컨테이너에서 읽기

```powershell
docker run --rm -v my-data:/data alpine cat /data/test.txt
```

실제 출력:

```text
Docker-volume-test
```

서로 다른 임시 컨테이너에서 동일한 볼륨을 사용해 기존 문자열을 확인했다. 따라서 **컨테이너 교체와 별도로 볼륨 데이터가 유지됨**을 검증했다.

![볼륨 데이터 유지 검증](<evidence/볼륨 실습 화면.png>)

### 5.4 파일 생성·이동·삭제 출력 (호스트 PowerShell)

PowerShell에서 증빙 폴더에 임시 파일을 만들고 이름을 바꾼 뒤 삭제했다. 기존 파일을 덮어쓰지 않도록 두 경로가 비어 있는지 먼저 확인했다.

```powershell
$source = 'C:\Users\ADMIN\docker-workspace\evidence\.file-operation-proof.tmp'
$destination = 'C:\Users\ADMIN\docker-workspace\evidence\.file-operation-proof-moved.tmp'
if ((Test-Path $source) -or (Test-Path $destination)) {
    throw 'A demo path already exists; refusing to overwrite it.'
}
New-Item -ItemType File -Path $source -Value 'temporary proof' | Select-Object Name, Length
Move-Item -LiteralPath $source -Destination $destination -PassThru | Select-Object Name, Length
Remove-Item -LiteralPath $destination
```

실행 출력:

```text
Name                            Length
----                            ------
.file-operation-proof.tmp           15
.file-operation-proof-moved.tmp     15
```

삭제 후 존재 여부를 별도 명령으로 확인했다.

```powershell
$source = 'C:\Users\ADMIN\docker-workspace\evidence\.file-operation-proof.tmp'
$destination = 'C:\Users\ADMIN\docker-workspace\evidence\.file-operation-proof-moved.tmp'
Write-Output "Source exists: $(Test-Path -LiteralPath $source)"
Write-Output "Destination exists: $(Test-Path -LiteralPath $destination)"
```

실행 출력:

```text
Source exists: False
Destination exists: False
```

임시 파일은 작업 후 모두 삭제되어 저장소에 남아 있지 않다. 아래 캡처에서 생성·이동·삭제 출력과 삭제 후 두 경로가 모두 `False`인 것을 확인할 수 있다. 이 작업은 호스트 파일 작업이며 Docker 볼륨 내부의 파일 이동·삭제를 증명하지는 않는다. 볼륨 생성·목록 확인 및 볼륨 데이터 읽기 결과는 기존 [볼륨 실습 화면](<evidence/볼륨 실습 화면.png>)를 참고한다.

![PowerShell 파일 생성·이동·삭제 출력](<evidence/PowerShell 파일 생성·이동·삭제 출력.png>)

### 5.5 Docker 볼륨 내부 파일 생성·이동·삭제 (평가 #1)

5.4절과 8.1절의 PowerShell 파일 작업은 Windows 호스트에서 수행한 실습이다. 평가 #1은 **Docker 볼륨 내부**에서 수행해야 하므로, 새 Named Volume인 `proof-volume-20261126`을 만들어 `/data`에 마운트하고 별도로 검증했다.

프로젝트 루트 PowerShell에서 실행한 절차:

```powershell
$taskVolumeName = 'proof-volume-20261126'
$taskExistingVolumes = docker volume ls --format '{{.Name}}'
if ($LASTEXITCODE -ne 0) { throw 'Volume list query failed.' }
if ($taskExistingVolumes -contains $taskVolumeName) { throw 'Choose a new proof volume name.' }
docker volume create --label assessment=docker-workstation-20261126 $taskVolumeName
if ($LASTEXITCODE -ne 0) { throw 'Volume creation failed.' }
$taskVolumeScript = @'
echo proof > /data/demo.txt
ls -l /data
cat /data/demo.txt
test -f /data/demo.txt
mv /data/demo.txt /data/moved.txt
ls -l /data
test ! -e /data/demo.txt
test -f /data/moved.txt
cat /data/moved.txt
rm /data/moved.txt
ls -la /data
test ! -e /data/moved.txt
'@
docker run --rm -v "${taskVolumeName}:/data" alpine sh -euxc $taskVolumeScript
if ($LASTEXITCODE -ne 0) { throw 'Volume file operations failed.' }
docker volume inspect $taskVolumeName --format 'Name={{.Name}} Driver={{.Driver}} Mountpoint={{.Mountpoint}}'
docker volume rm $taskVolumeName
```

`sh -euxc` 뒤 문자열은 컨테이너의 Linux 셸에서 실행된다. `-e`는 실패 시 중단, `-u`는 설정되지 않은 변수 사용 시 오류, `-x`는 실행한 명령 표시, `-c`는 전달한 문자열 실행을 뜻한다. `echo`로 내용을 생성하고, `mv`로 이름을 바꾸며, `rm`으로 삭제했다. 각 단계의 목록과 `test` 명령으로 결과를 확인했다.

실제 출력에서 파일 상태를 보여 주는 부분:

```text
-rw-r--r--    1 root     root             6 Nov 26 06:23 demo.txt
proof
-rw-r--r--    1 root     root             6 Nov 26 06:23 moved.txt
proof
total 8
drwxr-xr-x    2 root     root          4096 Nov 26 06:23 .
drwxr-xr-x    1 root     root          4096 Nov 26 06:23 ..
```

생성한 파일은 줄바꿈을 포함해 6바이트였고, 이동 후 내용이 유지되었다. 삭제 후에는 `.`와 `..`만 남았으며 `test ! -e /data/moved.txt`가 성공했다. 컨테이너 종료 코드는 `0`이었다. `docker volume inspect`는 이 마운트가 Docker가 관리하는 `local` 볼륨임을 보여 주었다.

```text
Name=proof-volume-20261126 Driver=local Mountpoint=/var/lib/docker/volumes/proof-volume-20261126/_data
```

검증 후 이번에 만든 테스트 볼륨만 삭제했다. 다운로드 과정, `mv`·`rm`·목록·검사 명령과 정리 결과까지 포함한 전체 출력은 [실행 기록의 01번 항목](evidence/verification-terminal-2026-11-26.txt)에 있다. 기존 `my-data` 데이터 유지 실습은 5.1~5.3절에 보존했다.

### 5.6 Bind Mount와 Named Volume 비교 (평가 #17)

| 구분 | Bind Mount | Named Volume |
|---|---|---|
| 저장 위치 | 지정한 호스트 파일·폴더 | Docker가 관리하는 저장 위치 |
| 지정 예 | `--mount type=bind,source=...,target=/workspace` | `-v my-data:/data` |
| 장점 | 호스트 편집 내용을 컨테이너와 바로 공유 | 컨테이너 수명과 독립적으로 앱 데이터를 관리 |
| 주의점 | 호스트 경로·파일 권한·OS에 의존 | 호스트 편집기로 직접 다루기는 불편하며 별도 백업 필요 |
| 적합한 용도 | 개발 소스·설정 파일 공유 | 데이터베이스·업로드 파일 등 보존 |

컨테이너를 삭제해도 Named Volume의 데이터는 별도로 남지만, 볼륨 자체를 삭제하면 데이터도 제거된다. Bind Mount는 지정한 호스트 파일을 연결하므로 같은 명령을 다른 PC에서 실행하려면 해당 경로가 필요하다. 이 차이는 [Docker Bind Mount 문서](https://docs.docker.com/engine/storage/bind-mounts/)와 [Volume 문서](https://docs.docker.com/engine/storage/volumes/)를 참고했다.

이번에는 현재 프로젝트 폴더를 읽기 전용으로 연결해 실제 목록도 확인했다.

```powershell
$taskProjectPath = (Get-Location).Path
docker run --rm --mount "type=bind,source=$taskProjectPath,target=/workspace,readonly" alpine ls -la /workspace
```

종료 코드 `0`으로 [Dockerfile](Dockerfile), [index.html](index.html), [README](README.md), [evidence/](evidence/)와 Git 관리 폴더가 표시되었다. `readonly`는 컨테이너가 연결된 호스트 파일을 변경하지 못하도록 지정한다. 실제 절대경로와 전체 출력은 [실행 기록의 17번 항목](evidence/verification-terminal-2026-11-26.txt)에 있다.

## 6. 트러블슈팅

### 6.1 사례 1 — Docker 엔진 연결 실패

**문제:** `docker info` 실행에서 Client 정보만 출력되고 Server 항목에는 다음 오류가 발생했다.

```text
failed to connect to the docker API at npipe:////./pipe/docker_engine
```

**원인 가설:** Docker Desktop 엔진이 실행되지 않았거나 해당 엔진과 연결되지 않은 상태였다.

**확인:** Docker Desktop 실행 상태를 확인했다.

**조치:** Docker Desktop을 열어 `Engine running`을 확인했다.

**재검증:** `docker info` 재실행 후 `Server Version: 29.9.2` 및 컨테이너 정보가 출력되었다.

**전후 화면:** [엔진 연결 오류](<evidence/Docker 엔진 연결 실패.png>) · [정상 연결](<evidence/Docker 서버 정보 정상 출력.png>)

### 6.2 사례 2 — `favicon.ico` 요청 시 HTTP 404

**문제:** 웹페이지 본문은 정상 응답(HTTP 200)이었으나 브라우저의 `GET /favicon.ico` 요청에 대해 HTTP 404가 발생했다.

**원인 가설:** Nginx가 제공하는 웹 디렉터리에 해당 아이콘 파일이 없었다.

**확인 명령어:**

```powershell
docker exec my-web ls -l /usr/share/nginx/html/
```

디렉터리에는 `50x.html`, `index.html`이 있었고 `favicon.ico`는 없었다.

**조치:** `index.html`의 `<head>`에 아래 항목을 추가했다.

```html
<link rel="icon" href="data:,">
```

이후 이미지를 다시 빌드하고 컨테이너를 교체했다.

**재검증:** 새 컨테이너에서 웹페이지 HTTP 200을 확인했고, 이번 접속의 로그에는 favicon 404가 다시 관찰되지 않았다. 이 결과만으로 모든 브라우저에서 404가 발생하지 않는다고 단정하지 않는다.

**오류 확인 화면**

![favicon 요청 404와 파일 목록](<evidence/오류 화면1.png>)

**수정 후 웹 서버 로그**

![favicon 수정 후의 HTTP 200 로그](<evidence/[favicon 수정 후의 HTTP 200 로그.png>)

### 6.3 추가 사례 — PowerShell에 Dockerfile 전용 `COPY` 입력

**문제:** PowerShell에서 `COPY index.html /usr/share/nginx/html/index.html`을 실행하여 경로를 찾지 못한다는 오류가 발생했다.

**원인:** Dockerfile 내부 명령과 PowerShell 명령을 혼동했다. PowerShell에서는 `COPY`가 파일 복사 명령으로 해석된다.

**조치:** `COPY`는 Dockerfile에서만 사용하고 이미지 생성은 `docker build -t my-nginx .`로 실행했다.

**재검증:** 재빌드가 `8/8 FINISHED`로 완료되었다.

![PowerShell COPY 오류 화면](<evidence/오류 화면.png>)

### 6.4 포트 충돌 예방 진단과 상황별 해결 (평가 #16)

8080번 포트에 이미 리스너가 있으면 새 컨테이너의 `-p 8080:80`이 실패할 수 있다. 먼저 호스트의 **로컬 LISTENING 포트와 PID**, 그 PID의 프로세스명, Docker 컨테이너의 포트 매핑을 대조한다. `netstat`에 보이는 원격 주소의 8080번 `ESTABLISHED` 연결은 로컬 8080번 포트의 리스너와 구분해야 한다.

2026-11-26에 실행한 진단 명령:

```powershell
$taskListeners = Get-NetTCPConnection -State Listen -ErrorAction Stop
$taskPort8080 = @($taskListeners | Where-Object LocalPort -eq 8080)
$taskPort8080 | Select-Object LocalAddress, LocalPort, State, OwningProcess
$taskPort8080.OwningProcess | Sort-Object -Unique | ForEach-Object {
    Get-Process -Id $_ | Select-Object Id, ProcessName
}
'Listeners on 8081: ' + @($taskListeners | Where-Object LocalPort -eq 8081).Count
netstat -ano | Select-String ':8080\s'
docker ps -a
docker port my-web
```

실제로 확인한 프로세스명과 대체 포트 조회 결과:

```text
   Id ProcessName
   -- -----------
19672 com.docker.backend
25004 wslrelay

Listeners on 8081: 0
```

이 PID들은 당시 Docker Desktop과 WSL의 포트 전달 프로세스였다. `my-web`의 8080→80 매핑과 HTTP 200도 확인했으므로 정상 실행 중인 서버의 점유였다. **이번에는 포트 충돌 오류가 발생하지 않았으며, 위 기록은 예방 진단이다.** PID와 빈 포트 여부는 시간이 지나면 달라지므로 사용할 때 다시 조회한다. 전체 진단은 [실행 기록의 16번 항목](evidence/verification-terminal-2026-11-26.txt)에 있다.

실제 충돌이 생기면 다음 순서로 처리한다.

1. 리스너의 PID와 프로세스명을 조회하고 `docker ps -a`에서 포트 매핑과 컨테이너 역할을 확인한다.
2. 본인이 관리하는 불필요한 컨테이너일 때만 이름을 확인해 `docker stop`으로 중지한다. Docker의 포트 전달 프로세스 자체를 강제 종료하면 다른 컨테이너에도 영향을 줄 수 있다.
3. 기존 서비스를 유지해야 한다면 빈 호스트 포트를 다시 확인하고, 사용하지 않는 별도 컨테이너 이름으로 실행한다. 컨테이너의 내부 서비스 포트는 80을 유지한다.

아래는 **필요할 때 사용할 대체 포트 절차이며 이번 실습에서는 실행하지 않았다.**

```powershell
$taskPort8081 = @(Get-NetTCPConnection -State Listen -ErrorAction Stop | Where-Object LocalPort -eq 8081)
if ($taskPort8081.Count -ne 0) { throw 'Port 8081 is already in use.' }
docker run -d --name my-web-8081 -p 8081:80 my-nginx
```

## 7. Git 버전 관리

### 7.1 초기 실습 화면의 기록

```powershell
git --version
git init
git status
git add Dockerfile index.html
git commit -m "Initial Docker web server setup"
git status
```

- Git 버전: `2.56.0.windows.4`
- 최초 브랜치: `master`
- 초기 실습 화면에 표시된 커밋의 짧은 ID: `a841331`
- 최초 커밋 대상: `Dockerfile`, `index.html` (2개 파일)
- 커밋 직후의 상태: `nothing to commit, working tree clean`

![첫 번째 Git 커밋 결과](<evidence/커밋 화면.png>)

이 화면의 `working tree clean`은 초기 실습 당시 상태이며, 현재 작업 폴더의 상태를 나타내지 않는다.

### 7.2 현재 저장소 및 원격 업로드 확인

2026-11-26 첫 재점검 당시의 로컬 이력과 원격 `main` 브랜치 조회 결과다.

```powershell
git log --oneline --reverse HEAD
git log --oneline HEAD..origin/main
git remote -v
git ls-remote origin refs/heads/main
```

| 구분 | 확인된 커밋 | 내용 |
|---|---|---|
| 현재 로컬 이력의 최초 커밋 | `2fb8daf` | 웹 서버 파일 등록 |
| 기존 문서·증빙 커밋 | `403178e` | [README](README.md)와 초기 증빙 이미지 등록 |
| 통합 전 로컬 HEAD | `7dc3980` | 파일 권한 확인 설명 추가 |
| 당시 조회한 원격 main | `9056a40` | 파일 작업 증빙 추가, 당시 로컬 HEAD보다 1커밋 앞섬 |

원격 저장소는 [artseller-design/docker-workspace](https://github.com/artseller-design/docker-workspace)이며, 기존 문서와 증빙이 업로드되어 있다. 초기 캡처의 `a841331`과 현재 저장소 이력의 `2fb8daf`는 구분해 기록한다. 조회 명령과 출력은 [추가 실행 검증 기록](<evidence/추가 실행 검증 기록.txt>)에서 확인할 수 있다.

이후 원격 `9056a40`을 로컬에 반영하고 원격의 호스트 파일 작업 절과 이번 보완 내용을 통합했다. 원격의 [파일 작업 캡처](<evidence/PowerShell 파일 생성·이동·삭제 출력.png>)와 로컬의 [이전 요약 이미지](evidence/file-operations-summary.png)는 별도 자료로 보존했다. 제출 시점의 동기화 여부는 9절에서 확인한다.

### 7.3 커밋 작성자 설정과 원격 역할 (평가 #9)

`git config`의 `user.name`과 `user.email`은 커밋의 작성자를 식별한다. `git remote -v`의 `origin`은 원격 저장소의 별칭이고, fetch 주소는 가져올 위치, push 주소는 보낼 위치다. 작성자 설정과 원격 주소는 서로 다른 역할이다.

처음 두 설정을 조회했을 때 출력이 없고 각각 종료 코드 `1`이어서 미설정임을 확인했다. 원격 최신 커밋에서 이미 사용하던 작성자 이름과 GitHub noreply 주소를 확인한 뒤 **이 저장소에만** 설정했다.

```powershell
git config --get user.name
git config --get user.email
git log -1 origin/main --format='%an <%ae>'
git config --local user.name artseller-design
git config --local user.email 299375081+artseller-design@users.noreply.github.com
git config --get user.name
git config --get user.email
git remote -v
git status
```

설정 후 조회 결과:

```text
artseller-design
299375081+artseller-design@users.noreply.github.com
origin  https://github.com/artseller-design/docker-workspace.git (fetch)
origin  https://github.com/artseller-design/docker-workspace.git (push)
```

게시한 이메일은 실제 개인 메일 주소가 아닌 GitHub noreply 주소다. 미설정 상태, 원격 작성자 조회, 설정 명령, 설정 후 결과와 작업 중 `git status` 출력은 [실행 기록의 09번 항목](evidence/verification-terminal-2026-11-26.txt)에 모두 남겼다. 작업 중 로그의 수정·미추적 파일 표시는 그 기록 시점의 상태다.

## 8. 실행 결과 및 증빙자료 모음

아래 표에서 초기 실습 화면, 기존 보완 자료, 2026-11-26의 실제 명령 실행 기록을 확인할 수 있다.

| 증빙자료 | 확인 내용 | 증빙 링크 |
|---|---|---|
| Docker 엔진 연결 오류 | 초기 `docker info`에서 Server 연결 실패 | [오류 화면](<evidence/Docker 엔진 연결 실패.png>) |
| Docker 서버 정상 연결 | `Server Version: 29.9.2` | [정상 화면](<evidence/Docker 서버 정보 정상 출력.png>) |
| Docker 이미지 빌드 | `(8/8) FINISHED` | [빌드 화면](<evidence/Docker 이미지 빌드 완료.png>) |
| Docker 이미지 재빌드 | 파일 수정 후 이미지 재생성·컨테이너 교체 | [재빌드 화면](<evidence/Docker 이미지 재빌드 및 컨테이너 교체.png>) |
| 웹 서버 접속 | `localhost:8080` 페이지 출력 | [웹페이지 화면](<evidence/Docker 웹 서버 접속 성공.png>) |
| 컨테이너 로그 | HTTP 응답 코드 200 | [로그 화면](<evidence/로그 화면.png>) |
| 볼륨 데이터 유지 | `Docker-volume-test` 출력 | [볼륨 화면](<evidence/볼륨 실습 화면.png>) |
| 파일 생성·이동·삭제 | 생성·이동·삭제 및 경로 부재 확인 | [PowerShell 캡처](<evidence/PowerShell 파일 생성·이동·삭제 출력.png>) |
| Git 최초 커밋 | 커밋 `a841331` 생성 | [커밋 화면](<evidence/커밋 화면.png>) |
| favicon 오류 | HTTP 404 및 `favicon.ico` 누락 | [오류 화면](<evidence/오류 화면1.png>) |
| favicon 수정 후 | 새 컨테이너의 HTTP 200 응답 | [수정 후 화면](<evidence/[favicon 수정 후의 HTTP 200 로그.png>) |
| PowerShell COPY 오류 | Dockerfile 명령과 PowerShell 명령 혼동 | [오류 화면](<evidence/오류 화면.png>) |
| 호스트 파일 생성·이동·삭제 | 15바이트 파일 생성, 이동 후 원본 부재·대상 존재, 삭제 후 양쪽 경로 부재 | [2026-11-26 실행 기록](<evidence/추가 실행 검증 기록.txt>) |
| chmod 실행 및 권한 확인 | `chmod 644` 실행 성공, 현재 권한 `644`, 소유자·그룹 `root:root` | [2026-11-26 실행 기록](<evidence/추가 실행 검증 기록.txt>) · [기존 보완 이미지](<evidence/기존 보완 이미지.png>) |
| Docker CLI·데몬 상태 | `docker --version` 및 `docker info` 모두 성공, 서버 정보 출력 | [2026-11-26 실행 기록](<evidence/추가 실행 검증 기록.txt>) · [기존 보완 이미지](<evidence/보완 이미지.png>) |
| 평가 보완 12개 항목 | 볼륨 파일 작업, 권한 변경, hello-world, 전체 목록, Git 설정, 구조, 네트워크·포트, Bind Mount | [명령과 실제 출력 전체](evidence/verification-terminal-2026-11-26.txt) |

### 8.1 파일 생성·이동·삭제 검증

2026-11-26에 프로젝트 루트에서 아래 파일 작업을 실행했다. `temporary proof`라는 내용을 넣은 15바이트 파일을 생성하고, 이동 후 원본 경로는 없고 대상 경로는 있는지 확인했다. 이동한 파일의 내용이 유지되었는지도 검사한 뒤 삭제했다. 기존 폴더가 있으면 중단하므로 실습 파일을 덮어쓰지 않는다.

```powershell
$taskDemoRoot = Join-Path (Get-Location).Path '.file-operations-demo'
if (Test-Path -LiteralPath $taskDemoRoot) { throw 'Demo folder already exists; refusing to overwrite it.' }
$taskSourceDirectory = Join-Path $taskDemoRoot 'source'
$taskArchiveDirectory = Join-Path $taskDemoRoot 'archive'
$taskSource = Join-Path $taskSourceDirectory 'operation.txt'
$taskDestination = Join-Path $taskArchiveDirectory 'operation.txt'
foreach ($taskTarget in @($taskSource, $taskDestination)) {
    if (-not [System.IO.Path]::GetFullPath($taskTarget).StartsWith($taskDemoRoot + '\', [System.StringComparison]::OrdinalIgnoreCase)) { throw 'Path is outside the demo folder.' }
}
New-Item -ItemType Directory -Path $taskSourceDirectory, $taskArchiveDirectory | Out-Null
New-Item -ItemType File -Path $taskSource -Value 'temporary proof' | Select-Object Name, Length | Format-Table -AutoSize
Move-Item -LiteralPath $taskSource -Destination $taskDestination
[pscustomobject]@{Stage = 'After move'; SourceExists = (Test-Path -LiteralPath $taskSource); DestinationExists = (Test-Path -LiteralPath $taskDestination)} | Format-Table -AutoSize
if ((Test-Path -LiteralPath $taskSource) -or -not (Test-Path -LiteralPath $taskDestination)) { throw 'Move verification failed.' }
if ((Get-Content -LiteralPath $taskDestination -Raw) -ne 'temporary proof') { throw 'File content changed.' }
Remove-Item -LiteralPath $taskDestination
[pscustomobject]@{Stage = 'After delete'; SourceExists = (Test-Path -LiteralPath $taskSource); DestinationExists = (Test-Path -LiteralPath $taskDestination)} | Format-Table -AutoSize
if ((Test-Path -LiteralPath $taskSource) -or (Test-Path -LiteralPath $taskDestination)) { throw 'Delete verification failed.' }
Remove-Item -LiteralPath $taskSourceDirectory
Remove-Item -LiteralPath $taskArchiveDirectory
Remove-Item -LiteralPath $taskDemoRoot
'DemoFolderExists=' + (Test-Path -LiteralPath $taskDemoRoot)
```

실행 결과:

```text
Name          Length
----          ------
operation.txt     15

Stage      SourceExists DestinationExists
-----      ------------ -----------------
After move        False              True

Stage        SourceExists DestinationExists
-----        ------------ -----------------
After delete        False             False

DemoFolderExists=False
```

실제 실행 기록은 [추가 실행 검증 기록](<evidence/추가 실행 검증 기록.txt>)에 있다. 임시 폴더와 파일은 검증 후 정리했다. 기존 [보완 이미지](evidence/file-operations-summary.png)와 [요약 기록](evidence/file-operations.txt)에 적힌 24바이트는 내용 없는 `New-Item -ItemType File` 명령으로 재현되지 않아, 이번에는 파일 내용을 명시하고 실제 결과를 다시 기록했다. 원격에 있던 [실제 호스트 파일 작업 캡처](<evidence/PowerShell 파일 생성·이동·삭제 출력.png>)도 별도로 유지했다. 이 실습은 Windows 호스트의 파일 작업이며, Docker 볼륨 실습은 5절에서 다룬다.

### 8.2 컨테이너 파일 권한과 chmod 검증

[index.html](index.html)은 Nginx가 읽어서 제공하는 정적 파일이므로 실행 권한이 필요하지 않다. `chmod 644`로 소유자는 읽기·쓰기, 그룹과 기타 사용자는 읽기만 허용한다.

| 대상 | 숫자 | 권한 | 의미 |
|---|---|---|---|
| 소유자 | `6` | `rw-` | 읽기·쓰기 |
| 그룹 | `4` | `r--` | 읽기 |
| 기타 사용자 | `4` | `r--` | 읽기 |

2026-11-26 실행 명령:

```powershell
docker exec my-web stat -c '%a %U:%G %n' /usr/share/nginx/html/index.html
docker exec my-web chmod 644 /usr/share/nginx/html/index.html
docker exec my-web stat -c '%a %U:%G %n' /usr/share/nginx/html/index.html
```

실행 결과:

```text
644 root:root /usr/share/nginx/html/index.html
644 root:root /usr/share/nginx/html/index.html
```

이번 실행에서는 기존 권한이 이미 `644`였다. `chmod`는 출력 없이 종료 코드 `0`으로 성공했고, 재조회에서 `644`와 소유자·그룹 `root:root`를 확인했다. 이번 결과를 `755 → 644`로 변경된 것처럼 해석하지 않는다. 명령별 성공 검사와 출력은 [추가 실행 검증 기록](<evidence/추가 실행 검증 기록.txt>)에 있다. 이전 `755 → 644` 설명은 [기존 요약 기록](<evidence/기존 요약 기록.txt>)과 [보완 이미지](<evidence/기존 보완 이미지.png>)에 보관되어 있다.

이 권한은 Linux 컨테이너 안의 파일 권한이다. Windows 호스트의 NTFS ACL과는 별개다. 또한 실행 중인 컨테이너에서 수행한 `chmod`는 이미지 자체를 수정하지 않으므로, [Dockerfile](Dockerfile)로 새 컨테이너를 만들면 권한을 다시 확인해야 한다.

### 8.3 임시 컨테이너에서 chmod 변경과 숫자 계산 (평가 #2, #15)

권한 비트는 읽기 `r=4`, 쓰기 `w=2`, 실행 `x=1`을 합산한다. 파일 유형을 나타내는 맨 앞의 `-`를 제외하고, 소유자·그룹·기타 사용자 순서로 세 자리씩 읽는다.

| 문자 권한 | 소유자 계산 | 그룹 계산 | 기타 사용자 계산 | 숫자 표기 |
|---|---|---|---|---|
| `rwxr-xr-x` | `4+2+1=7` | `4+0+1=5` | `4+0+1=5` | `755` |
| `rw-r--r--` | `4+2+0=6` | `4+0+0=4` | `4+0+0=4` | `644` |

이번에는 별도 임시 컨테이너에 빈 파일을 만들어 `755`와 `644`를 차례로 설정했다. `755`는 실행 권한 비트의 의미를 확인하기 위한 실습이며, 읽어서 제공하는 HTML 파일에는 실행 권한이 불필요하므로 `644`와 비교했다.

```powershell
$taskPermissionScript = @'
touch /tmp/permission-demo
chmod 755 /tmp/permission-demo
ls -l /tmp/permission-demo
stat -c '%a %n' /tmp/permission-demo
chmod 644 /tmp/permission-demo
ls -l /tmp/permission-demo
stat -c '%a %n' /tmp/permission-demo
'@
docker run --rm alpine sh -euxc $taskPermissionScript
```

실제 파일 권한 출력:

```text
-rwxr-xr-x    1 root     root             0 Nov 26 06:23 /tmp/permission-demo
755 /tmp/permission-demo
-rw-r--r--    1 root     root             0 Nov 26 06:23 /tmp/permission-demo
644 /tmp/permission-demo
```

컨테이너 종료 코드는 `0`이었고 `--rm`으로 임시 컨테이너를 정리했다. [실행 기록의 02·15번 항목](evidence/verification-terminal-2026-11-26.txt)에는 `chmod 755`와 `chmod 644`가 실행된 명령 추적도 포함되어 있어, 파일 상태 조회와 권한 변경 실행을 함께 확인할 수 있다. 기록의 `Recorded` 시각은 한국 시간이고, 위 Linux 파일 목록의 시각은 UTC다.

## 9. 결과 및 제출 확인

### 확인한 결과

초기 실습에서 Nginx 이미지 빌드, 웹 서버 접속, 포트 연결, 로그, 볼륨 데이터 유지와 장애 해결을 기록했다. 이번에는 새 Docker 볼륨 내부 파일 생성·이동·삭제, 임시 컨테이너의 `755 → 644` 권한 변경, hello-world, Docker CLI·서버 전체 정보, 이미지·컨테이너 전체 목록, Git 설정, 실제 폴더 구조, 네트워크·포트 진단과 읽기 전용 Bind Mount를 실제 실행했다. 검증 후에도 기존 웹 서버는 HTTP 200과 성공 문구를 반환했다.

### 추가로 완료해야 하는 내용

1. [README](README.md)와 [증빙 자료](evidence/)를 커밋·업로드하고 공개 제출본의 링크를 확인한다.
2. 공개 제출본으로 사전평가를 다시 실행해 3.1절의 12개 항목을 대조한다. 보완 완료와 채점기의 PASS 판정은 구분한다.
3. 다른 PC에서의 빌드·실행 재현은 별도 추가 검증 과제로 남긴다.

### 원격 변경 통합 후 사용할 커밋 명령어 (이번 보완본에는 아직 미실행)

원격 변경 통합을 완료했다. 아래 명령은 최종 문서와 증빙을 검토한 후 사용할 제출 절차다.

```powershell
git add README.md evidence/
git commit -m "Add README and Docker verification evidence"
git status
```

커밋 성공과 원격 업로드 성공은 별도로 확인하고, 실제로 완료한 항목만 완료로 표시한다.
