<h1>📄 [1단계] 수작업(Big Bang) 배포 설계</h1>

<h2>🧭 목차 (Table of Contents)</h2>
<ol>
  <li><a href="#1">시스템 아키텍처 구성도</a></li>
  <li><a href="#2">배포 개요 및 도입 배경</a></li>
  <li><a href="#3">수작업 배포 프로세스 설계</a></li>
  <li><a href="#4">배포 절차 체크리스트</a></li>
  <li><a href="#5">수작업 배포의 한계 및 리스크</a></li>
  <li><a href="#6">향후 개선 방향 (예고)</a></li>
  <li><a href="#7">부록: 참고 자료</a></li>
</ol>

<h2 id="1">1. 시스템 아키텍처 구성도</h2>


<h2 id="2">2. 배포 개요 및 도입 배경</h2>

<ul>
  <li><strong>배포 대상 서비스:</strong> React + Spring Boot 기반 웹 서비스 + AI 분석 서버 (GCP)</li>
  <li><strong>현재 배포 방식:</strong> 모든 컴포넌트 수작업 배포 (Big Bang)</li>
  <li><strong>도입 이유:</strong>
    <ul>
      <li>초기 인프라 구성 중이며, 자동화 준비 시간 필요</li>
      <li>트래픽/배포 빈도 낮고, 직접 제어가 쉬운 상황</li>
      <li>GCP 연동 및 EC2 수동 SSH 등 복합 작업 수월하게 관리</li>
    </ul>
  </li>
</ul>

<h2>2.1. 사용 기술 스택</h2>

<table>
  <thead>
    <tr>
      <th>기술</th>
      <th>역할</th>
      <th>선택 이유</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>EC2</td>
      <td>Spring Boot 서버 / Jenkins 실행</td>
      <td>유연한 제어, SSH 접근, 자동화 및 테스트 용이</td>
    </tr>
    <tr>
      <td>RDS (MySQL)</td>
      <td>운영용 DB</td>
      <td>자동 백업, 고가용성(Multi-AZ), 보안/모니터링 자동화</td>
    </tr>
    <tr>
      <td>ALB</td>
      <td>트래픽 분산 / Blue-Green 배포 제어</td>
      <td>경로 기반 라우팅, 무중단 배포, 고가용성 구성</td>
    </tr>
    <tr>
      <td>Route 53</td>
      <td>도메인 관리</td>
      <td>사용자 도메인 연결 및 헬스체크 지원</td>
    </tr>
    <tr>
      <td>CloudFront</td>
      <td>정적 리소스 CDN</td>
      <td>전 세계 빠른 응답속도, 캐싱 처리, S3와 연동</td>
    </tr>
    <tr>
      <td>S3</td>
      <td>FE 정적 파일 저장소</td>
      <td>빌드 결과 업로드로 서버리스 배포 가능</td>
    </tr>
    <tr>
      <td>WAF</td>
      <td>웹 애플리케이션 방화벽</td>
      <td>SQL Injection, XSS 등 공격 차단</td>
    </tr>
    <tr>
      <td>Bastion Host</td>
      <td>보안 게이트웨이</td>
      <td>프라이빗 인스턴스 SSH 접근 보안 강화</td>
    </tr>
    <tr>
      <td>CloudWatch</td>
      <td>모니터링 / 로그 수집</td>
      <td>애플리케이션 상태, 리소스 지표 추적</td>
    </tr>
    <tr>
      <td>IGW</td>
      <td>퍼블릭 서브넷 인터넷 게이트웨이</td>
      <td>인터넷 통신이 필요한 인스턴스 연결용</td>
    </tr>
    <tr>
      <td>GitHub</td>
      <td>소스 버전 관리 / Webhook</td>
      <td>Jenkins와 연동한 자동화, 협업
</table>

<h2>📦 배포 구조 비교</h2>

<h3>✅ Cloud-native 방식: S3 + CloudFront + WAF + 분리된 BE/DB</h3>

