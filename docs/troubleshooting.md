# 트러블슈팅 보고서

## Windows에서 SSH 키 파일 권한 오류

### 증상

Windows PowerShell에서 키 페어의 `.pem` 파일로 Amazon Linux 2023 인스턴스에 접속할 때 `UNPROTECTED PRIVATE KEY FILE`, `bad permissions`, `Permission denied (publickey,...)`가 표시됐다.

### 가설

키 파일에 다른 Windows 사용자나 그룹이 접근할 수 있는 권한이 있어 OpenSSH가 인증에 사용할 키를 무시한 것으로 판단했다.

### 검증

첫 연결 시 서버의 호스트 키 확인 메시지가 표시돼 SSH 연결이 EC2에 도달했다는 점을 확인했다. 이후 `This private key will be ignored`와 `bad permissions`가 이어져, 실패 지점을 Windows의 키 파일 검사로 좁혔다.

### 조치

PowerShell에서 `icacls`로 해당 키 파일의 권한을 초기화하고, 현재 Windows 사용자에게 읽기 권한을 부여한 뒤 상속된 권한을 제거했다.

```powershell
$keyPath = "$env:USERPROFILE\Downloads\jae-codyssey-key.pem"
$windowsUser = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name
icacls.exe "$keyPath" /reset
icacls.exe "$keyPath" /grant:r "${windowsUser}:(R)"
icacls.exe "$keyPath" /inheritance:r
```

### 결과

같은 키와 서버 주소로 다시 접속하자 Amazon Linux 2023 셸이 열렸다. 서버에서 `whoami`를 실행해 `ec2-user`가 반환되는 것을 확인했다.

### 재발 방지

Windows에서 새 `.pem` 키를 받으면 첫 SSH 접속 전에 파일의 소유자와 읽기 권한을 확인한다. 키 파일은 현재 사용자만 읽을 수 있도록 하고, 소스 저장소에는 포함하지 않는다.
