# AWS VPC 웹 서버 배포 실습

AWS 서울 리전(`ap-northeast-2`)에 실습용 VPC와 퍼블릭 서브넷을 만들고, Amazon Linux 2023이 실행되는 EC2에 Nginx를 배포했습니다.

## 웹 서버 실습 페이지

[공개 페이지에서 다이어그램·영상·평가 질문 열기](https://bidulgiya999.github.io/codyssey-work-B3-1-AWS/) · [main 브랜치의 실습 페이지 소스](docs/index.html)

## 과제의 의미와 목표

이 과제는 AWS에서 **외부 사용자의 웹 요청이 서버까지 도달하고 응답을 받으려면 어떤 조건이 필요한지** 직접 구성하고 검증하는 실습입니다. 배포, 접근 제어, 문제 해결, 리소스 정리까지 한 흐름으로 다룹니다.

- **네트워크 설계** · VPC, 퍼블릭 서브넷, 인터넷 게이트웨이와 라우팅 테이블을 구성하고 요청과 응답의 경로를 설명합니다.
- **최소 권한** · 웹 접속은 HTTP 80번으로 공개하고 SSH 22번은 내 공인 IP에 제한합니다. IAM에는 실습에 필요한 AWS 작업만 허용합니다.
- **동작 검증과 문제 해결** · SSH 접속, EC2의 외부 통신, localhost HTTP 200, 외부 브라우저 응답을 각각 확인하고, 오류는 로그를 근거로 원인을 좁혀 해결합니다.
- **운영과 정리** · 실습 리소스를 이름과 ID로 식별하고, 종료·삭제 결과를 체크리스트에 기록해 사용하지 않는 리소스의 비용을 방지합니다.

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

[아키텍처 다이어그램과 그림 설명](docs/README.md#architecture)

[라우팅 설정 화면과 그림 설명](docs/README.md#routes-active)

## 외부 접속 검증

- **검증 방식** · A (Windows 브라우저 접속)
- **검증 당시 URL** · `http://54.116.40.80`
- **검증 결과** · 브라우저에서 Nginx 기본 페이지가 정상적으로 표시됨
- **제출용 캡처** · [브라우저 접속 화면과 그림 설명](docs/README.md#web-access)

| 함께 확인한 항목 | 결과 |
| --- | --- |
| Windows PowerShell에서 EC2에 SSH 접속 | `whoami` → `ec2-user` |
| EC2에서 `curl -I https://example.com` | `HTTP/2 200` |
| EC2에서 `curl -I http://localhost` | `HTTP/1.1 200 OK`, `Server: nginx/1.30.8` |

외부 접속을 검증한 뒤 EC2 인스턴스를 종료했습니다. 위 URL은 검증 당시 주소입니다.

## 실습 기록

- [트러블슈팅 보고서](<docs/troubleshooting(SSH-키-권한-오류-해결).md>)
- [리소스 정리 체크리스트](<docs/cleanup-checklist(리소스-정리-확인).md>)
- [PowerShell 명령·출력 해설](powershell/README.md)
- [실습 그림과 증빙](docs/README.md)
- [AWS 실습 개념북과 용어사전](concepts/README.md)
- [체크리스트 17개 답변과 이유](answers/README.md)
