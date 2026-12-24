Python Day 3 — Python 자료형 II 핵심 정리
이번 강의는 여러 데이터를 하나의 변수에 저장하고 관리하는 **리스트(List), 튜플(Tuple), 딕셔너리(Dictionary), 집합(Set)**을 중심으로 다룹니다.
# 1. 객체와 변수
- 객체(Object): 실제 데이터
- 변수(Variable): 객체를 가리키는 이름
- 불변 객체(Immutable): 생성 후 내부 값 수정 불가능
- 가변 객체(Mutable): 생성 후 내부 값 수정 가능
구분	자료형	내부 수정
불변 객체	int, float, str, bool, tuple	불가능
가변 객체	list, dict, set	가능
# 불변 객체a = 5a = 10  # 다른 객체를 가리킴# 가변 객체b = [10, 20]b.append(30)  # 기존 객체 수정
Python Day 3 · Python 자료형 II.pdf
# 2. 리스트(List)
여러 데이터를 순서대로 저장하는 가변 자료형입니다. 중복을 허용하며 대괄호 []를 사용합니다.
heart_rates = [78, 82, 95, 118, 124, 101]print(heart_rates)print(type(heart_rates))
주요 메서드
메서드	기능
append(x)	마지막에 값 추가
insert(i, x)	특정 위치에 값 추가
remove(x)	처음 일치하는 값 삭제
pop()	마지막 값 반환 및 삭제
pop(i)	특정 위치 값 반환 및 삭제
sort()	오름차순 정렬
sort(reverse=True)	내림차순 정렬
reverse()	순서 뒤집기
index(x)	처음 일치하는 값의 위치
count(x)	특정 값의 개수
주요 내장 함수
함수	기능
len(a)	요소 개수
sum(a)	합계
max(a)	최댓값
min(a)	최솟값
sorted(a)	정렬된 새 리스트 반환
heart_rates = [78, 82, 95, 118, 124, 101]print(len(heart_rates))  # 6print(max(heart_rates))  # 124print(min(heart_rates))  # 78print(sum(heart_rates))  # 598avg = sum(heart_rates) / len(heart_rates)print(f"{avg:.2f}")  # 99.67
sort()와 sorted() 차이
구분	sort()	sorted()
원본 변경	O	X
반환값	None	새 리스트
사용법	a.sort()	sorted(a)
Python Day 3 · Python 자료형 II.pdf
# 3. 인덱싱과 슬라이싱
heart_rates = [78, 82, 95, 118, 124, 101]
print(heart_rates[0])    # 78print(heart_rates[-1])   # 101print(heart_rates[:3])   # [78, 82, 95]print(heart_rates[3:])   # [118, 124, 101]print(heart_rates[-2:])  # [124, 101]print(95 in heart_rates) # True
핵심: 인덱스는 0부터 시작하고 슬라이싱의 마지막 번호는 포함하지 않습니다.
heart_rates[0]    # 78 (int)heart_rates[0:1]  # [78] (list)
Python Day 3 · Python 자료형 II.pdf
# 4. 중첩 리스트와 의료영상
리스트 내부에 리스트를 저장하는 방식으로, 2차원 데이터를 표현할 수 있습니다.
body_data = [    [175, 70],    [162, 52]]print(body_data[0])     # [175, 70]print(body_data[1][0])  # 162print(body_data[0][1])  # 70
접근 방식: 리스트[행][열]
흑백 영상 처리
강의자료 19페이지: 5×5 흑백 영상의 픽셀 구조
image = [    [0, 0, 0, 0, 0],    [0, 50, 100, 50, 0],    [0, 100, 255, 100, 0],    [0, 50, 100, 50, 0],    [0, 0, 0, 0, 0]]print(image[2][2])  # 255height = len(image)width = len(image[0])image[0][0] = 255
8bit 흑백 영상은 0~255까지 총 256단계의 밝기를 표현합니다.
Python Day 3 · Python 자료형 II.pdf
# 5. 튜플(Tuple)
리스트와 비슷하지만 내부 값을 수정할 수 없는 불변 자료형입니다.
vitals = (120, 80, 72, 36.5)print(vitals[0])   # 120print(vitals[-1])  # 36.5print(vitals[:2])  # (120, 80)print(len(vitals)) # 4
튜플 생성 및 연산
a = (5)   # intb = (5,)  # tuplevitals = vitals + (98,)print(vitals)# (120, 80, 72, 36.5, 98)
요소가 하나인 튜플은 반드시 쉼표를 사용합니다.
튜플 언패킹(Unpacking)
여러 값을 각각의 변수에 한 번에 저장합니다.
vitals = (120, 80, 72, 36.5)sbp, dbp, hr, temp = vitalsprint(sbp)   # 120print(dbp)   # 80print(hr)    # 72print(temp)  # 36.5
의료영상 활용
영상 종류	Shape
흑백 X-ray	(1024, 1024)
컬러 피부 병변 사진	(450, 600, 3)
AI 학습용 배치	(32, 3, 224, 224)
height, width, channels = (450, 600, 3)
튜플은 영상 크기, 좌표, 정상 범위처럼 고정된 정보를 저장할 때 유용합니다.
Python Day 3 · Python 자료형 II.pdf
# 6. 딕셔너리(Dictionary)
키(Key)와 값(Value)을 한 쌍으로 저장하는 가변 자료형입니다.
patient = {    "name": "김철수",    "age": 45,    "gender": "M",    "diagnosis": "고혈압"}print(patient["name"])print(patient["age"])
데이터 추가·수정·삭제
patient["blood_type"] = "A+"  # 추가patient["age"] = 46           # 수정del patient["blood_type"]     # 삭제
주요 메서드
메서드	기능
keys()	전체 키 조회
values()	전체 값 조회
items()	키와 값의 쌍 조회
get(key)	특정 값 조회
get(key, 기본값)	값이 없으면 기본값 반환
update()	여러 항목 추가 및 수정
pop(key)	특정 항목 반환 및 삭제
len()	항목 개수
in	키 존재 여부 확인
대괄호와 get() 차이
patient["weight"]         # KeyErrorpatient.get("weight")     # Nonepatient.get("weight", 0)  # 0
키가 존재하지 않을 가능성이 있다면 get()을 사용합니다.
중첩 딕셔너리
patient = {    "name": "김철수",    "allergies": ["꽃가루", "땅콩"],    "vitals": {        "sbp": 120,        "dbp": 80,        "hr": 72    }}print(patient["allergies"][0])  # 꽃가루print(patient["vitals"]["sbp"]) # 120
AI 예측 결과 변환
class_names = {    0: "정상",    1: "폐렴",    2: "결핵"}prediction = 1print(class_names[prediction])  # 폐렴
Python Day 3 · Python 자료형 II.pdf
# 7. 집합(Set)
중복을 허용하지 않고 순서가 없는 가변 자료형입니다.
symptoms = {"발열", "기침", "발열", "인후통"}print(len(symptoms))  # 3
주요 메서드
메서드	기능
add(x)	값 하나 추가
update()	여러 값 추가
remove(x)	특정 값 삭제
set()	집합 생성 및 중복 제거
in	값 존재 여부 확인
중복 제거
diagnoses = ["폐렴", "고혈압", "폐렴", "위염"]unique = set(diagnoses)print(unique)
집합 연산
교집합

