Python Day 5 · Python 반복문 핵심 정리
# 1. 반복문(Loop)
동일한 작업을 여러 번 수행할 때 사용하는 제어문입니다. 의료 데이터 처리, 환자 정보 조회, 영상 데이터 분석 등에 활용됩니다.
구분	while문	for문
반복 기준	조건	반복 가능한 객체
사용 목적	특정 조건까지 반복	데이터를 순서대로 처리
변수 증가	직접 설정	자동으로 다음 요소 선택
주요 활용	입력값 검증	리스트, 영상 데이터 처리
무한 루프	주의 필요	유한한 리스트에서는 발생하지 않음
# 2. while문
조건이 참(True)인 동안 반복하고, 거짓(False)이 되면 종료합니다.
count = 1

while count <= 3:
    print(count)
    count += 1
실행 결과: 1, 2, 3

while문의 3요소
- 시작값: count = 1
- 반복 조건: count <= 3
- 변수 변화: count += 1
변수 변화가 없으면 무한 루프가 발생할 수 있습니다.
# 3. 반복문 제어
명령어	기능
break	반복문 즉시 종료
continue	현재 반복을 건너뛰고 다음 반복 실행
while True	종료 조건을 직접 설정하는 무한 반복
for num in range(1, 10):
    if num == 5:
        break
    print(num)
결과: 1, 2, 3, 4
for num in range(1, 10):
    if num % 2 == 0:
        continue
    print(num)
결과: 1, 3, 5, 7, 9

while문에서 continue를 사용할 경우 변수 증가 코드가 건너뛰어지지 않도록 주의해야 합니다. Python Day 5 · Python 반복문.pdf

# 4. for문
반복 가능한 객체에서 값을 하나씩 꺼내 처리합니다.
temps = [36.5, 38.2, 37.0, 38.9]
count = 0

for temp in temps:
    if temp >= 38.0:
        count += 1

print("발열 환자 수:", count)
결과: 발열 환자 수: 2
Iterable(이터러블)
반복문에서 요소를 하나씩 꺼낼 수 있는 객체입니다.
자료형	반복 가능	반환 요소
list	O	요소
tuple	O	요소
str	O	문자
dict	O	키
set	O	요소
int	X	-
float	X	-
bool	X	-
딕셔너리의 키와 값을 함께 가져오려면 .items()를 사용합니다.
patient = {"name": "김철수", "age": 45}

for key, value in patient.items():
    print(key, value)
# 5. 반복문의 주요 함수
① range() — 숫자 범위 반복
range(시작, 끝, 간격)
코드	결과
range(5)	0, 1, 2, 3, 4
range(1, 6)	1, 2, 3, 4, 5
range(0, 24, 6)	0, 6, 12, 18
range(10, 0, -2)	10, 8, 6, 4, 2
끝값은 포함하지 않습니다.
② enumerate() — 인덱스와 값 반환
patients = ["철수", "영희", "민수"]

for i, name in enumerate(patients, start=1):
    print(i, name)
결과:
1 철수
2 영희
3 민수
③ zip() — 여러 리스트 짝짓기
names = ["길동", "철수", "영희", "민수"]
temps = [37.9, 36.4, 38.6, 36.9]
fever_patients = []

for name, temp in zip(names, temps):
    if temp >= 38.0:
        fever_patients.append(name)

print(fever_patients)
결과: ['영희']

zip()은 여러 리스트의 동일한 위치에 있는 요소를 묶어서 반환합니다. Python Day 5 · Python 반복문.pdf

# 6. 반복문 누적 패턴 4가지
패턴	초기값	처리 코드
합계	total = 0	total += v
개수	count = 0	count += 1
최댓값	highest = values[0]	highest = v (더 큰 경우)
리스트 수집	result = []	result.append(v)
values = [72, 88, 105, 64, 120]

total = 0
count = 0
highest = values[0]

for v in values:
    total += v

    if v > 100:
        count += 1

    if v > highest:
        highest = v

print(total, count, highest)
결과: 449 2 120

