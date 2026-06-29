# 6.29
assignment(대입, 할당 : 우측 수식의 연산 결과를 왼쪽의 변수에 대입)
variable = expression
               Literal or constant  a = 1
               variable                a = b
               operator               a = b+1
       function(관련있는 변수와 명령을 그룹화시킴) a = sum(1,2) = a+1

6/29일 복습노트
성적출력 if,elif,else
grade = input("Enter your grade:")         a,b,c말고 숫자로할려면 grade
if grade == "A":                                 자리에 score, ==대신 <>등과 점
    print("excellent.")                            수 쓰기, input 앞에 int( 쓰기
elif grade == "B":
     print("우수한 성적입니다.")
elif grade == "C":
     print("보통입니다.")
else:
     print("노력이 필요합니다.")

if는 비교연산자로 값을 비교해 결과를 도출하는데 match case는 비교가 필요없이 결과를 도출해낸다

<내가 혼자 처음짠 코드>
age = int(input("니 맻살이고?:"))
if age >=20:  
 print("나는 화석이다")
else:
 print("나는 중2병")

<내가 짠 넘버2>
90 이상이면 "A등급" 80 이상 90 미만이면 "B등급" 70 이상 80 미만이면 "C등급" 70 미만이면 "재시험"
Dscore = int(input("니 공부 얼마나했노?:"))
if score >=90:
 print("니는 교수해라")
elif 80 <= score < 90:
  print("우등생")
elif 70 <= score < 80:
   print("노력 좀 더하자")
else:
 print("교수님은 실망이 크다")

<3> 학생 5명의 점수를 입력받아서
평균을 계산하고
평균에 따라 등급을 출력하시오
a = int(input("니 맻점이고:"))
b = int(input("니 맻점이고:"))
c = int(input("니 맻점이고:"))
d = int(input("니 맻점이고:"))
e = int(input("니 맻점이고:"))
avg = (a+b+c+d+e) / 5
print("평균",avg)

<강사님 내주시는 문제>
1. 1부터100까지의 합을 출력하는 프로그램을 작성하시오
2. 1부터 100까지의 수 중에 홀수의 합을 출력하는 프로그램을 작성하시오
3. 1부터 100까지의 수 중에 6의 배수들의 합을 출력하는 프로그램을 작성하시오

1.n = int(input("몇 줄?: "))   *
  for i in range(1, n + 1):     **	
    print("*" * i)                   ***
 				       ****  
2. 1번반대 삼각형
n = int(input("몇 줄?: "))
for i in range(1, n + 1):
    print(" " * (n - i) + "*" * i)

3. 이등변 삼각형
n = int(input("몇 줄?: "))
for i in range(1, n + 1):
    print(" " * (n - i) + "*" * (2 * i - 1))

4.마름모
n = int(input("몇 줄?: "))

# 위쪽 (피라미드)
for i in range(1, n + 1):
    print(" " * (n - i) + "*" * (2 * i - 1))

# 아래쪽 (역피라미드)
for i in range(n - 1, 0, -1):
    print(" " * (n - i) + "*" * (2 * i - 1))

<내가 이해할수있는 for 예문>
n = int(input("반복횟수:"))
for i in range(n):
    print("치약")
