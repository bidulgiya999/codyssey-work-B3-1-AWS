# 실습 그림과 증빙

## GitHub의 Last commit message

**Last commit message**는 해당 파일이나 폴더를 마지막으로 변경한 **커밋의 제목**이다. 커밋은 저장소에 남긴 변경 기록이며, 제목은 그때 무엇을 추가하거나 수정했는지 짧게 설명한다.

| 기존 영어 메시지 | 한국어 뜻 |
| --- | --- |
| `Initialize AWS lab submission` | AWS 실습 제출용 저장소를 시작하고 첫 README를 추가함 |
| `Add AWS lab submission` | 아키텍처, 외부 접속 증빙, 트러블슈팅 보고서, 리소스 정리 기록을 추가함 |
| `Explain AWS lab goals and add study guides` | 과제의 의미와 목표를 설명하고 개념·용어사전과 PowerShell 해설을 추가함 |

<a name="architecture"></a>

## 아키텍처 다이어그램

![서울 리전에서 인터넷 게이트웨이를 통해 퍼블릭 서브넷의 EC2 Nginx로 연결되는 구성](architecture.png)

**그림 설명** · 검증 당시 내 PC 브라우저가 EC2의 퍼블릭 IPv4에 HTTP 요청을 보냈다. 요청은 인터넷 게이트웨이를 통해 퍼블릭 서브넷의 EC2에 도달했고, 보안 그룹에서 TCP 80을 허용해 Nginx가 응답했다. SSH 22는 내 공인 IPv4 `/32`만 허용했다. 아래쪽 라우팅 테이블은 해당 서브넷에 적용되는 경로이며, `0.0.0.0/0 → IGW`는 인터넷 방향 기본 경로다.

<a name="routes-active"></a>

## 라우팅 설정 화면

![Route Table에서 local 경로와 인터넷 게이트웨이 기본 경로가 모두 활성으로 표시된 AWS 콘솔](screenshots/routes-active.png)

**그림 설명** · `10.0.0.0/16 → local`은 VPC 내부 통신에 쓰인다. `0.0.0.0/0 → igw-…`의 상태가 **활성**이어서, 더 구체적인 경로가 없는 IPv4 목적지로는 인터넷 게이트웨이를 사용하도록 설정됐음을 확인했다.

<a name="web-access"></a>

## 외부 브라우저 접속 결과

![Windows 브라우저의 주소창에 검증 당시 퍼블릭 IP가 있고 화면에 Welcome to nginx가 표시됨](screenshots/web-access.png)

**그림 설명** · Windows 브라우저에서 검증 당시 주소 `http://54.116.40.80`으로 접속하자 **Welcome to nginx!**가 표시됐다. 이 화면이 과제의 **A 방식 외부 접속 증빙**이다. 주소창의 ‘주의 요함’은 이 실습에서 TLS 없이 HTTP로 접속했기 때문에 표시된다.

<a name="ebs-deleted"></a>

## EBS 볼륨 삭제 확인

![EC2 볼륨 목록에서 실습 볼륨 ID를 검색했을 때 일치하는 볼륨이 없다는 결과](screenshots/ebs-deleted.png)

**그림 설명** · EC2를 종료한 뒤 루트 EBS 볼륨 ID `vol-050981a864b7153f5`를 검색했다. **일치하는 볼륨을 찾을 수 없음**이 표시되어 실습 볼륨이 남아 있지 않음을 확인했다.

<a name="elastic-ip-none"></a>

## 탄력적 IP 미할당 확인

![탄력적 IP 주소 화면에 이 리전에서 탄력적 IP 주소를 찾을 수 없다고 표시됨](screenshots/elastic-ip-none.png)

**그림 설명** · 서울 리전의 탄력적 IP 목록이 비어 있다. 이번 실습에서는 EC2에 자동 할당된 퍼블릭 IPv4를 사용했으므로, 별도로 반환할 탄력적 IP가 없었다.
