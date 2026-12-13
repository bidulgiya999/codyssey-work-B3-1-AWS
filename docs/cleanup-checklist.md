# 리소스 정리 체크리스트

실습 리전은 서울(`ap-northeast-2`)이다. 외부 브라우저 접속을 검증한 뒤 리소스를 정리했다.

| 항목 | 결과 | 확인 근거 |
| --- | --- | --- |
| EC2 · `jae-codyssey-web` | 종료 완료 | 콘솔에서 `i-0159206b88770cf0f`가 `종료됨(Terminated)`으로 표시됨 |
| EBS · `vol-050981a864b7153f5` | 삭제 확인 | 볼륨 ID 검색 결과가 비어 있음. [EBS 삭제 확인 화면](screenshots/ebs-deleted.png) |
| 인터넷 게이트웨이 · `jae-codyssey-igw` | 분리 및 삭제 완료 | 실습 VPC에서 분리한 뒤 인터넷 게이트웨이 삭제 작업 완료 |
| VPC · `jae-codyssey-vpc` | 삭제 완료 | 실습 IAM 사용자로 `vpc-0fb20de456585968c` 삭제 작업 완료 |
| 퍼블릭 서브넷 · 라우팅 테이블 · 보안 그룹 | VPC 삭제에 포함 | 실습 VPC에 연결된 구성 요소로, VPC 콘솔에서 함께 삭제됨 |
| 탄력적 IP(Elastic IP) | 미할당 · 반환 대상 없음 | EC2에서는 자동 할당 퍼블릭 IPv4를 사용함. 탄력적 IP 목록에서 할당된 주소가 없음을 확인함. [탄력적 IP 확인 화면](screenshots/elastic-ip-none.png) |
| SSH 키 페어 · `jae-codyssey-key` | 삭제 완료 | 서울 리전의 EC2 키 페어 삭제 작업 완료 |
| NAT Gateway · ELB/ALB · RDS | 해당 없음 | 이번 실습에서 생성하지 않음 |

실제 청구액은 이 체크리스트 작성 시 확인하지 못했다.
