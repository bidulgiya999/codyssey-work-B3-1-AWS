# AWS VPC 웹 서버 배포 실습

AWS 서울 리전(`ap-northeast-2`)에 실습용 VPC와 퍼블릭 서브넷을 만들고, Amazon Linux 2023이 실행되는 EC2에 Nginx를 배포했습니다.

## 구성

| 항목 | 실습 설정 |
| --- | --- |
| VPC | `jae-codyssey-vpc` · `10.0.0.0/16` |
| 퍼블릭 서브넷 | `jae-codyssey-public-subnet` · `10.0.1.0/24` |
| 인터넷 게이트웨이 | `jae-codyssey-igw` |
| 기본 인터넷 경로 | `0.0.0.0/0` → `jae-codyssey-igw` |
| 인스턴스 | `jae-codyssey-web` · `t3.micro` 1대 · Amazon Linux 2023 · Nginx |
| 보안 그룹 | `jae-codyssey-web-sg` · HTTP TCP 80은 `0.0.0.0/0`, SSH TCP 22는 내 공인 IPv4 `/32` |
| 실습 사용자 | `jae-codyssey` · 실습에 필요한 EC2/VPC 권한을 연결함 |

[아키텍처 다이어그램](docs/architecture.png)

[라우팅 설정 화면](docs/screenshots/routes-active.png)

## 외부 접속 검증

- **검증 방식** · A (Windows 브라우저 접속)
- **검증 당시 URL** · `http://54.116.40.80`
- **검증 결과** · 브라우저에서 Nginx 기본 페이지가 정상적으로 표시됨
- **제출용 캡처** · [브라우저 접속 화면](docs/screenshots/web-access.png)

| 함께 확인한 항목 | 결과 |
| --- | --- |
| Windows PowerShell에서 EC2에 SSH 접속 | `whoami` → `ec2-user` |
| EC2에서 `curl -I https://example.com` | `HTTP/2 200` |
| EC2에서 `curl -I http://localhost` | `HTTP/1.1 200 OK`, `Server: nginx/1.30.8` |

외부 접속을 검증한 뒤 EC2 인스턴스를 종료했습니다. 위 URL은 검증 당시 주소입니다.

## 실습 기록

- [트러블슈팅 보고서](docs/troubleshooting.md)
- [리소스 정리 체크리스트](docs/cleanup-checklist.md)
