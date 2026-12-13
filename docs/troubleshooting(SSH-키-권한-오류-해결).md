# 트러블슈팅 보고서

## Windows에서 SSH 키 파일 권한 오류

### 증상

Windows PowerShell에서 키 페어의 `.pem` 파일로 Amazon Linux 2023 인스턴스에 접속할 때 `UNPROTECTED PRIVATE KEY FILE`, `bad permissions`, `Permission denied (publickey,...)`가 표시됐다.

### 가설

키 파일에 다른 Windows 사용자나 그룹이 접근할 수 있는 권한이 있어 OpenSSH가 인증에 사용할 키를 무시한 것으로 판단했다.

### 검증

첫 연결 시 서버의 호스트 키 확인 메시지가 표시돼 SSH 연결이 EC2에 도달했다는 점을 확인했다. 이후 `This private key will be ignored`와 `bad permissions`가 이어져, 실패 지점을 Windows의 키 파일 검사로 좁혔다.

### 조치

- **설명** · 로컬 Windows PowerShell에서 `icacls`로 `.pem` 파일 하나의 접근 권한을 바꿨다. 권한을 초기화하고 현재 Windows 사용자에게 읽기 권한을 부여한 다음, 상위 폴더에서 물려받은 권한을 제거했다.
- **이유** · 서버가 호스트 키를 보냈으므로 SSH 연결은 EC2까지 도달했다. 오류가 개인키 파일의 `bad permissions`를 지목했기 때문에, 서버 쪽 설정 대신 실패가 발생한 Windows 파일 권한을 수정했다.

```powershell
# 아래 명령이 같은 개인키 파일 하나를 대상으로 하도록 경로를 변수에 저장한다.
$keyPath = "$env:USERPROFILE\Downloads\jae-codyssey-key.pem"

# 읽기 권한을 부여할 주체를 현재 로그인한 Windows 사용자로 지정한다.
$windowsUser = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name

# 기존 명시적 권한을 제거하고 상위 폴더의 기본 상속 권한 상태로 초기화한다.
icacls.exe "$keyPath" /reset

# 현재 사용자에게 명시적 읽기 권한(R)을 준다. /grant:r은 그 사용자의 기존 허용 권한을 교체한다.
icacls.exe "$keyPath" /grant:r "${windowsUser}:(R)"

# 상위 폴더의 권한 상속을 끄고 상속된 항목을 제거한다. 방금 부여한 명시적 읽기 권한은 남는다.
icacls.exe "$keyPath" /inheritance:r
```

**이 순서로 실행한 이유** · 초기화부터 해서 이전에 설정된 명시적 권한을 제거했다. 상속된 권한을 끊기 전에 내 계정의 읽기 권한을 별도로 넣어, 다른 사용자나 그룹에 상속된 권한을 제거하고도 내가 키를 읽을 수 있게 했다. 세 명령 모두 처리 실패가 0건으로 표시된 후 같은 키·사용자·주소로 다시 접속해 변경 효과를 확인했다. [AWS Windows SSH 키 권한 해결 안내](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html)

### 결과

같은 키와 서버 주소로 다시 접속하자 Amazon Linux 2023 셸이 열렸다. 서버에서 `whoami`를 실행해 `ec2-user`가 반환되는 것을 확인했다.

### 재발 방지

Windows에서 새 `.pem` 키를 받으면 첫 SSH 접속 전에 파일의 소유자와 읽기 권한을 확인한다. 키 파일은 현재 사용자만 읽을 수 있도록 하고, 소스 저장소에는 포함하지 않는다.
