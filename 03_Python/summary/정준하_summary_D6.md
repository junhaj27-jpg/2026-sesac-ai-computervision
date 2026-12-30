
Python Day 6 · Python 함수 요약
# 1. 함수(Function)
함수는 반복적으로 사용하는 코드를 하나의 이름으로 묶어 재사용할 수 있도록 만드는 기능입니다.

## 1.1 함수의 기본 구조
def 함수이름(매개변수):
    실행할 코드
    return 결과

def add(a, b):
    return a + b

result = add(3, 5)
print(result)  # 8

구성 요소

설명

def

함수 정의

함수 이름

함수를 호출할 때 사용하는 이름

매개변수(Parameter)

전달받는 값을 저장하는 변수

인수(Argument)

호출할 때 전달하는 실제 값

return

결과 반환 및 함수 종료

pass

아무 작업도 하지 않고 넘어감

add()

함수 호출

함수는 정의하는 것만으로 실행되지 않으며 반드시 호출해야 합니다.

# 2. print와 return의 차이
구분

print

return

화면 출력

O

직접 출력하지 않음

결과값 반환

X

O

결과값 재사용

X

O

함수 즉시 종료

X

O

def add_print(a, b):
    print(a + b)

def add_return(a, b):
    return a + b

result1 = add_print(3, 5)
result2 = add_return(3, 5)

print(result1)  # None
print(result2)  # 8

계산 결과를 저장하거나 재사용하려면 return을 사용해야 합니다.

여러 값 반환하기
def min_max(values):
    return min(values), max(values)

low, high = min_max([160, 153, 178, 143, 182])

print(low, high)  # 143 182

여러 반환값은 튜플로 반환되며 언패킹을 통해 각각 저장할 수 있습니다.

# 3. 매개변수와 인수
3.1 기본값 지정
def greet(name, message="안녕하세요"):
    print(f"{message}, {name}님!")

greet("철수")
greet("영희", "반갑습니다")

일반 매개변수는 기본값이 있는 매개변수보다 앞에 작성합니다.

# 3.2 키워드 인수
def calculate_bmi(weight, height):
    return weight / height ** 2

calculate_bmi(70, 1.75)
calculate_bmi(weight=70, height=1.75)
calculate_bmi(height=1.75, weight=70)

매개변수 이름을 지정하면 순서를 바꿔도 됩니다.

# 3.3 가변 인수
구분

설명

자료형

*args

여러 위치 인수 받기

tuple

**kwargs

여러 키워드 인수 받기

dict

def average(*values):
    return sum(values) / len(values)

print(average(120, 125, 130, 128))
# 125.75

def make_record(**info):
    return info

print(make_record(name="철수", age=45))
# {'name': '철수', 'age': 45}

# 4. 타입 힌트(Type Hint)
매개변수와 반환값의 자료형을 명시하는 기능입니다.

def calculate_bmi(weight: float, height: float) -> float:
    return weight / height ** 2

타입 힌트

의미

int

정수

float

실수

str

문자열

bool

참 또는 거짓

list[int]

정수 리스트

dict[str, float]

문자열 키, 실수 값

tuple[int, int]

정수 2개의 튜플

None

반환값 없음

str \| None

문자열 또는 None

타입 힌트는 자료형을 설명하지만 실행 시 자료형을 강제하지는 않습니다.

Docstring
함수의 목적, 입력값, 반환값 등을 설명하는 문서입니다.

def calculate_bmi(weight, height):
    """체질량지수(BMI)를 계산한다.

    weight: 체중(kg)
    height: 키(m)
    반환: BMI
    """
    return weight / height ** 2

help(calculate_bmi)

# 5. 변수의 범위(Scope)
Python은 LEGB 규칙에 따라 변수를 탐색합니다.


변수 탐색 순서: Local → Enclosing → Global → Built-in
number = 10  # 전역 변수

def add(a):
    result = a + number  # 지역 변수
    return result

print(add(5))  # 15

함수 내부의 지역 변수는 함수 외부에서 직접 사용할 수 없습니다. 또한 max, min, sum, list 등의 내장 함수 이름을 변수 이름으로 사용하지 않는 것이 좋습니다.

