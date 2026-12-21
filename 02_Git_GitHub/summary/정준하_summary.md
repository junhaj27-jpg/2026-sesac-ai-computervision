## Git·GitHub 기초 및 버전 관리 요약


이번 교육의 핵심은 Git을 활용한 코드 버전 관리, GitHub를 활용한 원격 저장소 관리 및 개발 포트폴리오 구축입니다. 실습에 필요한 개념과 명령어 위주로 정리했습니다.
# 1. Git과 GitHub의 이해
버전 관리(Version Control)
파일의 변경 이력을 시점별로 기록하고, 필요할 때 이전 상태로 되돌릴 수 있도록 관리하는 방법입니다.
구분	Git	GitHub
정의	버전 관리 프로그램	원격 저장소 서비스
실행 환경	로컬 컴퓨터	웹
인터넷	없어도 사용 가능	원격 작업 시 필요
주요 기능	변경 기록, 비교, 복구	백업, 공유, 협업
개발 목적	소스코드 관리	협업 및 포트폴리오
AI 개발자에게 필요한 이유
- AI 모델 및 코드의 실험 이력 관리
- 오픈소스 프로젝트 활용
- 팀 프로젝트 협업
- AI가 생성한 코드의 변경 사항 추적 및 복구
- 취업용 개발 포트폴리오 구축

# 2. 개발 환경 설정
필수 개발 도구는 Git, GitHub, VS Code이며, Windows에서는 Git Bash 사용을 권장합니다.
Git 초기 설정
git --version

git config --global user.name "사용자이름"
git config --global user.email "이메일"
git config --global init.defaultBranch main
git config --global pull.rebase false

git config --global --list


### 터미널 기본 명령어
## 명령어	기능
pwd	현재 경로 확인
ls	파일 및 폴더 확인
ls -a	숨김 파일 포함 확인
cd 폴더명	폴더 이동
cd ..	상위 폴더 이동
cd ~	홈 디렉터리 이동
mkdir 폴더명	폴더 생성
clear	터미널 화면 정리
code .	현재 폴더를 VS Code로 열기

# 3. Git의 3가지 영역 ★
Git에서 가장 중요한 개념입니다.
파일 상태
상태	의미	VS Code 표시
Untracked	아직 추적하지 않는 파일	U
Modified	수정된 파일	M
Staged	커밋 준비 완료	스테이징 목록
Unmodified	변경 사항 없음	없음
Deleted	삭제된 추적 파일	D

# 4. Git 핵심 명령어
명령어	기능
git init	Git 저장소 생성
git status	현재 상태 확인
git add 파일명	특정 파일 스테이징
git add .	전체 변경 사항 스테이징
"git commit -m ""메시지"""	버전 기록
git log	커밋 이력 확인
git log --oneline	커밋 이력 간략히 확인
git diff	스테이징하지 않은 변경 사항 비교
git diff 해시1 해시2	두 커밋 비교
기본 실습
mkdir git-practice
cd git-practice

git init


VS Code에서 about-me.md 파일을 작성한 후 다음 명령어를 실행합니다.
git status
git add about-me.md
git commit -m "docs: 자기소개 작성"
git log --oneline


커밋에는 파일의 스냅샷, 작성자, 작성 시간, 메시지, 이전 커밋 정보, 고유 해시값이 포함됩니다.

# 5. 커밋 메시지 작성 규칙
유형	의미	예시
feat	새로운 기능	feat: 로그인 기능 추가
fix	오류 수정	fix: 로그인 오류 수정
docs	문서 수정	docs: README 작성
style	코드 서식 변경	style: 들여쓰기 정리
refactor	코드 구조 개선	refactor: 중복 코드 제거
test	테스트 코드	test: API 테스트 추가
chore	환경 및 설정	chore: 개발 환경 설정
좋은 커밋의 기준: 하나의 의미 있는 변경마다 커밋하고, 변경 내용을 구체적으로 50자 이내로 작성하는 것을 권장합니다.

# 6. Git 되돌리기
명령어	기능
git restore 파일명	스테이징하지 않은 파일 수정 취소
git restore .	스테이징하지 않은 수정 취소
git restore --staged .	add 취소
"git commit --amend -m ""메시지"""	마지막 커밋 메시지 수정
git reset --soft HEAD~1	커밋 취소, 스테이징 유지
git reset HEAD~1	커밋 및 스테이징 취소, 수정 내용 유지
git reset --hard HEAD~1	커밋 및 추적 파일의 변경 내용 삭제
git revert 커밋번호	특정 커밋을 취소하는 새 커밋 생성
주의: git reset --hard는 작업 내용이 손실될 수 있으므로 신중하게 사용해야 합니다.

# 7. .gitignore 파일
Git의 추적 대상에서 특정 파일이나 폴더를 제외하기 위한 설정 파일입니다.

# 환경변수 및 비밀정보
.env
*.env
private-memo.txt

# 데이터
data/

# Python 환경 (추가 활용 예시)
__pycache__/
.venv/


특히 의료 AI 프로젝트에서는 환자 데이터, 개인정보, API Key, 대용량 데이터셋 등을 관리할 때 중요합니다.

이미 Git이 추적하고 있는 파일은 .gitignore에 추가하는 것만으로 추적이 해제되지 않는다는 점에 주의해야 합니다.

# 8. GitHub 원격 저장소 관리
로컬 저장소와 원격 저장소 간의 커밋 전달 과정 (교재 58페이지)
명령어	기능
git remote add origin 주소	원격 저장소 연결
git remote -v	연결된 저장소 확인
git push origin main	로컬 커밋 업로드
git clone 주소	원격 저장소 복제
git fetch origin main	원격 변경 이력 가져오기
git pull origin main	원격 변경 이력 가져오기 및 반영
신규 프로젝트 GitHub 업로드
GitHub에서 빈 저장소를 생성한 후 실행합니다.
git init
git add .
git commit -m "feat: 프로젝트 초기 구성"

git remote add origin 저장소주소
git push origin main


기존 프로젝트 가져오기
git clone 저장소주소
cd 프로젝트명


clone을 사용하면 .git 및 원격 저장소 연결 정보도 함께 생성되므로 git init을 다시 실행할 필요가 없습니다.
9. 실제 개발 작업 순서
1. 최신 코드 가져오기 — git pull
2. 코드 작성 및 수정 — VS Code
3. 변경 사항 확인 — git status, git diff
4. 스테이징 — git add .
5. 버전 기록 — git commit
6. 최신 원격 변경 사항 반영 — git pull
7. GitHub 업로드 — git push

10. 오늘의 학습 체크리스트
학습 진도
0/10 완료

[ ] Git 설치 및 초기 설정
[ ] 터미널 기본 명령어 이해
[ ] Git의 3가지 영역 이해
[ ] add, commit, status 사용
[ ] log, diff 사용
[ ] restore, reset, revert 차이 이해
[ ] .gitignore 작성
[ ] GitHub 원격 저장소 연결
[ ] push, pull, clone, fetch 이해
[ ] README 및 Growth Log 작성

최종 핵심 요약
git pull
git status
git add .
git commit -m "변경 내용"
git push


위 5가지 명령어는 일상적인 개발 과정에서 가장 자주 사용하는 명령어입니다.

이번 교육은 개인 저장소 관리 및 GitHub 활용 기초가 중심입니다. Branch, Merge, Pull Request, 코드 리뷰, 충돌 해결 등은 이후 협업 및 심화 과정에서 다루는 내용입니다