주의: 초기값과 빈 리스트는 반복문 밖에서 선언해야 합니다.
7. 중첩 for문
반복문 내부에 또 다른 반복문을 사용하는 구조입니다.
for day in range(1, 3):
    for meal in ["아침", "점심", "저녁"]:
        print(day, meal)
전체 반복 횟수: 2 × 3 = 6회
Computer Vision 활용 — 픽셀 밝기 계산
흑백 영상 (3 × 3)
픽셀 처리 결과560
밝기 합계
픽셀 개수 9개
1행 합계 60
2행 합계 290
3행 합계 210
image = [
    [10, 20, 30],
    [40, 200, 50],
    [60, 70, 80]
]

total = 0

for row in image:
    for pixel in row:
        total += pixel

print(total)
결과: 560

교재 33페이지에서는 중첩 반복문을 이용하여 영상의 행과 픽셀을 순차적으로 처리하는 방법을 설명합니다. Python Day 5 · Python 반복문.pdf

# 8. 리스트 컴프리헨션 (List Comprehension)
반복문을 사용하여 리스트를 한 줄로 생성하는 방법입니다.

일반 반복문
numbers = []

for num in range(1, 11):
    numbers.append(num)
리스트 컴프리헨션
numbers = [num for num in range(1, 11)]
주요 사용 패턴
목적	코드
전체 값 변환	[x * 2 for x in a]
조건 필터링	[x for x in a if x > 0]
조건부 변환	[x * 2 for x in a if x > 0]
if-else 적용	[x if x > 0 else 0 for x in a]
문자열 정리	[s.strip().lower() for s in names]
MRI 데이터 활용 — DICOM 파일 필터링
files = [
    "image001.dcm",
    "notes.txt",
    "image002.dcm",
    "label.csv"
]

dicom_files = [f for f in files if f.endswith(".dcm")]

print(dicom_files)
결과:
['image001.dcm', 'image002.dcm']
# 9. 컴프리헨션 종류
종류	문법	특징
리스트	[x for x in a]	중복 허용
집합	{x for x in a}	중복 제거
딕셔너리	{x: x*2 for x in a}	키와 값 저장
제너레이터 표현식	(x for x in a)	값을 필요할 때 생성
a = [1, 2, 2, 3]

# 리스트
[x for x in a]

# 집합
{x for x in a}

# 딕셔너리
{x: x * 2 for x in a}

# 제너레이터
(x for x in a)
제너레이터는 튜플이 아니며, 데이터를 한꺼번에 생성하지 않고 필요할 때 하나씩 생성합니다.
# 10. 제어문 종합
# 11. 의료 AI · Computer Vision 활용
교재의 반복문 내용을 실제 개발에 확장하면 다음과 같이 활용할 수 있습니다.
학습 문법	활용 분야
while	의료 데이터 입력값 검증
for	MRI 영상 순차 처리
if	이상 데이터 판별
break	특정 데이터 발견 시 탐색 종료
continue	오류 데이터 제외
enumerate()	MRI 슬라이스 번호 관리
zip()	환자 정보와 측정 데이터 매칭
중첩 for문	영상 픽셀 분석
컴프리헨션	데이터 전처리 및 파일 필터링
제너레이터	대용량 데이터 순차 처리
# 12. 학습 완료 체크리스트
학습 진도
0/10 (0%)
[ ] while문과 무한 루프 이해
[ ] for문과 Iterable 이해
[ ] break와 continue 구분
[ ] range() 사용법
[ ] enumerate() 사용법
[ ] zip() 사용법
[ ] 합계·개수·최댓값·리스트 누적
[ ] 중첩 for문과 영상 픽셀 처리
[ ] 리스트·집합·딕셔너리 컴프리헨션
[ ] 제너레이터 이해
오늘의 핵심: 반복문은 데이터 탐색, 누적, 필터링, 변환의 기본입니다. 특히 for, zip(), enumerate(), 중첩 반복문, 리스트 컴프리헨션은 향후 의료영상 처리와 AI 데이터 전처리에서 중요하게 활용됩니다.