# 6. lambda 함수
def 없이 간단한 함수를 한 줄로 작성하는 방법입니다.

# 일반 함수
def square(x):
    return x ** 2

# lambda 함수
square = lambda x: x ** 2

print(square(5))  # 25

lambda 활용
patients = [
    {"name": "철수", "age": 67},
    {"name": "영희", "age": 34},
    {"name": "민수", "age": 52}
]

# 나이순 정렬
sorted(patients, key=lambda p: p["age"])

# 가장 어린 환자
min(patients, key=lambda p: p["age"])

# 가장 나이가 많은 환자
max(patients, key=lambda p: p["age"])

map과 filter
함수

역할

map()

모든 요소에 함수 적용

filter()

조건을 만족하는 요소 추출

sorted()

지정된 기준으로 정렬

max()

기준에 따른 최댓값 요소

min()

기준에 따른 최솟값 요소

numbers = [1, 2, 3, 4, 5, 6]

# 모든 숫자에 2 곱하기
list(map(lambda n: n * 2, numbers))
# [2, 4, 6, 8, 10, 12]

# 짝수만 추출
list(filter(lambda n: n % 2 == 0, numbers))
# [2, 4, 6]

리스트 컴프리헨션으로도 동일하게 구현할 수 있습니다.

[n * 2 for n in numbers]

[n for n in numbers if n % 2 == 0]

# 7. 데코레이터(Decorator)
기존 함수의 코드를 변경하지 않고 추가 기능을 부여하는 방법입니다.

import time

def timer(func):
    def wrapper():
        start = time.time()
        func()
        end = time.time()
        print(f"실행 시간: {end - start:.5f}초")

    return wrapper

@timer
def greet():
    print("안녕하세요!")

greet()

@timer는 greet = timer(greet)와 동일한 의미입니다.

실무에서 사용하는 데코레이터
데코레이터

활용 목적

@property

메서드를 속성처럼 사용

@staticmethod

객체 없이 메서드 호출

@classmethod

클래스 자체를 전달

@st.cache_data

Streamlit 데이터 캐싱

@st.cache_resource

모델 및 DB 연결 캐싱

@torch.no_grad()

PyTorch 추론 시 기울기 계산 비활성화

# 8. 의료 AI 및 Computer Vision 활용
영상 전처리 파이프라인
load_image()

의료 영상 불러오기
crop()

관심 영역(ROI) 추출
resize()

영상 크기 조정
normalize()

영상 정규화
model()

AI 모델 예측
각 처리 단계를 개별 함수로 구현하면 코드의 재사용성과 유지보수성이 향상됩니다.

AI 분류 결과 선택(Argmax)
probs = {
    "정상": 0.08,
    "폐렴": 0.71,
    "결핵": 0.15,
    "폐암": 0.06
}

prediction = max(probs, key=lambda k: probs[k])

print(prediction)  # 폐렴

모델이 출력한 예시 확률 중 가장 높은 값을 가진 클래스를 선택하는 방식입니다.

# 9. 핵심 문법 총정리
문법

핵심 기능

def

함수 정의

return

결과 반환 및 함수 종료

pass

빈 코드 블록 유지

*args

가변 위치 인수

**kwargs

가변 키워드 인수

lambda

한 줄짜리 익명 함수

map()

전체 요소 변환

filter()

조건에 따른 요소 추출

sorted()

정렬

key=

정렬 및 선택 기준 지정

->

반환값 타입 힌트

""" """

Docstring

@

데코레이터 적용

global

전역 변수 재할당

LEGB

변수 탐색 규칙

# 10. 학습 체크리스트

def를 사용하여 함수 정의 및 호출하기

print와 return의 차이 이해하기

매개변수와 인수 구분하기

기본값과 키워드 인수 사용하기

타입 힌트와 Docstring 작성하기

지역 변수와 전역 변수 구분하기

lambda를 이용하여 데이터 정렬하기

map, filter 활용하기

데코레이터의 동작 원리 이해하기

여러 함수를 조합하여 파이프라인 구성하기
오늘의 핵심: 반복되는 코드를 함수로 분리하고, 인수로 데이터를 전달받아 return으로 결과를 반환하며, 여러 함수를 조합하여 복잡한 프로그램을 구현하는 것입니다.

