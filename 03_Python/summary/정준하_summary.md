
이번 강의는 Python의 기본 개념, 개발 환경, 출력 함수, 변수, 코드 작성 규칙을 중심으로 진행되며, 향후 의료 AI 및 Computer Vision 개발에 필요한 기초 문법을 학습하는 과정입니다.
# 1. Python이란?
## 1.1 프로그래밍의 개념
프로그래밍이란 컴퓨터가 수행할 작업을 순서대로 작성하는 것입니다.
용어	의미
프로그램	컴퓨터가 수행할 명령어의 집합
프로그래머	프로그램을 작성하는 사람
프로그래밍 언어	컴퓨터에 명령을 전달하기 위한 언어
문법(Syntax)	프로그래밍 언어의 작성 규칙
Python은 1991년 귀도 반 로섬이 개발했으며, 2008년 Python 3가 출시되었습니다.
## 1.2 Python의 특징
- 직관적이고 간결한 문법
- 인터프리터 기반 실행 방식
- 풍부한 라이브러리 생태계
- 방대한 개발자 커뮤니티
- 빠른 개발 및 프로토타이핑
- 다양한 산업 분야와의 호환성
- 오픈소스 기반의 기술 발전
## 1.3 인터프리터와 컴파일러
구분	인터프리터	컴파일러
실행 방식	실행하면서 코드를 해석	사전에 코드를 번역하여 실행
장점	수정 및 실험이 편리	실행 속도가 빠른 편
대표 언어	Python, R, JavaScript	C, C++, Rust
활용	데이터 분석, AI 실험	시스템, 고성능 프로그램
강의에서는 입문자를 위해 두 실행 방식을 단순화하여 비교합니다. 20261222_Python Day 1 · Python과 첫만남.pdf

# 2. Python과 의료 AI
## 2.1 주요 라이브러리
라이브러리	주요 기능
NumPy	수치 연산 및 배열 처리
Pandas	데이터 전처리 및 표 데이터 분석
Matplotlib	그래프 및 이미지 시각화
OpenCV	이미지 처리 및 Computer Vision
Scikit-learn	머신러닝 모델 개발
PyTorch	딥러닝 모델 개발
## 2.2 의료 분야 활용 사례
분야	활용 사례
의료 영상 분석	MRI 종양 영역 표시, CT 폐결절 분할
임상 데이터 분석	질병 위험 예측, 혈당 변화 추적
의약품 분석	약물 상호작용 및 부작용 분석
의료정보시스템	EMR 데이터 추출, 의료 문서 요약
진단검사	검사 결과 분석, 정도관리(QC)
재활 및 동작 분석	관절 좌표 추출, 보행 분석
건강 모니터링	혈압·혈당 이상 징후 탐지
## 2.3 의료 AI 개발 흐름
데이터 수집
MRI, CT, X-ray, 생체신호, 임상 데이터
데이터 처리
NumPy · Pandas · OpenCV
AI 모델 학습
Scikit-learn · PyTorch
예측 및 결과 시각화
질병 분류 · 영역 분할 · 위험 예측
의료 분야 문제 해결
강의 9~12페이지에서는 Python 라이브러리와 의료 AI 활용 사례를 설명합니다. 20261222_Python Day 1 · Python과 첫만남.pdf

