# PowerShell 명령과 출력 해설

Windows PowerShell에서 SSH를 시작했다. 접속 후 `[ec2-user@ip-10-0-1-120 ~]$`가 표시된 구간의 `sudo`, `systemctl`, `curl`은 **같은 화면에서 실행했지만 실행 위치는 EC2의 Amazon Linux 셸**이다. 아래 기록은 실제 명령과 핵심 출력을 남겼다. 주소는 검증 당시 값이며 인스턴스는 실습 후 종료했다.

## 1. PowerShell에서 EC2로 처음 접속

```powershell
ssh -i "$env:USERPROFILE\Downloads\jae-codyssey-key.pem" ec2-user@54.116.40.80
```

| 명령·출력 | 설명 | 이유 |
| --- | --- | --- |
| `ssh` | 로컬 Windows에서 원격 Linux 서버에 접속하는 클라이언트 명령 | EC2에서 웹 서버를 설치하고 확인할 원격 셸이 필요했다. |
| `-i` | 로그인 인증에 쓸 개인키 파일 경로 지정 | 인스턴스에 등록된 공개키와 쌍을 이루는 개인키를 사용할 수 있게 한다. |
| `$env:USERPROFILE` | 현재 Windows 사용자의 프로필 폴더 경로 | 사용자 이름을 경로에 직접 입력하지 않고 다운로드 폴더를 가리킬 수 있다. |
| `ec2-user@54.116.40.80` | Amazon Linux 사용자 이름과 검증 당시 EC2 퍼블릭 IPv4 | 어느 서버에 어떤 운영체제 사용자로 접속할지 지정해야 한다. |
| `The authenticity of host ... can't be established` | 처음 만난 서버의 **호스트 키** 확인 메시지 | 호스트 키 지문을 확인할 수 있으며, 이번 사례에서는 SSH 서버가 응답했음을 보여줬다. |
| `Permanently added ... to the list of known hosts` | `yes`를 입력한 뒤 서버 키가 로컬 `known_hosts`에 저장된 상태 | 다음 접속 때 클라이언트가 이 서버의 키를 기억한다. |
| `UNPROTECTED PRIVATE KEY FILE` / `bad permissions` | Windows의 파일 권한이 너무 넓어 OpenSSH가 개인키 사용을 거부한 상태 | 바꿔야 할 범위가 EC2 네트워크가 아닌 Windows의 키 파일이라는 근거가 된다. |
| `Permission denied (publickey,...)` | 서버 로그인 인증 실패 | 서버와 통신이 도달한 뒤 인증에서 막혔다는 점을 보여준다. 정확한 원인은 앞선 개인키 경고로 좁혔다. |

**이 순서인 이유** · 먼저 실제 연결을 시도해야 어디서 실패했는지 알 수 있다. 호스트 키 확인 메시지로 SSH가 서버까지 도달한 것을 확인했고, 이어진 개인키 오류로 점검 대상을 Windows의 파일 권한으로 좁혔다.

## 2. Windows에서 개인키 권한 수정

```powershell
$keyPath = "$env:USERPROFILE\Downloads\jae-codyssey-key.pem"
$windowsUser = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name
icacls.exe "$keyPath" /reset
icacls.exe "$keyPath" /grant:r "${windowsUser}:(R)"
icacls.exe "$keyPath" /inheritance:r
```

| 명령 | 설명 | 이유 |
| --- | --- | --- |
| `$keyPath = ...` | 동일한 `.pem` 파일 경로를 변수에 저장한다. | 권한 수정과 재접속에서 같은 파일을 지정해 경로 오타를 줄인다. |
| `$windowsUser = ...GetCurrent().Name` | 현재 실행 중인 Windows 사용자 이름을 알아낸다. | SSH를 다시 실행할 주체에게만 직접 읽기 권한을 부여하기 위해서다. |
| `icacls.exe ... /reset` | 키 파일의 명시적 권한을 기본 상속 권한 상태로 초기화한다. | 이전에 따로 부여된 권한이 수정 후에도 남는 일을 막는다. |
| `icacls.exe ... /grant:r ...:(R)` | 현재 사용자에게 읽기(`R`) 권한을 직접 부여한다. `/grant:r`은 해당 사용자의 기존 명시적 허용 권한을 교체한다. | 상속을 끈 뒤에도 현재 사용자가 키를 읽을 수 있게 보장한다. |
| `icacls.exe ... /inheritance:r` | 상속을 끄고 폴더에서 물려받은 권한을 제거한다. 직접 부여한 읽기 권한은 남는다. | 다른 사용자나 그룹에 상속된 권한을 제거해 키 파일의 접근 범위를 좁힌다. |

