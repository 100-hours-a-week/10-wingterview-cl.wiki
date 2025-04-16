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

<pre>
[사용자 브라우저]
       │
       ▼
[Route 53] ── 도메인 관리
       │
       ▼
[CloudFront] ── CDN + 캐싱
       │
       ▼
[S3] ── React 정적 파일 (.html, .js, .css)
       │
       └────→ [API 요청]
                     │
                     ▼
      [Application Load Balancer (ALB)]
                     │
                     ▼
       [EC2 인스턴스 (Spring Boot 서버)]
                     │
                     ▼
         [RDS 또는 DynamoDB]
                     │
                     ▼
         [GCP AI 서버] ← (비동기 연동)
</pre>

<p>🔹 <strong>AI 서버는 GCP에 위치하며, EC2 백엔드가 필요 시 API 호출 방식으로 비동기 요청을 수행합니다.</strong></p>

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

<h2 id="3">3. 수작업 배포 프로세스 설계</h2>

<table>
  <thead>
    <tr>
      <th>단계</th>
      <th>수행 내용</th>
      <th>도구/명령어</th>
      <th>담당자</th>
      <th>비고</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>React 앱 빌드</td>
      <td><code>npm run build</code></td>
      <td>FE 개발자</td>
      <td></td>
    </tr>
    <tr>
      <td>2</td>
      <td>정적 파일 업로드</td>
      <td><code>aws s3 sync</code></td>
      <td>FE 개발자</td>
      <td></td>
    </tr>
    <tr>
      <td>3</td>
      <td>Spring Boot 빌드</td>
      <td><code>./gradlew bootJar</code></td>
      <td>BE 개발자</td>
      <td></td>
    </tr>
    <tr>
      <td>4</td>
      <td>EC2 접속 및 JAR 업로드</td>
      <td><code>scp</code>, <code>ssh</code></td>
      <td>BE 개발자</td>
      <td></td>
    </tr>
    <tr>
      <td>5</td>
      <td>서비스 중단 및 재시작</td>
      <td><code>pkill</code>, <code>java -jar</code></td>
      <td>BE 개발자</td>
      <td>ALB 사용 중</td>
    </tr>
    <tr>
      <td>6</td>
      <td>DB 수동 변경</td>
      <td><code>mysql</code> CLI</td>
      <td>BE 개발자</td>
      <td></td>
    </tr>
    <tr>
      <td>7</td>
      <td>AI 서버 연동 확인</td>
      <td>Postman 등</td>
      <td>BE 개발자</td>
      <td>GCP 외부 API 호출</td>
    </tr>
  </tbody>
</table>

<h2 id="4">4. 배포 절차 체크리스트 ✅</h2>

<table>
  <thead>
    <tr>
      <th>항목</th>
      <th>체크</th>
      <th>비고</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>React 앱 빌드 완료</td><td>☐</td><td>npm run build</td></tr>
    <tr><td>S3 정적 파일 업로드</td><td>☐</td><td>aws s3 sync build/ s3://my-bucket</td></tr>
    <tr><td>Spring Boot JAR 빌드</td><td>☐</td><td>./gradlew bootJar</td></tr>
    <tr><td>EC2 인스턴스에 업로드</td><td>☐</td><td>scp 사용</td></tr>
    <tr><td>백엔드 서버 재시작</td><td>☐</td><td>다운타임 1~2분</td></tr>
    <tr><td>DB 스키마 수동 적용</td><td>☐</td><td>데이터 반영 확인</td></tr>
    <tr><td>ALB 정상 동작 확인</td><td>☐</td><td>브라우저 테스트</td></tr>
    <tr><td>GCP AI 서버 연동 테스트</td><td>☐</td><td>API 정상 응답 여부 확인</td></tr>
  </tbody>
</table>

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