# 3. Python 개발 환경
3.1 IDE(통합 개발 환경)
코드 작성, 실행, 디버깅 등의 기능을 제공하는 개발 환경입니다.
개발 도구	실행 환경	주요 용도
VS Code	로컬 PC	프로그램 개발
PyCharm	로컬 PC	Python 프로젝트 개발
Google Colab	클라우드	AI 및 딥러닝 실습
Kaggle Notebook	클라우드	데이터 분석 및 AI 대회
## 3.2 Python 파일 확장자
구분	.py	.ipynb
파일 종류	Python Script	Jupyter Notebook
실행 방식	파일 단위	셀 단위
실행 결과	터미널 출력	셀 아래 출력
주요 목적	서비스 개발 및 배포	실험 및 데이터 분석
대표 도구	VS Code	Colab, Jupyter
Git 버전 관리	상대적으로 편리	상대적으로 불편
일반적인 AI 개발 과정은 .ipynb에서 모델을 실험하고, 검증된 코드를 .py로 정리하는 방식입니다.
## 3.3 Google Colab 사용법
기능	사용 방법
접속	Google Colab
코드 실행	Shift + Enter
코드 셀 추가	+ 코드
설명 셀 추가	+ 텍스트
GPU 사용	런타임 → 런타임 유형 변경 → GPU
전체 실행	런타임 → 모두 실행
VS Code에 Google Colab 확장 프로그램을 설치하면 로컬에서 코드를 편집하고 Colab 서버에서 실행할 수도 있습니다. 20261222_Python Day 1 · Python과 첫만남.pdf

# 4. Python 기본 문법
## 4.1 출력 함수 print()
괄호 안의 값을 화면에 출력하는 함수입니다.
print("Hello, World!")print(2026)print(36.5)print("환자 체온:", 36.5, "도")
실행 결과
Hello, World!
2026
36.5
환자 체온: 36.5 도
문자열은 따옴표로 감싸고, 숫자는 따옴표 없이 작성합니다.
4.2 기본 산술 연산
연산자	의미	예시	결과
+	덧셈	3 + 5	8
-	뺄셈	10 - 4	6
*	곱셈	2 * 3	6
/	나눗셈	10 / 4	2.5
## 4.3 sep와 end
옵션	의미	기본값
sep	출력 값 사이의 구분 문자	공백
end	출력 마지막에 추가할 문자	\n
print("2026", "12", "22", sep="-")print("체온 측정 중", end="")print("... 완료")
실행 결과
2026-12-22
체온 측정 중... 완료
## 4.4 이스케이프 문자
문자	기능
\n	줄바꿈
\t	탭 간격
\\	역슬래시 출력
"\"""	큰따옴표 출력
\'	작은따옴표 출력
print("이름\t나이\t진단")print("김철수\t45\t폐렴")
## 4.5 주석(Comment)
코드의 목적이나 기능을 설명하는 메모이며 실행되지 않습니다.
# 환자의 체온을 저장합니다.temperature = 36.5print(temperature)  # 체온 출력
20261222_Python Day 1 · Python과 첫만남.pdf
# 5. 코드 작성 규칙과 PEP 8
PEP 8은 Python 코드의 가독성과 일관성을 높이기 위한 공식 스타일 가이드입니다.
항목	권장 규칙
들여쓰기	공백 4칸
연산자	양쪽에 공백 사용
쉼표	뒤에 공백 사용
괄호	안쪽에 불필요한 공백 금지
코드 길이	한 줄 79자 이내
주석	# 뒤에 공백 한 칸
인라인 주석	코드와 공백 두 칸 이상
# 비권장bmi=weight/(height*height)# 권장bmi = weight / (height * height)
문법 규칙은 위반하면 오류가 발생할 수 있지만, PEP 8은 가독성을 위한 권장 규칙입니다.