<ul>
  <li><strong>정적 파일:</strong> S3 + CloudFront로 글로벌 전송 속도 향상</li>
  <li><strong>보안:</strong> WAF + ALB로 계층 보안 강화</li>
  <li><strong>무중단 배포:</strong> Blue/Green 배포로 다운타임 최소화</li>
  <li><strong>확장성:</strong> FE/BE/DB 각각 독립적으로 스케일 가능</li>
  <li><strong>관리 효율:</strong> FE는 빌드 후 S3에 업로드만으로 배포 완료</li>
</ul>

<h4>💰 월간 예상 비용 (서울 리전, 소규모 기준)</h4>
<table>
  <thead>
    <tr>
      <th>항목</th>
      <th>내용</th>
      <th>예상 비용</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>S3</td>
      <td>5GB 정적 파일 + 월 5만 요청</td>
      <td>$0.15</td>
    </tr>
    <tr>
      <td>CloudFront</td>
      <td>50GB 데이터 전송</td>
      <td>$4~5</td>
    </tr>
    <tr>
      <td>WAF</td>
      <td>ACL 1개 + Rule 10개 기준</td>
      <td>$5 + 사용량 기반</td>
    </tr>
    <tr>
      <td>EC2 (BE)</td>
      <td>t3.small</td>
      <td>$17~20</td>
    </tr>
    <tr>
      <td>RDS (MySQL)</td>
      <td>db.t3.micro + 20GB 저장소</td>
      <td>$15~20</td>
    </tr>
    <tr>
      <td><strong>총합</strong></td>
      <td></td>
      <td><strong>$40~50</strong></td>
    </tr>
  </tbody>
</table>

---

<h3>❎ 통합 EC2 방식: 하나의 서버에 FE/BE/DB 모두 배포</h3>

<ul>
  <li><strong>장점:</strong> 구조 단순, 비용 저렴, 빠른 테스트 환경 구성 가능</li>
  <li><strong>단점:</strong> 보안/가용성/확장성 취약, 무중단 배포 어려움</li>
</ul>

<h4>💰 월간 예상 비용</h4>

<table>
  <thead>
    <tr>
      <th>항목</th>
      <th>내용</th>
      <th>예상 비용</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>EC2</td>
      <td>t3.medium + 30GB EBS</td>
      <td>$30~35</td>
    </tr>
    <tr>
      <td><strong>총합</strong></td>
      <td></td>
      <td><strong>$30~35</strong></td>
    </tr>
  </tbody>
</table>

<h2>🆚 RDS vs EC2 + MySQL</h2>

<table>
  <thead>
    <tr>
      <th>항목</th>
      <th>EC2 + MySQL</th>
      <th>RDS (MySQL)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>설정 및 운영</td>
      <td>직접 설치 및 구성 필요</td>
      <td>콘솔/CLI에서 빠르게 설정</td>
    </tr>
    <tr>
      <td>백업/복구</td>
      <td>수동 스크립트 필요</td>
      <td>자동 백업 및 포인트 복구</td>
    </tr>
    <tr>
      <td>장애 대응</td>
      <td>직접 이중화 구성</td>
      <td>Multi-AZ 지원, 자동 장애 조치</td>
    </tr>
    <tr>
      <td>확장성</td>
      <td>수동 스케일링</td>
      <td>버튼 클릭 또는 API로 확장 가능</td>
    </tr>
    <tr>
      <td>보안</td>
      <td>보안 그룹/암호화 수동 구성</td>
      <td>IAM, KMS 기반 암호화 제공</td>
    </tr>
    <tr>
      <td>모니터링</td>
      <td>별도 툴 설치 필요</td>
      <td>CloudWatch, Insights 기본 제공</td>
    </tr>
    <tr>
      <td>비용</td>
      <td>약 $30~45</td>
      <td>약 $50~70</td>
    </tr>
  </tbody>
</table>

<h3>🔚 선택 결론</h3>

