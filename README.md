# 웹서비스설계 13주차 Docker 실습

이 저장소는 `nginx:1.28-alpine`을 기본 이미지로 사용해 정적 HTML을 제공하고, 이미지와 컨테이너의 차이, 포트 매핑, 컨테이너 파일 격리, 재시작과 재생성, v1에서 v2로의 변경 과정을 확인하는 실습입니다.

## 준비 사항

- Docker Desktop 또는 Docker Engine
- Linux 컨테이너 환경
- PowerShell 또는 터미널

`docker version`에서 Client와 Server가 모두 출력되는지 확인합니다. 모든 명령은 `Dockerfile`과 `index.html`이 있는 폴더에서 실행합니다.

```powershell
docker version
docker ps -a --filter name=wsd13ko-
```

## Dockerfile 설명

```dockerfile
FROM nginx:1.28-alpine
COPY index.html /usr/share/nginx/html/index.html
```

- `FROM`은 이미지의 출발점이 되는 Nginx와 Alpine Linux 파일 시스템 및 기본 실행 설정을 가져옵니다.
- `COPY`는 빌드하는 시점의 로컬 `index.html`을 이미지 안의 Nginx 문서 경로에 복사합니다. 로컬 파일과 실행 중인 컨테이너를 계속 동기화하는 기능은 아닙니다.

## v1 빌드와 실행

현재 `index.html`은 실습을 마친 v2 상태입니다. v1부터 재현하려면 먼저 `<h1>`의 문구를 `Release v1 is online.`으로 저장한 뒤 아래 명령을 실행합니다.

```powershell
docker build -t wsd13ko:v1 .
docker image ls wsd13ko
docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1
docker ps --filter name=wsd13ko-
docker inspect --format "{{.Id}}" wsd13ko-a
```

브라우저에서 `http://127.0.0.1:18381`을 열면 `Release v1 is online.`이 표시됩니다. `18381`은 호스트 포트이고 `80`은 컨테이너 안에서 Nginx가 사용하는 포트입니다.

브라우저에서 `http://127.0.0.1:18381/?visit=1`과 `http://127.0.0.1:18381/?visit=2`를 각각 열고 한 번씩 새로고침합니다. 요청 경로, 상태 코드, 포트 연결은 다음 명령으로 확인합니다.

```powershell
docker logs --tail 30 wsd13ko-a
docker port wsd13ko-a
```

## 컨테이너 생명주기와 파일 격리

컨테이너를 중지한 뒤 다시 시작하면 같은 컨테이너를 사용하므로 ID가 유지됩니다.

```powershell
docker stop wsd13ko-a
docker start wsd13ko-a
docker inspect --format "{{.Id}}" wsd13ko-a
```

같은 v1 이미지로 B를 만들어도 A와 B는 서로 다른 컨테이너입니다.

```powershell
docker run -d --name wsd13ko-b -p 127.0.0.1:18382:80 wsd13ko:v1
docker inspect --format "{{.Name}} {{.Id}} {{.Image}}" wsd13ko-a wsd13ko-b
docker exec wsd13ko-a sh -c "echo made-in-A > /tmp/note.txt"
docker exec wsd13ko-a cat /tmp/note.txt
docker exec wsd13ko-b cat /tmp/note.txt
```

A의 `/tmp/note.txt`는 A의 쓰기 계층에만 저장됩니다. 볼륨과 바인드 마운트를 사용하지 않았기 때문에 B에서는 같은 파일을 찾을 수 없습니다.

`docker restart`는 기존 컨테이너를 재시작하므로 ID와 파일을 유지합니다. 반면 컨테이너를 삭제하고 `docker run`으로 다시 만들면 이름은 같아도 새 ID가 부여되고, v1 이미지에 포함되지 않은 `/tmp/note.txt`는 존재하지 않습니다.

```powershell
docker restart wsd13ko-a
docker inspect --format "{{.Id}}" wsd13ko-a
docker exec wsd13ko-a cat /tmp/note.txt
docker stop wsd13ko-a
docker rm wsd13ko-a
docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1
docker inspect --format "{{.Id}}" wsd13ko-a
docker exec wsd13ko-a cat /tmp/note.txt
```

## v2 변경과 실행

실습 1부터 5까지 완료한 뒤 `index.html`의 제목 문구를 다음과 같이 변경합니다.

```text
Release v2 is online.
```

파일을 저장한 직후, 빌드 전에 `http://127.0.0.1:18381/?step=6`을 열어 기존 A에서 v1 문구가 유지되는지 확인합니다. 그다음 v2를 빌드하고 새 컨테이너를 실행합니다.

```powershell
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
docker image ls wsd13ko
docker ps --filter name=wsd13ko-
```

- v1: `http://127.0.0.1:18381`
- v2: `http://127.0.0.1:18383`

이미지는 빌드 시점의 파일을 포함하는 불변 템플릿이고, 컨테이너는 특정 이미지를 바탕으로 생성된 실행 단위입니다. 새 이미지를 빌드해도 이미 생성된 컨테이너가 자동으로 새 이미지로 교체되지는 않습니다.

## 실습 자원 정리

명령 출력과 캡처를 모두 저장한 뒤 이 실습에서 만든 자원만 삭제합니다.

```powershell
docker stop wsd13ko-a wsd13ko-b wsd13ko-v2
docker rm wsd13ko-a wsd13ko-b wsd13ko-v2
docker image rm wsd13ko:v1 wsd13ko:v2
docker ps -a --filter name=wsd13ko-
docker image ls wsd13ko
```

정리 명령은 로컬의 `Dockerfile`, `.dockerignore`, `index.html`, README와 캡처를 삭제하지 않습니다. `nginx:1.28-alpine` 기본 이미지는 태그가 별도로 남을 수 있습니다.

## 포트 충돌 시

18381, 18382, 18383이 사용 중이면 `-p`의 호스트 포트만 바꿉니다. 예를 들어 A는 `127.0.0.1:18481:80`처럼 변경할 수 있습니다. 이후 명령, 브라우저 주소, 보고서에도 같은 포트를 사용합니다.

## 변경 기록

- v1: `Release v1 is online.` 문구를 포함한 최초 이미지
- v2: 실습 6에서 문구를 `Release v2 is online.`으로 변경하고 새 이미지로 빌드
