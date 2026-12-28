Python Day 4 · Python 조건문 요약
이번 강의는 **불리언 자료형, 객체 복사, 비교·논리 연산자, 조건문(if)**을 중심으로 의료 데이터 처리 및 Computer Vision에 활용하는 방법을 학습합니다.
# 1. 불리언(Boolean)
참과 거짓을 나타내는 자료형입니다.
is_admin = True
has_fever = False

print(type(is_admin))  # bool
- True : 참, 숫자로 계산하면 1
- False : 거짓, 숫자로 계산하면 0
- 첫 글자는 반드시 대문자로 작성합니다.
비교 연산자
연산자	의미	예시	결과
==	같다	10 == 10	True
!=	다르다	10 != 5	True
>	초과	10 > 5	True
<	미만	10 < 5	False
>=	이상	10 >= 10	True
<=	이하	10 <= 5	False
temp = 38.2
has_fever = temp >= 38.0

print(has_fever)  # True
범위 비교도 한 번에 가능합니다.
hb = 13.5
print(12.0 <= hb <= 16.0)  # True
논리 연산자
A	B	and	or
True	True	True	True
True	False	False	True
False	True	False	True
False	False	False	False
not은 참과 거짓을 반대로 변경합니다.
temp = 38.5
age = 70

print(temp >= 38 and age > 65)  # True
print(temp > 39 or age > 65)    # True
print(not temp >= 38)           # False
조건을 만족하는 개수 계산
temp = 38.5
age = 70
hb = 13.5

count = (temp >= 38) + (age > 65) + (hb < 12)

print(count)  # 2
비교 연산 결과를 숫자처럼 더하여 만족한 조건의 개수를 구할 수 있습니다. Python Day 4 · Python 조건문.pdf

# 2. Truthy와 Falsy
자료형의 값을 참 또는 거짓으로 판단하는 개념입니다.
값	bool() 결과
0, 0.0	False
""""""	False
[], (), {}, set()	False
None	False
1, -1	True
"""abc"""	True
[0]	True
symptoms = ["기침", "발열"]

if symptoms:
    print("증상 있음")
리스트가 비어 있지 않으므로 실행됩니다.
# 3. Python 자료형 총정리
자료형	예시	변경 가능	의료·AI 활용
int	30	X	나이, 맥박
float	36.8	X	체온, 예측 확률
str	"""MRI"""	X	진단명, 파일명
list	[1, 2]	O	검사 기록, 픽셀
tuple	(512, 512)	X	영상 크기, 좌표
dict	"{""age"": 30}"	O	환자 정보
set	{1, 2}	O	중복 없는 증상 목록
bool	True	X	조건 만족 여부
# 4. 객체 복사와 참조
일반 대입 — 참조
original = ["A", "B", "C"]
backup = original

backup.append("D")

print(original)
# ['A', 'B', 'C', 'D']
두 변수가 같은 객체를 참조하므로 원본도 변경됩니다.
얕은 복사(Shallow Copy)
original = ["A", "B", "C"]
backup = original.copy()

backup.append("D")

print(original)  # ['A', 'B', 'C']
print(backup)    # ['A', 'B', 'C', 'D']
깊은 복사(Deep Copy)
import copy

original = [[1, 2], [3, 4]]
backup = copy.deepcopy(original)

backup[0][0] = 100

print(original)  # [[1, 2], [3, 4]]
교재 12~16페이지의 객체 참조 및 복사 구조
방식	외부 객체 복사	내부 가변 객체 복사
b = a	X	X
a.copy()	O	X
copy.deepcopy(a)	O	O
Computer Vision에서는 원본 영상이 변경되지 않도록 복사본을 만들어 전처리하는 것이 중요합니다. Python Day 4 · Python 조건문.pdf

# 5. Python 제어문
제어문	기능
if	조건에 따라 실행
while	조건이 참인 동안 반복
for	데이터를 하나씩 꺼내며 반복
이번 강의에서는 if를 중점적으로 학습합니다.
# 6. 조건문(if)
기본 if문
temp = 38.4

if temp >= 38.0:
    print("발열")

print("측정 완료")
조건이 참일 때만 들여쓰기된 코드가 실행됩니다.
if-else
두 가지 결과 중 하나를 선택합니다.
temp = 36.5

if temp >= 38.0:
    message = "발열"
else:
    message = "정상"

print(message)
기본값을 활용한 if문
temp = 38.4
message = "정상"

if temp >= 38.0:
    message = "발열"

print(message)
기본값을 먼저 지정하면 else 없이도 같은 결과를 만들 수 있습니다.
if-elif-else
여러 조건 중 하나를 선택합니다.
glucose = 110

if glucose >= 126:
    result = "당뇨병 의심"
elif glucose >= 100:
    result = "공복혈당장애"
else:
    result = "정상"