<ul>
  <li><strong>테스트, 커스터마이징 필요 → EC2</strong></li>
  <li><strong>운영 환경, 고가용성, 자동화 필요 → RDS</strong></li>
</ul>

---

<h2>🏁 결론</h2>

<ul>
  <li><strong>PoC / 테스트 / 단기 프로젝트</strong>라면 통합 EC2도 충분</li>
  <li><strong>운영 환경, 보안, 확장성, 무중단 배포</strong>이 중요한 경우 Cloud-native 구조(S3 + CloudFront + WAF + RDS 등)가 압도적으로 유리</li>
</ul>


<h2 id="3">3. 수작업 배포 프로세스 설계</h2>

<table>
  <thead>
    <tr>
      <th>단계</th>
      <th>수행 내용</th>
      <th>도구/명령어</th>
      <th>비고</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>React 앱 빌드</td>
      <td><code>npm run build</code></td>
      <td></td>
    </tr>
    <tr>
      <td>2</td>
      <td>정적 파일 업로드</td>
      <td><code>aws s3 sync build/ s3://my-bucket</code></td>
      <td></td>
    </tr>
    <tr>
      <td>3</td>
      <td>Spring Boot jar 빌드</td>
      <td><code>./gradlew bootJar</code></td>
      <td></td>
    </tr>
    <tr>
      <td>4</td>
      <td>EC2 접속 및 JAR 업로드</td>
      <td><code>ssh</code></td>
      <td></td>
    </tr>
    <tr>
      <td>5</td>
      <td>서비스(백엔드 서버) 중단 및 재시작</td>
      <td><code>pkill</code>, <code>java -jar</code></td>
      <td>ALB 사용 중, 다운타임 1~2분</td>
    </tr>
    <tr>
      <td>6</td>
      <td>DB 수동 변경</td>
      <td><code>mysql</code> CLI</td>
      <td></td>
    </tr>
    <tr>
      <td>7</td>
      <td>AI 서버 연동 확인</td>
      <td>Postman 등</td>
      <td>GCP 외부 API 호출</td>
    </tr>
  </tbody>
</table>

<h2 id="4">4. 배포 절차 체크리스트 ✅</h2>

<h2 id="5">5. 수작업 배포의 한계 및 리스크</h2>

<ul>
  <li>🔸 다운타임 발생 가능 (서버 재시작 시)</li>
  <li>🔸 자동화/히스토리 부재 → 롤백 어려움</li>
  <li>🔸 CLI 오타 등 사람 실수 가능성</li>
  <li>🔸 GCP-AWS 멀티클라우드 연동 복잡성 증가</li>
  <li>🔸 테스트 자동화 없음 (전부 수동 검증)</li>
</ul>

<h2 id="6">6. 향후 개선 방향 (예고)</h2>

<table>
  <thead>
    <tr>
      <th>단계</th>
      <th>목표</th>
      <th>주요 도입 기술</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>2단계</td>
      <td>Jenkins 기반 CI/CD</td>
      <td>Jenkins, GitHub Webhook, EC2 Agent</td>
    </tr>
    <tr>
      <td>3단계</td>
      <td>Blue/Green 배포</td>
      <td>EC2 Auto Scaling, ALB, Route53</td>
    </tr>
    <tr>
      <td>추가</td>
      <td>GCP AI 서버 자동화</td>
      <td>GitHub Actions 또는 Cloud Build</td>
    </tr>
  </tbody>
</table>

<h2 id="7">7. 부록: 참고 자료</h2>
<ul>
  <li><code>aws s3 sync build/ s3://your-bucket-name</code> – S3 정적 파일 배포</li>
  <li><code>ssh -i "key.pem" ec2-user@your-ec2-ip</code> – EC2 접속</li>
  <li><code>java -jar app.jar</code> – Spring Boot 실행</li>
  <li>GCP 외부 API 테스트 – Postman, curl 활용</li>
  <li>아키텍처 다이어그램 – Draw.io 또는 Mermaid</li>
</ul>
