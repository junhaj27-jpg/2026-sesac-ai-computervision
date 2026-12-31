Python Day 7 · 객체지향 프로그래밍 I 요약
# 1. 객체지향 프로그래밍(OOP)
객체지향 프로그래밍(Object-Oriented Programming)은 관련된 데이터(속성)와 기능(메서드)을 하나의 객체로 묶어서 관리하는 프로그래밍 방식입니다.
- 코드 재사용성 향상
- 데이터와 기능의 통합 관리
- 코드 가독성 및 유지보수성 향상
- AI 모델 및 데이터 처리 기능의 체계적인 관리
# 2. 핵심 용어
용어	설명	예시
클래스(Class)	객체를 만드는 설계도	class Animal:
객체(Object)	클래스로 만든 실제 대상	dog1
인스턴스(Instance)	특정 클래스로 만들어진 객체	"Animal(""초코"")"
속성(Attribute)	객체가 가진 데이터	dog1.name
메서드(Method)	클래스 내부에 정의된 함수	dog1.eat()
생성자	객체 생성 시 자동 실행되는 초기화 메서드	__init__()
self	현재 객체 자신	self.name
Python Day 7 · 객체지향 프로그래밍 I.pdf
하나의 클래스로 여러 독립적인 객체를 생성할 수 있습니다.
# 3. 클래스가 필요한 이유
기존 변수, 딕셔너리 방식과 클래스 방식의 차이입니다.

변수 방식
name1 = "초코"
age1 = 3
name2 = "나비"
age2 = 5
딕셔너리 + 함수 방식
dog1 = {"name": "초코", "age": 3}

def human_age(animal):
    return animal["age"] * 7

print(human_age(dog1))
클래스 방식
dog1 = Animal("초코", 3)

print(dog1.human_age())
클래스를 사용하면 데이터와 기능을 함께 관리할 수 있으며, 객체를 통해 메서드를 직접 호출할 수 있습니다. Python Day 7 · 객체지향 프로그래밍 I.pdf
# 4. 클래스 정의 및 객체 생성
class Animal:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def human_age(self):
        return self.age * 7


dog1 = Animal("초코", 3)
cat1 = Animal("나비", 5)

print(dog1.name)
print(dog1.human_age())
실행 결과
초코
21
문법	역할
class Animal:	클래스 정의
def __init__()	초기화 메서드 정의
self.name = name	객체에 데이터 저장
"Animal(""초코"", 3)"	객체 생성
dog1.name	속성 접근
dog1.human_age()	메서드 호출
클래스 이름은 PascalCase, 함수와 변수 이름은 snake_case를 사용합니다.
# 5. 생성자 __init__
객체가 생성될 때 자동으로 실행되어 초기값을 설정합니다.
class Animal:
    def __init__(self, name, age=0):
        self.name = name
        self.age = age
        self.vaccines = []

dog1 = Animal("초코")
dog2 = Animal("보리", age=3)
생성자의 특징은 자동 실행, 필수 인수 전달, 기본값 설정, 속성 초기화가 가능하다는 것입니다. 반환값으로 객체를 직접 반환하지 않으며, 정의를 생략할 수도 있습니다. Python Day 7 · 객체지향 프로그래밍 I.pdf

# 6. self
self는 메서드를 호출한 현재 객체 자신을 의미합니다.
class Animal:
    def __init__(self, name):
        self.name = name

dog1 = Animal("초코")
cat1 = Animal("나비")

print(dog1.name)  # 초코
print(cat1.name)  # 나비
Python이 self에 해당 객체를 자동으로 전달하기 때문에 호출할 때 직접 입력하지 않습니다.
dog1.human_age()
# 7. 클래스 속성과 인스턴스 속성
구분	클래스 속성	인스턴스 속성
저장 위치	클래스	개별 객체
공유 여부	모든 객체가 공유	객체마다 독립적
정의 위치	메서드 바깥	주로 __init__ 내부
정의 방법	count = 0	self.name = name
접근 방법	Animal.count	dog1.name
활용	전체 등록 수	개별 이름, 나이
class Animal:
    clinic = "새싹 동물병원"
    count = 0

    def __init__(self, name):
        self.name = name
        Animal.count += 1

dog1 = Animal("초코")
cat1 = Animal("나비")

print(Animal.count)  # 2
주의: Animal.clinic을 변경하면 공유 속성이 변경되지만, dog1.clinic에 값을 대입하면 해당 객체에 별도의 속성이 생성됩니다. Python Day 7 · 객체지향 프로그래밍 I.pdf

# 8. 메서드의 종류
구분	인스턴스 메서드	클래스 메서드	정적 메서드
데코레이터	없음	@classmethod	@staticmethod
첫 번째 매개변수	self	cls	자동 전달 없음
주요 사용 대상	개별 객체	클래스 전체	독립적인 기능
활용	나이 계산	전체 객체 수	데이터 유효성 검사
Python Day 7 · 객체지향 프로그래밍 I.pdf
# 9. 종합 실습 코드
class Animal:
    count = 0

    def __init__(self, name, age):
        self.name = name
        self.age = age
        Animal.count += 1

    # 인스턴스 메서드
    def human_age(self):
        return self.age * 7

    # 클래스 메서드
    @classmethod
    def total_count(cls):
        return cls.count

    # 정적 메서드
    @staticmethod
    def is_valid_age(age):
        return isinstance(age, int) and 0 <= age <= 30


dog1 = Animal("초코", 3)
cat1 = Animal("나비", 5)

print(dog1.human_age())
print(Animal.total_count())
print(Animal.is_valid_age(50))
print(Animal.is_valid_age(3))
실행 결과
21
2
False
True
강의자료 27~28페이지의 세 가지 메서드를 활용한 종합 실습입니다. Python Day 7 · 객체지향 프로그래밍 I.pdf

# 10. 자주 발생하는 실수
잘못된 코드	올바른 코드	원인
name = name	self.name = name	객체 속성에 저장하지 않음
def __init__(name):	def __init__(self, name):	self 누락
def _init_()	def __init__()	밑줄 개수 오류
Animal()	"Animal(""초코"", 3)"	필수 인수 누락
dog1.human_age	dog1.human_age()	메서드를 실행하지 않음
# 11. 핵심 암기 사항
class
객체를 만드는 설계도
object
클래스로 만들어진 실제 대상
__init__
객체 생성 시 자동 초기화
self
현재 객체 자신
cls
현재 클래스
attribute
객체가 가진 데이터
method
객체가 수행하는 기능
@classmethod
클래스 단위 기능
@staticmethod
독립적인 기능
오늘의 핵심: 클래스는 데이터와 함수를 하나로 묶는 설계도이며, __init__, self, 클래스 속성과 인스턴스 속성의 차이, 세 가지 메서드의 구분을 이해하는 것이 가장 중요합니다.