**실제 출력** · 세 번 모두 `1 파일을 처리했으며 0 파일은 처리하지 못했습니다.`가 표시됐다. [AWS의 Windows 개인키 권한 해결 절차](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html)

**이 순서인 이유** · 기존 권한을 초기화한 뒤 내 계정에 읽기 권한을 넣고, 마지막에 다른 주체가 물려받은 권한을 제거해야 자신의 읽기 권한을 남길 수 있다.

## 3. 같은 조건으로 재접속하고 접속 사용자 확인

```powershell
ssh -i "$keyPath" ec2-user@54.116.40.80
```

접속 후 **EC2 셸**에서 실행했다.

```bash
whoami
```

**실제 출력** · Amazon Linux 2023 시작 화면과 `[ec2-user@ip-10-0-1-120 ~]$` 프롬프트가 나타났고 `whoami`는 `ec2-user`를 출력했다.

**이 순서인 이유** · 같은 키·주소·사용자로 다시 접속해 수정한 조건만 비교했다. `whoami`로 다음 Linux 명령을 실행할 위치와 사용자를 확인했다.

## 4. EC2에 Nginx 설치·실행·상태 확인

```bash
sudo dnf install -y nginx
sudo systemctl enable --now nginx
systemctl is-active nginx
```

| 명령·출력 | 설명 | 이유 |
| --- | --- | --- |
| `sudo dnf install -y nginx` | 관리자 권한으로 `dnf`를 실행해 Nginx를 설치한다. `-y`는 설치 확인 질문에 자동으로 동의한다. | Ubuntu와 다른 Amazon Linux의 패키지 관리 도구로 Nginx 실행 파일과 서비스 정의를 먼저 설치한다. |
| `Dependencies resolved.` / `Complete!` | 필요한 의존 패키지를 확정했고 설치가 끝났음을 표시한다. | 후속 서비스 시작 명령을 실행할 수 있는 상태인지 확인할 수 있다. |
| `sudo systemctl enable --now nginx` | Nginx를 지금 시작하고 OS 부팅 시에도 시작되도록 등록한다. 등록 과정에서 `Created symlink ... nginx.service`가 출력됐다. | 현재 접속 검증에 응답하게 하고, 재부팅 뒤에도 수동 시작이 필요 없게 한다. |
| `systemctl is-active nginx` → `active` | 현재 Nginx 서비스가 실행 중임을 확인한다. | 부팅 등록 여부와 현재 프로세스가 실행 중인지 구분해 점검한다. |

**이 순서인 이유** · 서비스 파일을 제공하는 패키지를 먼저 설치해야 Nginx를 시작할 수 있다. 시작 명령을 실행한 뒤 상태를 따로 조회해 실제 실행 여부를 확인했다. [Amazon Linux 패키지 설치 안내](https://docs.aws.amazon.com/linux/al2023/ug/package-management.html)

## 5. EC2 아웃바운드와 내부 HTTP 응답 확인

```bash
curl -I --max-time 15 https://example.com
curl -I http://localhost
```

| 명령·출력 | 설명 | 이유 |
| --- | --- | --- |
| `curl -I` | HTTP HEAD 요청을 보내 응답 본문 대신 헤더를 확인한다. | 페이지 전체를 출력하지 않고 상태 코드와 서버 정보를 확인하기 위해 사용했다. |
| `--max-time 15` | 요청이 끝날 때까지 최대 15초만 기다린다. | 통신이 막혀도 오래 기다리지 않고 결과를 바탕으로 다음 점검을 진행할 수 있다. |
| `https://example.com` → `HTTP/2 200` | EC2에서 외부 HTTPS 사이트까지 요청을 보내고 정상 응답을 받았다. | EC2의 외부 인터넷 경로와 응답 왕복을 확인한다. |
| `http://localhost` → `HTTP/1.1 200 OK` | EC2 자신에게 요청해 정상 웹 응답을 받았다. | 외부 라우팅이나 보안 그룹과 분리해 서버 자체의 동작을 확인할 수 있다. |
| `Server: nginx/1.30.8` | localhost 응답을 보낸 웹 서버가 Nginx였음을 헤더로 확인했다. | 의도한 웹 서버가 응답한 것을 HTTP 상태 코드와 함께 검증한다. |

**이 순서인 이유** · 외부 인터넷으로 나갈 수 있는지와, EC2 내부에서 Nginx가 응답하는지를 개별 요청으로 확인했다. 마지막에 내 PC 브라우저에서 `http://54.116.40.80`을 열어 외부에서 들어오는 경로까지 검증했다. 브라우저 접속은 과제의 **A 방식**이다. [브라우저 접속 캡처와 설명](../docs/README.md#web-access)
