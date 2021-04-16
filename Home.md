Welcome to the Python wiki!
# 1. 기초 문법
* 파이썬 입력시 

>  a=input
* type cast(형 변환)

>  void a=10 -> a는 int로 자동 형변환
>  a=int(input())
* print("%d" % result)
* f9로 중단점 설정, f5로 디버깅, f10으로 한줄씩 조사

# 2. for문, if문, while문
* for i in range(시작값, 횟수+1, 증가값)
* 중간값 3일경우 3번 출력됨
* print(end='')로 띄우기처리 막을 수 있음
* print('\n')는 두번 띄움
* 전체 주석 처리 '''
* while문은 초기값-조건식-중앙식으로 이뤄져있음
* continue: 반복문의 처음으로 돌아감 START AGAIN

# 3. list
* 리스트 a=[]
* 삽입 a.append(0) / a.pop(0)
* 길이 len(a)
* a.insert(0,1)
* a.remove(1)와 del(a[1])
* remove는 값1을 지우고, del는 위치 기반으로 위치 1의 값을 지움

* 리스트는 top지원안됨. 임의로 지정해야함.
* chr()는 숫자를 문자로, ord()는 문자를 숫자로 변경

* 가장 많이 쓰는 함수 : sort(), index(), del(), len()
* a[-1]는 뒤에서부터 가져옴
* 리스트는 [] 튜플은 () 튜플은 값을 고정으로 가져감.

## Dictionary
* 딕셔너리 {키:값, 키:값...} 매핑을 위한 함수 마치 데이터베이스 처럼
* 딕셔너리 값에 접근하기 위해선 student.get('키')또는 student['키']
* keys(), values(), items()
* 선언: p=dict()

# 4. 함수
* def func(a):
* func(b)
* 순차지향: 전부 실행, 객체지향: main 함수만 실행
* a.replace(" ","")
