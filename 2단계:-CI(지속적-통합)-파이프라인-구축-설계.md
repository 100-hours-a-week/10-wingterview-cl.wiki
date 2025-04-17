<h2>✅ 2단계: CI(지속적 통합) 파이프라인 구축 설계</h2>

<h3>🔷 1. CI 도구 선택 및 필요성</h3>

<ul>
  <li><strong>선택 도구:</strong> Jenkins</li>
  <li><strong>선택 이유:</strong>
    <ul>
      <li>오픈소스로 자유로운 확장성과 유연한 설정 가능</li>
      <li>다양한 플러그인을 통해 사용자 맞춤 파이프라인 구성 가능</li>
      <li>GitHub와의 연동, AWS EC2와의 연동 용이</li>
      <li>사내 인프라 또는 클라우드 어디에서든 설치 및 운영 가능</li>
    </ul>
  </li>
  <li><strong>도입 필요성:</strong>
    <ul>
      <li>동시 작업 시 병합 충돌, 빌드 실패, 테스트 누락 등의 문제 발생 가능</li>
      <li>커밋 즉시 자동 빌드/테스트 수행 → 빠른 문제 감지</li>
      <li>정적 분석, 테스트 커버리지 확인 등을 통한 품질 관리 강화</li>
    </ul>
  </li>
</ul>

<h3>🔷 2. CI 파이프라인 설계</h3>

<h4>📌 파이프라인 개요</h4>

<table>
  <thead>
    <tr><th>단계</th><th>설명</th><th>도구</th></tr>
  </thead>
  <tbody>
    <tr><td>1. 트리거</td><td>GitHub의 <code>dev</code> 또는 <code>feature/*</code> 브랜치 푸시 시 시작</td><td>GitHub Webhook</td></tr>
    <tr><td>2. 빌드</td><td>Spring Boot 백엔드 컴파일 및 패키징</td><td>Gradle</td></tr>
    <tr><td>3. 정적 분석</td><td>코드 스타일 검사 및 품질 분석</td><td>Checkstyle, SonarQube</td></tr>
    <tr><td>4. 테스트</td><td>단위 테스트 및 커버리지 리포트 생성</td><td>JUnit, Jacoco</td></tr>
    <tr><td>5. 산출물 저장</td><td>.jar 및 리포트 저장</td><td>Jenkins Workspace, S3</td></tr>
    <tr><td>6. 알림</td><td>Slack 또는 Email 알림</td><td>Slack Plugin, Email Plugin</td></tr>
  </tbody>
</table>

<h4>🧩 브랜치 전략 연계</h4>
<ul>
  <li><code>feature/*</code> 브랜치 푸시 시: 정적 분석 + 단위 테스트</li>
  <li><code>dev</code> 브랜치 푸시 시: 전체 파이프라인 실행</li>
  <li><code>main</code> PR 생성 시: 전체 재검증 → 통과 후 병합</li>
</ul>

<h3>🔷 3. 파이프라인 구성 명세 (Jenkinsfile 요약)</h3>

<pre><code>pipeline {
    agent any

    environment {
        GRADLE_HOME = "/opt/gradle"
        SONAR_HOST = "http://sonarqube:9000"
    }

    tools {
        gradle 'Gradle-8'
    }

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/your-org/your-repo.git'
            }
        }
        stage('Build') {
            steps {
                sh './gradlew clean build'
            }
        }
        stage('Static Analysis') {
            steps {
                sh './gradlew checkstyleMain'
                sh './gradlew sonarqube -Dsonar.host.url=$SONAR_HOST'
            }
        }
        stage('Test') {
            steps {
                sh './gradlew test jacocoTestReport'
            }
        }
        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: '**/build/libs/*.jar', fingerprint: true
                publishHTML([reportDir: 'build/reports/tests/test', reportFiles: 'index.html', reportName: 'Test Report'])
            }
        }
    }

    post {
        success {
            mail to: 'team@example.com',
                 subject: "✅ CI Passed: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "Build passed successfully."
        }
        failure {
            slackSend(channel: '#ci-alerts', message: "❌ Build Failed: ${env.JOB_NAME} #${env.BUILD_NUMBER}")
        }
    }
}
</code></pre>

<h4>📍 주요 설정 요약</h4>
<ul>
  <li><strong>테스트 성공 기준:</strong> JUnit 전체 통과, 커버리지 80% 이상</li>
  <li><strong>정적 분석 기준:</strong> Checkstyle 경고 0건, SonarQube 오류 없음</li>
  <li><strong>산출물 경로:</strong> Jenkins 내부 또는 S3</li>
  <li><strong>CI 실행 조건:</strong> <code>dev</code>, <code>feature/*</code> 브랜치 푸시, PR 생성 시</li>
</ul>

<h3>🔷 4. CI 파이프라인 다이어그램 (텍스트 표현)</h3>

<pre><code>
[개발자 커밋]
      ↓
[GitHub Webhook]
      ↓
   [Jenkins]
 ┌──────────────┐
 │  Checkout    │
 └────┬─────────┘
      ↓
 ┌──────────────┐
 │    Build     │
 └────┬─────────┘
      ↓
 ┌──────────────┐
 │ Static Check │
 └────┬─────────┘
      ↓
 ┌──────────────┐
 │   Test Run   │
 └────┬─────────┘
      ↓
 ┌──────────────┐
 │   Archive    │
 └────┬─────────┘
      ↓
 ┌──────────────┐
 │   Notify     │
 └──────────────┘
</code></pre>

<h3>🔷 5. CI 도입 전후 기대 효과</h3>

<table>
  <thead>
    <tr><th>항목</th><th>도입 전</th><th>도입 후</th></tr>
  </thead>
  <tbody>
    <tr><td>빌드 소요 시간</td><td>수동 빌드 10~15분</td><td>자동화 5분 내외</td></tr>
    <tr><td>테스트 누락</td><td>수동 수행, 빈도 낮음</td><td>모든 커밋 시 자동 수행</td></tr>
    <tr><td>코드 품질 점검</td><td>불규칙</td><td>정기적 자동 점검</td></tr>
    <tr><td>커뮤니케이션</td><td>실패 시 수동 공유</td><td>Slack 실시간 공유</td></tr>
  </tbody>
</table>