print(result)
교재 31페이지 예시: 처음 참인 조건에서 실행을 마칩니다.
핵심: elif는 위에서부터 검사하며 처음 참인 조건 하나만 실행합니다. Python Day 4 · Python 조건문.pdf

# 7. 독립 if와 if-elif의 차이
독립 if
score = 95

if score >= 90:
    print("A")
if score >= 80:
    print("B")
if score >= 70:
    print("C")
출력 결과
A
B
C
if-elif
score = 95

if score >= 90:
    print("A")
elif score >= 80:
    print("B")
elif score >= 70:
    print("C")
출력 결과
A
독립 if는 모든 조건을 검사하지만, if-elif는 하나의 결과만 선택합니다.
8. 중첩 조건문
조건문 안에 다른 조건문을 작성하는 방식입니다.
temp = 38.5
age_months = 2

if temp >= 38.0:
    if age_months < 3:
        print("응급 평가")
and를 사용하여 간결하게 작성할 수 있습니다.
if temp >= 38.0 and age_months < 3:
    print("응급 평가")
단, 다른 경우도 처리해야 한다면 elif, else를 추가해야 합니다.
9. in, not in 연산자
데이터가 목록에 포함되어 있는지 확인합니다.
red_flags = ["흉통", "호흡곤란", "의식저하"]
complaint = "흉통"

if complaint in red_flags:
    print("긴급")
else:
    print("일반")
measured_items = ["체온", "혈압"]

if "맥박" not in measured_items:
    print("맥박 측정 필요")
# 10. 조건부 표현식(삼항 연산자)
간단한 if-else를 한 줄로 작성합니다.
값1 if 조건 else 값2
temp = 38.2

status = "발열" if temp >= 38.0 else "정상"

print(status)  # 발열
# 11. AI 예측과 Threshold(임계값)
AI 모델이 출력한 확률을 기준값에 따라 분류하는 방식입니다.
pneumonia_prob = 0.42
threshold = 0.5

result = "폐렴 의심" if pneumonia_prob >= threshold else "정상"

print(result)
AI 임계값 실습
교재 41페이지 예제 기반 시뮬레이션AI 예측 확률42%
설정한 임계값50%
분류 결과
정상
임계값을 움직여 분류 결과의 변화를 확인해 보세요.
임계값	예측 확률	분류 결과
0.5	0.42	정상
0.4	0.42	폐렴 의심
임계값을 낮추면 양성으로 분류되는 사례가 증가합니다. 의료 AI에서는 민감도(Sensitivity)와 특이도(Specificity)에 영향을 주는 중요한 개념입니다.

※ 교재의 의료 판정 코드는 조건문 학습용 예제이며 실제 임상 진단 기준 전체를 구현한 것은 아닙니다.
# 12. 자주 발생하는 오류
잘못된 코드	올바른 코드	원인
if a = 10:	if a == 10:	대입과 비교 혼동
if a > 10	if a > 10:	콜론 누락
else a > 10:	else:	else에 조건 사용
true	True	대소문자 오류
if a == 1 or 2:	if a in [1, 2]:	논리 연산 오류
들여쓰기는 스페이스 4칸을 표준으로 사용합니다.
# 13. MRI 프로젝트 응용
교재에서 학습한 내용을 기존 MRI 프로젝트에 적용하면 다음과 같습니다. 아래는 교재 외 추가 응용 예제입니다.
학습 내용	MRI 프로젝트 활용
bool	영상 로딩 성공 여부
if-else	DICOM 파일 유효성 검사
if-elif	병변 부피 변화 분류
and, or	복합 검사 조건
in, not in	DICOM 메타데이터 확인
.copy()	원본 MRI 영상 보존
threshold	AI 세그멘테이션 결과 분류
previous_volume = 120
current_volume = 100

change_rate = (
    (current_volume - previous_volume)
    / previous_volume
) * 100

if change_rate > 0:
    result = "부피 증가"
elif change_rate < 0:
    result = "부피 감소"
else:
    result = "변화 없음"

print(f"변화율: {change_rate:.2f}%")
print(result)
실행 결과:
변화율: -16.67%
부피 감소
# 14. 핵심 암기 사항
- [ ] True, False와 불리언 자료형
- [ ] 비교 연산자 6종
- [ ] 논리 연산자 and, or, not
- [ ] Truthy와 Falsy
- [ ] 참조, 얕은 복사, 깊은 복사
- [ ] if, elif, else의 실행 순서
- [ ] 독립 조건문과 중첩 조건문
- [ ] in, not in
- [ ] 한 줄 조건문
- [ ] AI 임계값(Threshold)
Day 4 핵심: 데이터를 비교하고 조건에 따라 실행할 코드를 결정하는 방법을 학습했습니다. 이는 의료 데이터 분류, 영상 전처리, AI 모델 예측 결과 처리의 기초가 됩니다.