Python Day 2 – Python 자료형 I
학습 주제: 숫자형(Number), 문자열(String), 형 변환(Type Casting), 문자열 데이터 전처리

강의자료  기준으로 복습 및 TIL(Today I Learned)에 활용할 수 있도록 핵심 개념과 실습 코드를 정리했습니다.
# 1. Python 기본 자료형
자료형(Data Type)이란 데이터의 종류를 구분하는 기준이다.
자료형	의미	예시	의료 데이터 활용
int	정수형	72, 45	심박수, 나이
float	실수형	36.5, 0.93	체온, AI 예측 확률
str	문자열	"""P0001"""	환자 ID, 진단명
bool	불리언	True, False	입원 여부, 양성·음성
type() : 자료형 확인
age = 45temperature = 36.8patient_name = "김철수"is_admitted = Trueprint(type(age))           # intprint(type(temperature))   # floatprint(type(patient_name))  # strprint(type(is_admitted))   # bool
숫자와 문자열은 서로 다르게 처리된다.
print(45 + 1)       # 46print("45" + "1")   # 451
강의자료 4~6페이지2. 숫자형(Number)
## 2.1 정수와 실수
heart_rate = 72       # inttemperature = 36.5    # floatwbc = 7.5e3           # 7500.0learning_rate = 1e-4  # 0.0001
e는 10의 거듭제곱을 의미하며 AI 모델의 학습률(Learning Rate) 등을 표현할 때 사용한다.
## 2.2 산술 연산자
연산자	의미	예시	결과
+	덧셈	7 + 3	10
-	뺄셈	7 - 3	4
*	곱셈	7 * 3	21
/	나눗셈	7 / 2	3.5
**	거듭제곱	7 ** 2	49
//	몫	7 // 2	3
%	나머지	7 % 2	1
주의: /의 결과는 정수로 나누어떨어져도 float이다.
2.3 연산자 우선순위
순위	연산자
1	()
2	**
3	*, /, //, %
4	+, -
print(2 + 3 * 4)    # 14print((2 + 3) * 4)  # 20
의료 데이터 계산 예시 — 평균 동맥압(MAP)
sbp, dbp = 120, 80map_value = dbp + (sbp - dbp) / 3print(round(map_value, 1))  # 93.3
## 2.4 복합 대입 연산자
기존 변수에 연산 결과를 다시 저장할 때 사용한다.
기본 표현	축약 표현
x = x + 3	x += 3
x = x - 3	x -= 3
x = x * 3	x *= 3
x = x / 3	x /= 3
point = 1000point += 500point -= 300print(point)  # 1200
## 2.5 부동소수점 오차
컴퓨터가 일부 소수를 이진수로 정확하게 표현하지 못해 발생하는 오차이다.
print(0.1 + 0.2)         # 0.30000000000000004print(0.1 + 0.2 == 0.3)  # False
처리 방법은 다음과 같다.
# 반올림print(round(0.1 + 0.2, 2))  # 0.3# 허용 오차를 고려한 비교import mathprint(math.isclose(0.1 + 0.2, 0.3))  # True# 정확한 십진수 계산from decimal import Decimalprint(Decimal("0.1") + Decimal("0.2"))  # 0.3
round()는 결과를 반올림하는 것이며 부동소수점 오차 자체를 제거하는 것은 아니다.
강의자료 7~17페이지3. 문자열 자료형(String)
## 3.1 문자열 생성
문자열은 작은따옴표 또는 큰따옴표로 감싸서 생성한다.
diagnosis = "Pneumonia"department = '호흡기내과'# 여러 줄 문자열report = """흉부 X-ray 판독소견: 우하엽에 경화 소견결론: 폐렴 의심"""# 빈 문자열memo = ""
## 3.2 사용자 입력 input()
input()은 사용자가 입력한 값을 문자열로 반환한다.
name = input("환자 이름: ")print(name, "님 접수 완료")
숫자를 입력하더라도 문자열로 저장되므로 계산하려면 형 변환이 필요하다.
age = int(input("나이: "))temperature = float(input("체온: "))print(age + 1)
# 4. 형 변환(Type Casting)
자료형을 다른 자료형으로 변경하는 과정이다.
함수	기능	예시	결과
int()	정수 변환	"int(""120"")"	120
float()	실수 변환	"float(""36.5"")"	36.5
str()	문자열 변환	str(72)	"""72"""
주의 사항
print(int(3.9))      # 3print(int(-3.9))     # -3print(round(3.9))    # 4int("36.5")          # ValueErrorint(float("36.5"))   # 36
- int()는 반올림하지 않고 소수점 이하를 버린다.
- round()는 반올림한다.
- 소수점이 있는 문자열은 float()로 변환한 후 int()를 사용한다.
강의자료 18~23페이지5. 문자열 연산
연산	기능	예시	결과
+	문자열 연결	"""폐"" + ""렴"""	"""폐렴"""
*	문자열 반복	"""="" * 3"	"""==="""
len()	문자열 길이	"len(""Python"")"	6
in	포함 여부	"""폐렴"" in ""폐렴 의심"""	True
diagnosis = "pneumonia"print(len(diagnosis))            # 9print("pneumonia" in diagnosis)  # Trueprint("Pneumonia" in diagnosis)  # False
문자열은 대소문자를 구분하며 공백도 하나의 문자로 계산한다.
# 6. 인덱싱(Indexing)
문자열에서 특정 위치의 문자 하나를 추출하는 방법이다.
문자열: Python0
P
-6
1
y
-5
2
t
-4
3
h
-3
4
o
-2
5
n
-1
위쪽: 양수 인덱스 / 아래쪽: 음수 인덱스
text = "Python"print(text[0])   # Pprint(text[1])   # yprint(text[-1])  # nprint(text[-2])  # oprint(text[6])   # IndexError
인덱스는 0부터 시작하며, 음수 인덱스는 뒤에서부터 접근한다.
# 7. 슬라이싱(Slicing)
문자열의 특정 범위를 추출하는 방법이다.
문자열[시작:끝:간격]
끝 인덱스는 포함하지 않는다.
슬라이싱 실습
0H
1e
2l
3l
4o
5␣
6W
7o
8r
9l
10d
시작 인덱스0
끝 인덱스5
간격(step)123
Python 코드message[0:5:1]
실행 결과"Hello"
슬라이싱 예제
message = "Hello World"print(message[:5])    # Helloprint(message[6:])    # Worldprint(message[3:8])   # lo Woprint(message[-5:])   # Worldprint(message[::2])   # HloWrdprint(message[::-1])  # dlroW olleH
강의자료 24~30페이지8. 문자열 포매팅(Formatting)
## 8.1 f-string
문자열 안에 변수 또는 계산 결과를 삽입하는 방법이다.
name = "홍길동"age = 45print(f"{name}님은 {age}세입니다.")
## 8.2 소수점 및 출력 형식 지정
형식	기능	출력 예시
"f""{x:.1f}"""	소수점 1자리	22.9
"f""{x:.2f}"""	소수점 2자리	22.86
"f""{x:.1%}"""	퍼센트 변환	93.7%
"f""{x:,}"""	천 단위 쉼표	250,000
"f""{x:<8}"""	왼쪽 정렬	8칸
"f""{x:>8}"""	오른쪽 정렬	8칸
"f""{x:^8}"""	가운데 정렬	8칸
BMI 계산 예제
weight = 70height = 1.75bmi = weight / height ** 2print(f"BMI: {bmi:.2f}")
실행 결과:
BMI: 22.86
AI 모델 예측 확률 출력
pneumonia_prob = 0.9372print(f"폐렴 확률: {pneumonia_prob:.1%}")
실행 결과:
폐렴 확률: 93.7%
## 8.3 format() 방식
print("{}님의 BMI는 {:.1f}입니다.".format("김철수", 22.857))
강의자료 31~36페이지9. 문자열 메서드(String Method)
문자열에 특정 기능을 적용하는 방법이다.
변수명.메서드()
주요 문자열 메서드 10가지
메서드	기능	사용 예시
upper()	대문자 변환	"""id"".upper()"
lower()	소문자 변환	"""ID"".lower()"
strip()	앞뒤 공백 제거	""" ID "".strip()"
replace()	문자열 치환	"""120/80"".replace(""/"", ""-"")"
split()	문자열 분리	"""120/80"".split(""/"")"
find()	문자 위치 찾기	"""ID_0001"".find(""_"")"
count()	등장 횟수 확인	"""a,b,c"".count("","")"
startswith()	시작 문자열 확인	"""ID_0001"".startswith(""ID"")"
endswith()	끝 문자열 확인	"""img.dcm"".endswith("".dcm"")"
join()	문자열 목록 연결	"""-"".join([""2026"",""12"",""23""])"
## 9.1 대소문자 및 공백 처리
오늘 실습에서 사용한 문자열 비교 방식이다.
doctor1 = "Kim"doctor2 = "KIM"doctor3 = " kim "print(doctor1 == doctor2)print(doctor1.lower() == doctor2.lower())print(doctor1.lower().strip() == doctor3.lower().strip())
실행 결과:
False
True
True
## 9.2 문자열 분리 및 연결
bp = "120/80"print(bp.split("/"))          # ['120', '80']print(bp.replace("/", "-"))   # 120-80date = "-".join(["2026", "12", "23"])print(date)                   # 2026-12-23
## 9.3 의료영상 파일 확인
filename = "CT_chest_0001.dcm"print(filename.startswith("CT"))   # Trueprint(filename.endswith(".dcm"))   # True
DICOM 파일을 탐색하거나 의료영상 데이터를 분류할 때 활용할 수 있다. 단, 확장자만으로 실제 DICOM 파일인지 확정할 수는 없다.
## 9.4 메서드 실행 결과 다시 저장하기
문자열 메서드는 원본 문자열을 직접 변경하지 않는다.
diagnosis = " Hypertension "# 원본 유지diagnosis.strip()# 변경 결과 저장diagnosis = diagnosis.strip()print(diagnosis)
강의자료 37~41페이지10. 기타 출력 및 입력 문법
강의자료 마지막 요약 페이지에 포함된 문법이다.
문법	기능
\n	줄바꿈
\t	탭
sep	출력 값 사이의 구분자
end	출력 마지막 문자 지정
map()	여러 값에 함수 적용
print("환자명\n진단명")print("이름\t나이")print(2026, 12, 23, sep="-")print("Hello", end=" ")print("World")
여러 숫자를 한 번에 입력받기:
sbp, dbp = map(int, input("혈압 입력: ").split())print(sbp, dbp)
# 11. 주요 오류 정리
오류	발생 원인	해결 방법
TypeError	서로 호환되지 않는 자료형 연산	형 변환
ValueError	변환할 수 없는 값 사용	입력값 확인
IndexError	존재하지 않는 인덱스 접근	문자열 길이 확인
SyntaxError	잘못된 문법	괄호 및 연산자 확인
# 12. 핵심 암기 코드
# 자료형 확인type(x)# 형 변환int(x)float(x)str(x)# 사용자 입력x = int(input())# 반올림round(x, 2)# 문자열 길이len(x)# 인덱싱x[0]x[-1]# 슬라이싱x[:5]x[-5:]x[::-1]# 문자열 전처리x = x.strip().lower()# 문자열 분리x.split("/")# 문자열 치환x.replace("a", "b")# 문자열 연결
# 13. 학습 완료 체크리스트
Day 2 복습 진도
0/10
[ ] 기본 자료형 int, float, str, bool 이해
[ ] 산술 연산자 및 연산자 우선순위
[ ] 복합 대입 연산자 사용
[ ] 부동소수점 오차 이해
[ ] input() 및 형 변환
[ ] 문자열 연산 및 비교
[ ] 인덱싱과 슬라이싱
[ ] f-string 출력 형식 지정
[ ] 문자열 메서드 10가지
[ ] 문자열 메서드 결과 재할당
# 14. TIL 학습 요약
오늘은 Python의 기본 자료형과 숫자형 연산, 형 변환, 문자열 처리 방법을 학습했다. 특히 인덱싱과 슬라이싱을 활용한 데이터 추출, f-string을 활용한 출력 형식 지정, 문자열 메서드를 활용한 데이터 전처리 방법을 익혔다.

의료 AI 및 Computer Vision 분야에서는 환자 ID 처리, 진단명 표준화, DICOM 파일 탐색, AI 예측 확률 출력 등에 오늘 학습한 내용을 활용할 수 있다.

오늘의 핵심: 자료형 확인 → 형 변환 → 데이터 연산 → 문자열 전처리 → 결과 출력

정리 기준: 첨부된 Python Day 2 · Python 자료형 I 전체 43페이지. 복습 편의를 위해 중복 설명은 압축하고 일부 실습 예제는 재구성했습니다.