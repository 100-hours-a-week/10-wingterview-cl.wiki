<h2>3단계: CD(지속적 배포) 파이프라인 구축</h2>

<h3>📌 필요성 (Why)</h3>

<h4>✅ 평가자 관점</h4>
<p>
  이 단계에서는 CI 단계를 넘어 <strong>실제 운영 환경으로의 자동 배포</strong>를 통해 릴리즈 사이클을 가속화하는 방안을 평가합니다. 
  배포 자동화 과정에서 발생할 수 있는 <strong>위험 요소(배포 실패, 장애 전파)</strong>에 대비한 설계와 안정성을 얼마나 고려했는지를 중점적으로 봅니다.
</p>

<h4>✅ 실무 관점</h4>
<p>
  CD를 도입하면 코드 변경이 신속하게 사용자에게 전달되어 <strong>제품 출시 주기</strong>가 크게 단축됩니다. 
  팀은 왜 이제 지속적 배포가 서비스에 유의미한 가치를 제공하는지, 그리고 배포 전략을 선택한 이유를 실무 상황과 연계하여 설명합니다. 
  또한 배포 실패 시 <strong>자동 롤백</strong> 또는 <strong>신속한 수동 대응</strong> 방안을 마련해야 합니다.
</p>

<hr>

<h3>🎯 설계 과제</h3>

<h4>1. CD 적용 범위 및 방식 결정</h4>
<ul>
  <li><strong>적용 환경:</strong> CI에서 생성된 빌드 아티팩트를 <code>스테이징 환경</code>에 자동 배포하고, <code>운영 환경</code>은 관리자 승인 후 배포하는 <strong>Continuous Delivery</strong> 방식을 채택</li>
  <li><strong>배포 전략:</strong> <code>Blue-Green Deployment</code> 방식 선택
    <ul>
      <li>이전 버전과 신규 버전을 동시에 유지하여 <strong>무중단 배포</strong> 실현</li>
      <li>트래픽 전환 전 <strong>헬스 체크</strong> 수행</li>
      <li>문제 발생 시 <strong>즉시 이전 버전으로 롤백</strong> 가능</li>
    </ul>
  </li>
</ul>

<h4>2. CD 파이프라인 설계</h4>
<ul>
  <li><strong>1단계:</strong> Jenkins가 GitHub의 특정 브랜치(예: <code>main</code>)에 병합되면 CD 자동 트리거</li>
  <li><strong>2단계:</strong> 스테이징 서버에 SCP를 통해 빌드 산출물 전송 및 배포 스크립트 실행</li>
  <li><strong>3단계:</strong> 스테이징 헬스 체크 및 검증 후 운영 승인 요청 Slack 메시지 전송</li>
  <li><strong>4단계:</strong> 운영 배포 승인 시 Blue-Green 방식으로 신규 서버에 배포, 트래픽 전환</li>
  <li><strong>5단계:</strong> 배포 후 모니터링 (CloudWatch, Grafana, ELK 등), 문제 발생 시 롤백</li>
</ul>

<h4>3. 파이프라인 구성 명세</h4>
<ul>
  <li><strong>CD 트리거 조건:</strong> <code>main</code> 브랜치 Merge 또는 Release 태그 Push 시 자동 배포 시작</li>
  <li><strong>배포 방식:</strong> Jenkins에서 SCP로 EC2 대상 서버에 파일 전송 + <code>deploy.sh</code> 스크립트 원격 실행</li>
  <li><strong>Blue-Green 구성:</strong>
    <ul>
      <li><code>blue</code>: 현재 운영 중인 인스턴스</li>
      <li><code>green</code>: 신규 배포 대상 인스턴스 (AMI 또는 스냅샷 기반 생성)</li>
      <li>배포 완료 후 Route 53을 통해 트래픽을 <code>green</code>으로 전환</li>
    </ul>
  </li>
  <li><strong>롤백 방식:</strong> <code>헬스 체크 실패 시 Route 53을 기존 <code>blue</code>로 재전환</code> + 알림 전송</li>
  <li><strong>배포 검증:</strong> <code>/health</code> endpoint에 curl 요청, HTTP 200 응답 시 정상</li>
  <li><strong>보안 고려:</strong> GitHub Token, 서버 접속 Key, 환경변수 등을 Jenkins Credential Store로 관리</li>
</ul>

<hr>

<h3>🖼️ CD 파이프라인 흐름도</h3>

<p>아래는 CD 파이프라인의 흐름을 간단히 나타낸 예시입니다:</p>

<pre>
[GitHub Merge] 
     ↓
[Jenkins CD Trigger]
     ↓
[Staging EC2 - SCP 배포]
     ↓
[헬스 체크 및 Slack 알림]
     ↓ (승인)
[Production EC2 - Blue/Green 배포]
     ↓
[트래픽 전환 - Route 53]
     ↓
[모니터링 및 자동 롤백]
</pre>

<hr>

<h3>🛠 설정 및 스크립트 주요 예시</h3>

<h4><code>deploy.sh</code></h4>
<pre><code>#!/bin/bash

APP_DIR="/home/ec2-user/app"
JAR_NAME=$(ls $APP_DIR/build/libs/*.jar | tail -n 1)

echo "📦 배포 대상 JAR: $JAR_NAME"

echo "🛑 기존 애플리케이션 종료..."
pkill -f 'java -jar'

echo "🚀 신규 애플리케이션 시작..."
nohup java -jar $JAR_NAME > $APP_DIR/nohup.out 2>&1 &

echo "✅ 배포 완료"
</code></pre>

<h4>Slack 알림 (Jenkins Shell Script)</h4>
<pre><code>curl -X POST -H 'Content-type: application/json' \
--data '{"text":"[CD] 스테이징 배포 완료. 운영 배포를 승인해주세요."}' \
https://hooks.slack.com/services/XXXX/XXXX/XXXX
</code></pre>

<h4>헬스 체크</h4>
<pre><code>STATUS=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:8080/health)

if [ "$STATUS" -ne 200 ]; then
  echo "❌ 헬스 체크 실패. 롤백 실행."
  # 롤백 스크립트 실행
  exit 1
fi
</code></pre>

<hr>

<h3>📊 추가 자료</h3>
<ul>
  <li>✅ 릴리즈 승인 후 <strong>5분 이내 프로덕션 반영</strong> 실현</li>
  <li>✅ 배포 실패 시 <strong>즉시 자동 롤백</strong>으로 장애 전파 방지</li>
  <li>📈 평균 배포 성공률: 98%, 오류 수정 평균 시간(MTTR): 2분 이내</li>
</ul>
