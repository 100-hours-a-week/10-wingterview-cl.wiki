<h1>1단계: Big Bang 방식 수작업 배포 설계</h1>

<h2>🧭 목차 (Table of Contents)</h2>
<ol>
  <li><a href="#architecture">시스템 아키텍처 구성도</a></li>
  <li><a href="#background">배포 개요 및 도입 배경</a></li>
  <li><a href="#tech-stack">기술 스택</a></li>
  <li><a href="#compare">배포 구조 비교</a></li>
  <li><a href="#process">수작업 배포 프로세스 설계</a></li>
  <li><a href="#risks">수작업 배포의 한계 및 리스크</a></li>
  <li><a href="#improvement">향후 개선 방향</a></li>
</ol>

<h2 id="architecture">1. 시스템 아키텍처 구성도</h2>
<pre>
[사용자]
   |
[Route 53 (도메인)]
   |
[VPC]
 └─ [EC2 인스턴스 (All-in-One: FE + BE + DB)]
       ├─ React 기반 프론트엔드
       ├─ Spring Boot 백엔드
       └─ MySQL DB (로컬)
   |
 └─ [S3 (이미지 저장소)]
   |
 └─ [GCP AI Instance] ← 백엔드에서 API 요청
</pre>

<h2 id="background">2. 배포 개요 및 도입 배경</h2>
<ul>
  <li><strong>현재 배포 방식:</strong> EC2에 직접 접속하여 Git pull, 빌드 및 수동 실행</li>
  <li><strong>도입 이유:</strong> DevOps 경험 부족, 초기 구축 비용 최소화, 배포 빈도 낮음</li>
  <li><strong>배포 현황:</strong> 일일 평균 배포 횟수: 1건 미만, 트래픽 소규모</li>
</ul>

<h2 id="tech-stack">3. 기술 스택</h2>
<table>
  <thead>
    <tr><th>구분</th><th>기술</th></tr>
  </thead>
  <tbody>
    <tr><td>프론트엔드</td><td>React</td></tr>
    <tr><td>백엔드</td><td>Spring Boot</td></tr>
    <tr><td>데이터베이스</td><td>MySQL (로컬)</td></tr>
    <tr><td>서버</td><td>AWS EC2 (Amazon Linux 2023)</td></tr>
    <tr><td>도메인</td><td>Route 53</td></tr>
    <tr><td>스토리지</td><td>Amazon S3</td></tr>
    <tr><td>외부 연동</td><td>GCP AI Instance (API 연동)</td></tr>
  </tbody>
</table>

<h2 id="compare">4. 배포 구조 비교</h2>
<table>
  <thead>
    <tr>
      <th>항목</th>
      <th>수작업(Big Bang) 배포</th>
      <th>CI/CD 자동화 배포</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>자동화 여부</td><td>없음</td><td>있음</td></tr>
    <tr><td>배포 대상</td><td>전체 서비스 일괄</td><td>선택적/점진적</td></tr>
    <tr><td>인적 개입</td><td>높음</td><td>낮음</td></tr>
    <tr><td>배포 속도</td><td>느림</td><td>빠름</td></tr>
    <tr><td>다운타임 발생 가능성</td><td>높음 (서비스 중단 O)</td><td>낮음 (무중단 가능)</td></tr>
    <tr><td>롤백</td><td>수동</td><td>자동 가능</td></tr>
  </tbody>
</table>

<h2 id="process">5. 수작업 배포 프로세스 설계</h2>

<h3>📋 배포 시나리오</h3>
<table>
  <thead>
    <tr>
      <th>단계</th>
      <th>책임자</th>
      <th>작업 내용</th>
      <th>도구/명령어</th>
      <th>다운타임</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>DevOps 담당자</td><td>EC2 SSH 접속</td><td><code>ssh ec2-user@&lt;IP&gt;</code></td><td>없음</td></tr>
    <tr><td>2</td><td>DevOps 담당자</td><td>서버 프로세스 중단</td><td><code>pkill -f java</code></td><td>시작</td></tr>
    <tr><td>3</td><td>DevOps 담당자</td><td>Git pull</td><td><code>git pull origin main</code></td><td>O</td></tr>
    <tr><td>4</td><td>DevOps 담당자</td><td>백엔드 빌드/실행</td><td><code>./gradlew build && java -jar build/*.jar</code></td><td>O</td></tr>
    <tr><td>5</td><td>DevOps 담당자</td><td>프론트엔드 배포</td><td><code>npm run build && cp -r build/* /var/www/html/</code></td><td>O</td></tr>
    <tr><td>6</td><td>DevOps 담당자</td><td>서버 상태 확인</td><td><code>curl localhost:8080/health</code></td><td>종료</td></tr>
  </tbody>
</table>

<ul>
  <li><strong>총 예상 소요 시간:</strong> 약 10~15분</li>
  <li><strong>다운타임 예상:</strong> 최대 5분 (서비스 중단)</li>
</ul>

<h2 id="risks">6. 수작업 배포의 한계 및 리스크</h2>
<table>
  <thead>
    <tr><th>항목</th><th>설명</th></tr>
  </thead>
  <tbody>
    <tr><td>인적 오류 가능성</td><td>명령어 오타, git 브랜치 실수 등</td></tr>
    <tr><td>배포 시간 증가</td><td>프로세스 중단~기동까지 평균 10분 소요</td></tr>
    <tr><td>사용자 서비스 중단</td><td>실시간 사용자에게 오류 노출 위험</td></tr>
    <tr><td>확장성 한계</td><td>사용자 증가 시 EC2 수동 관리 어려움</td></tr>
    <tr><td>협업 비효율</td><td>특정 인원에게만 배포 작업 집중됨</td></tr>
  </tbody>
</table>

<h2 id="improvement">7. 향후 개선 방향</h2>
<ul>
  <li>CI 도구(Jenkins, GitHub Actions) 도입으로 자동화</li>
  <li>Blue/Green 배포 전략을 통해 무중단 배포 설계</li>
  <li>EC2 분리 또는 ECS/EKS 등 컨테이너 기반 전환</li>
  <li>배포 로그 저장 및 롤백 전략 수립</li>
  <li>IaC (Terraform 등) 및 Ansible 도입 검토</li>
</ul>