공식 문서: PEP 8 Style Guide
# 6. Python 오류(Error)
오류	의미	주요 원인
SyntaxError	문법 오류	괄호, 따옴표 누락
NameError	이름 정의 오류	변수 미선언, 오타
IndentationError	들여쓰기 오류	잘못된 공백
오류 해결 순서
1. 에러 메시지의 마지막 줄 확인
2. 오류 종류 확인
3. 오류 발생 줄 번호 확인
4. 오류 위치 및 원인 확인
5. 코드 수정 후 재실행
# SyntaxErrorprint("Hello)# NameErrorprint(blood_pressure)# IndentationErrorprint("첫 번째 줄")    print("두 번째 줄")
20261222_Python Day 1 · Python과 첫만남.pdf
# 7. 변수(Variable)
## 7.1 변수의 개념
변수란 특정 값을 저장하고 해당 값을 이름으로 참조하기 위한 것입니다.
patient_name = "김철수"age = 45temperature = 36.8
patient_name김철수
문자열
age45
정수
temperature36.8
실수
## 7.2 기본 자료형
자료형	의미	예시
str	문자열	"""김철수"""
int	정수	45
float	실수	36.8
## 7.3 변수의 재할당
변수에 새로운 값을 할당하면 해당 변수는 새로운 값을 참조합니다.
heart_rate = 72heart_rate = 120print(heart_rate)
heart_rate72
기존 값
재할당
heart_rate120
새로운 값
## 7.4 할당 연산자 =
Python에서 =는 수학적 등호가 아니라 값을 할당하는 연산자입니다.
age = 45age = age + 1print(age)  # 46
오른쪽 값을 먼저 계산하고 왼쪽 변수에 할당합니다.
## 7.5 변수 이름 작성 규칙
올바른 변수	잘못된 변수	이유
patient_1	patient-1	하이픈 사용 불가
patient2	2patient	숫자로 시작 불가
blood_pressure	blood pressure	공백 사용 불가
class_name	class	예약어 사용 불가
대소문자를 구분하므로 Age와 age는 서로 다른 변수입니다. 한글 변수명도 사용할 수 있지만 영어 변수명을 권장합니다.
## 7.6 네이밍 컨벤션(Naming Convention)
대상	표기법	예시
변수	snake_case	heart_rate
함수	snake_case	calculate_bmi()
상수	UPPER_SNAKE_CASE	MAX_TEMPERATURE
클래스	PascalCase	PatientRecord
기타 표기법	camelCase	patientRecord
Python에서는 변수와 함수에 snake_case를 주로 사용합니다.
## 7.7 다중 할당
# 여러 변수에 각각 값 할당systolic_bp, diastolic_bp = 120, 80# 여러 변수에 동일한 값 할당count_normal = count_abnormal = 0# 의료 영상 크기 설정height, width, channels = 512, 512, 3
## 7.8 변수 값 교환(Swap)
sample_a = "혈액"sample_b = "소변"sample_a, sample_b = sample_b, sample_aprint(sample_a)  # 소변print(sample_b)  # 혈액
20261222_Python Day 1 · Python과 첫만남.pdf
# 8. 의료 데이터 활용 실습 — BMI 계산
강의의 BMI 계산 예제를 바탕으로 출력 문법까지 적용한 실습입니다.
Python BMI 계산기
체중 (kg)
신장 (cm)
계산 결과22.86 kg/m²
Python 복사
weight_kg = 70
height_m = 1.75

bmi = weight_kg / (height_m * height_m)

print("BMI:", bmi)
BMI 계산 공식
\[
BMI=\frac{체중(kg)}{신장(m)^2}
\]
# 9. 핵심 내용 복습 체크리스트
학습 진도

0/10 (0%)
[ ] Python의 특징과 인터프리터 개념
[ ] 주요 의료 AI 라이브러리
[ ] IDE 및 .py / .ipynb 차이
[ ] print(), sep, end 사용법
[ ] 이스케이프 문자와 주석
[ ] PEP 8 코드 작성 규칙
[ ] SyntaxError, NameError, IndentationError
[ ] 변수 선언 및 재할당
[ ] 네이밍 컨벤션
[ ] 다중 할당 및 변수 값 교환
# 10. 최종 학습 요약
핵심 개념	기억해야 할 내용
Python	AI 및 데이터 분석에 활용되는 언어
print()	화면에 값 출력
sep	출력 값 사이 구분자
end	출력 종료 문자
#	주석
=	값 할당
Variable	값에 붙이는 이름
PEP 8	코드 스타일 가이드
snake_case	변수 및 함수 이름 작성 방식
Debugging	오류 원인을 찾아 수정하는 과정
오늘의 핵심: Python의 실행 환경을 이해하고, 기본 문법과 변수를 활용하여 데이터를 저장·계산·출력할 수 있는 능력을 갖추는 것입니다.

첨부된 40페이지 강의 자료를 기준으로 중복 설명을 압축했으며, BMI 계산기는 복습을 위해 추가로 구성했습니다.