<html>
<body>
<h2><strong>1. Git Flow</strong></h2>
<h3><strong>개요</strong></h3>
<p>Git Flow는 Vincent Driessen이 제안한 브랜칭 모델로, Git을 사용하는 팀에서 안정적이고 구조화된 소스 관리 방법론이다. Git Flow는 크게 다섯가지 브랜치를 사용하여 개발 단계를 명확히 구분합니다.</p>
<h3><strong>브랜치 구조</strong></h3>
<ul>
<li><strong>main 브랜치</strong>: 배포 가능한 안정적인 코드가 유지되는 브랜치.</li>
<li><strong>develop 브랜치</strong>: 새로운 기능 개발이 통합되는 브랜치.</li>
<li><strong>feature 브랜치</strong>: 특정 기능을 개발하기 위해 생성되는 임시 브랜치.</li>
<li><strong>release 브랜치</strong>: 릴리스 준비를 위한 브랜치. 버그 수정 및 QA가 주로 진행됨.</li>
<li><strong>hotfix 브랜치</strong>: 긴급한 버그 수정을 위해 main 브랜치에서 분기하여 사용.</li>
</ul>
<h3><strong>프로세스</strong></h3>
<ol>
<li><strong>feature 브랜치 생성</strong>: 개발자는 develop 브랜치에서 feature 브랜치를 생성해 기능을 개발.</li>
<li><strong>feature 브랜치 병합</strong>: 기능 개발이 완료되면 develop 브랜치로 병합(Merge).</li>
<li><strong>release 브랜치 생성</strong>: 릴리스 준비가 완료되면 develop 브랜치에서 release 브랜치를 생성.</li>
<li><strong>릴리스 완료</strong>: release 브랜치를 main 브랜치에 병합하고 태그(Tag)를 추가.</li>
<li><strong>핫픽스</strong>: main 브랜치에서 문제가 생기면 hotfix 브랜치를 생성하여 수정 후 다시 main과 develop에 병합.</li>
</ol>
<hr>
<h3><strong>장점</strong></h3>
<ol>
<li><strong>명확한 단계 구분</strong>: 브랜치가 역할에 따라 구분되어 있어 개발, 테스트, 배포 프로세스가 명확.</li>
<li><strong>안정성</strong>: 배포 가능한 코드(main), 개발 코드(develop)가 분리되어 안정적인 소스 관리 가능.</li>
<li><strong>버전 관리 용이</strong>: 릴리스 태그와 브랜치 구조로 인해 특정 버전으로 되돌리기 쉽다.</li>
<li><strong>대규모 팀에 적합</strong>: 여러 기능(feature)을 병렬로 개발하기에 적합.</li>
</ol>
<h3><strong>단점</strong></h3>
<ol>
<li><strong>복잡성</strong>: 브랜치가 많아지고 병합 과정이 많아져 관리가 어려울 수 있음.</li>
<li><strong>병합 충돌</strong>: 긴 feature 개발 기간으로 인해 병합 충돌이 자주 발생할 수 있음.</li>
<li><strong>배포 지연</strong>: 기능 개발과 배포 주기가 길어지는 경우가 많아, 빠른 배포가 어려움.</li>
<li><strong>작은 팀에 부적합</strong>: 소규모 팀에서는 과도한 브랜치 관리가 부담으로 작용.</li>
</ol>
<hr>
<h2><strong>2. Trunk-Based Development (TBD)</strong></h2>
<h3><strong>개요</strong></h3>
<p>Trunk-Based Development는 모든 개발자가 <strong>단일 브랜치(main 또는 trunk)</strong>에서 작업하는 방식이다. 별도의 긴-lived 브랜치를 만들지 않고, 짧은-lived 브랜치나 바로 trunk에 커밋하는 방식으로, 지속적인 통합(Continuous Integration, CI)을 강조한다.</p>
<h3><strong>프로세스</strong></h3>
<ol>
<li><strong>작업 브랜치 생성(선택적)</strong>: 짧은-lived 브랜치를 생성해 작업 후 바로 trunk에 병합.</li>
<li><strong>직접 커밋</strong>: 모든 팀원이 trunk(main)에 자주 커밋하여 코드를 통합.</li>
<li><strong>CI/CD 통합</strong>: 지속적인 통합/배포 파이프라인을 통해 trunk 브랜치의 품질을 유지.</li>
</ol>
<hr>
<h3><strong>장점</strong></h3>
<ol>
<li><strong>빠른 배포</strong>: 개발과 배포 주기가 짧아, 새로운 기능을 빠르게 릴리스 가능.</li>
<li><strong>간단한 브랜치 관리</strong>: main/trunk 브랜치만 사용하므로 브랜치 관리가 매우 간단.</li>
<li><strong>지속적인 통합</strong>: 팀원 간 코드 동기화가 잘 이루어져 병합 충돌이 적음.</li>
<li><strong>자동화된 테스트</strong>: 짧은 주기의 병합으로 CI/CD 파이프라인 활용이 극대화됨.</li>
<li><strong>애자일 개발에 적합</strong>: 빠른 피드백 루프를 통해 애자일 방식에 최적화.</li>
</ol>
<h3><strong>단점</strong></h3>
<ol>
<li><strong>작업 충돌 가능성</strong>: 여러 개발자가 동일한 브랜치에서 작업하므로 코드 충돌 가능성이 높음.</li>
<li><strong>테스트 의존성</strong>: 자동화된 테스트와 CI/CD 파이프라인이 필수적이며, 미비할 경우 품질 저하 가능.</li>
<li><strong>대규모 팀에서는 도전적</strong>: 많은 개발자가 trunk에 동시에 커밋하면 혼란이 발생할 수 있음.</li>
<li><strong>기능 플래그 필요</strong>: 완성되지 않은 기능을 trunk에 병합하려면 기능 플래그를 사용해야 하며, 이를 적절히 관리해야 함.</li>
</ol>
<hr>
<h2>Git Flow vs Trunk-Based Development 비교</h2>

항목 | Git Flow | Trunk-Based Development
-- | -- | --
브랜치 구조 | 복잡 (여러 브랜치 사용) | 단순 (trunk와 짧은-lived 브랜치)
배포 주기 | 느림 | 빠름
코드 품질 관리 | 명확한 단계 구분 | CI/CD에 의존
적합한 팀 규모 | 대규모 팀 | 소규모 팀/애자일 환경
병합 충돌 | 병합 충돌 빈번 | 병합 충돌 감소
자동화 필요성 | 낮음 | 높음

</body>
</html># 