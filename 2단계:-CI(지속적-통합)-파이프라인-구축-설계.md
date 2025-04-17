<h1>🚀 2단계: CI(지속적 통합) 파이프라인 구축 설계</h1>

<h2>1. CI 도구 선택 및 도입 배경</h2>
<p>
현재 팀 프로젝트는 GitHub 저장소를 사용하고 있으며, AWS EC2 인스턴스를 통해 서버를 운영하고 있습니다. 
이에 따라 다양한 환경에서 유연하게 커스터마이징할 수 있는 <strong>Jenkins</strong>를 CI 도구로 선택하였습니다.
</p>
<ul>
  <li><strong>Jenkins 선택 이유:</strong> 플러그인을 통한 유연한 확장성, 자율적인 서버 설치 및 관리 가능</li>
  <li><strong>도입 배경:</strong> 기존 Big Bang 방식 수작업 배포에서 코드 변경이 서버 반영까지 오래 걸렸고, 테스트 및 품질 검증 없이 배포되어 문제가 발생할 위험이 높았음</li>
  <li><strong>CI 도입 목표:</strong> 코드 통합 및 테스트 자동화를 통해 안정적인 개발/배포 사이클 확보</li>
</ul>

<h2>2. CI 파이프라인 설계</h2>
<p>아래는 Jenkins 기반 CI 파이프라인의 주요 단계입니다.</p>
<ol>
  <li><strong>코드 커밋 감지:</strong> GitHub 저장소의 <code>develop</code> 브랜치에 코드가 푸시되면 파이프라인 자동 실행</li>
  <li><strong>Build:</strong> Maven을 통해 Spring Boot 프로젝트 빌드</li>
  <li><strong>Test:</strong> JUnit 기반 단위 테스트 자동 실행</li>
  <li><strong>Static Code Analysis:</strong> SonarQube 연동을 통해 정적 분석 수행</li>
  <li><strong>Artifact 저장:</strong> 빌드 결과물(JAR)을 로컬 저장소 또는 S3에 저장</li>
  <li><strong>Slack 알림:</strong> 빌드 성공/실패 결과를 Slack 채널로 전송</li>
</ol>

<h2>3. CI 파이프라인 구성도</h2>
<p><strong>[CI 구성 흐름]</strong></p>
<pre>
개발자 ➝ GitHub (develop 브랜치 푸시)
        ➝ Jenkins Webhook Trigger
            ➝ Build (Maven)
            ➝ Test (JUnit)
            ➝ Code Analysis (SonarQube)
            ➝ Artifact 저장
            ➝ 결과 Slack 전송
</pre>

<h2>4. Jenkinsfile 주요 구조 및 설정</h2>
<pre><code>
pipeline {
    agent any

    environment {
        SONARQUBE = credentials('sonar-token')
    }

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/team-repo/project.git'
            }
        }

        stage('Build') {
            steps {
                sh './mvnw clean package'
            }
        }

        stage('Test') {
            steps {
                sh './mvnw test'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQubeServer') {
                    sh './mvnw sonar:sonar'
                }
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
    }

    post {
        success {
            slackSend(channel: '#ci-alerts', message: "✅ Build Success!")
        }
        failure {
            slackSend(channel: '#ci-alerts', message: "❌ Build Failed!")
        }
    }
}
</code></pre>

<h2>5. 브랜치 전략과 트리거 정책</h2>
<ul>
  <li><strong>develop 브랜치:</strong> 일반적인 기능 통합 시 자동 빌드 및 테스트</li>
  <li><strong>main 브랜치:</strong> 배포용 브랜치로, 별도 CD 파이프라인에 연계 예정</li>
  <li><strong>PR 생성 시:</strong> Jenkins 파이프라인을 통해 Merge 전 검증 자동 수행</li>
</ul>

<h2>6. 기대 효과</h2>
<ul>
  <li>테스트 자동화를 통해 사전 오류 검출률 향상</li>
  <li>빌드/테스트 자동화로 개발자 생산성 증가</li>
  <li>Slack 알림을 통한 팀 내 신속한 피드백</li>
</ul>

<h2>7. 향후 개선 계획</h2>
<ul>
  <li><strong>테스트 커버리지 목표 수립:</strong> 70% 이상 달성 계획</li>
  <li><strong>테스트 병렬화:</strong> 테스트 소요 시간 단축</li>
  <li><strong>도커 기반 빌드환경 컨테이너화:</strong> 파이프라인 일관성 확보</li>
</ul>