a & b
합집합

a | b
차집합

a - b
연산	기호	메서드
교집합	&	intersection()
합집합	\|	union()
차집합	-	difference()
a = {"발열", "기침", "후각 상실"}b = {"발열", "기침", "오한"}print(a & b)  # 공통 증상print(a | b)  # 전체 증상print(a - b)  # a에만 있는 증상print(b - a)  # b에만 있는 증상
집합은 인덱싱이 불가능하며 빈 집합은 set()으로 생성합니다. Python Day 3 · Python 자료형 II.pdf

# 8. 자료형 전체 비교
구분	리스트	튜플	딕셔너리	집합
자료형	list	tuple	dict	set
기호	[]	()	{key: value}	{}
순서	O	O	삽입 순서 유지	X
중복	O	O	키 중복 X	X
수정	O	X	O	O
인덱싱	O	O	키 접근	X
활용	측정 기록	영상 크기	환자 정보	중복 제거
# 9. 자주 발생하는 오류
오류	원인
SyntaxError	괄호 누락 등 문법 오류
NameError	변수명 오타
TypeError	잘못된 자료형 연산
IndexError	인덱스 범위 초과
KeyError	존재하지 않는 딕셔너리 키
ValueError	언패킹 개수 불일치 등
오늘 실습에서 발생했던 오류도 함께 정리하면 다음과 같습니다.
# 잘못된 코드print[heart_rates]print[type[heart_rates]]low, high = record"normal_temp"]# 올바른 코드print(heart_rates)print(type(heart_rates))low, high = record["normal_temp"]
# 10. 핵심 암기 사항
Day 3 복습 체크리스트
학습 완료0/8 (0%)
[ ] 가변 객체와 불변 객체 구분
[ ] 리스트 추가·삭제·정렬
[ ] sort()와 sorted()의 차이
[ ] 인덱싱과 슬라이싱
[ ] 중첩 리스트의 행·열 접근
[ ] 튜플 언패킹
[ ] 딕셔너리 get()과 키 접근
[ ] 집합의 중복 제거 및 집합 연산
오늘의 핵심은 데이터의 특성에 맞는 자료형을 선택하는 것입니다. 의료 AI와 컴퓨터 비전 개발을 위해서는 특히 중첩 리스트, 영상 Shape, 딕셔너리, 튜플 언패킹을 확실하게 익혀두시는 것이 좋습니다.

다음 복습 단계로는 네 가지 자료형을 결합한 환자 정보 관리 프로그램을 직접 작성해 보시는 것을 추천합니다.