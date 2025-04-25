# 내용정리

## 코드 1
```c
#include <stdio.h>
int main()
{
	int n1 = 1;
	int n2 = 2;
	printf("%d + %d = %d\n", 1, 2, 3);
	printf("%d + %d = %d\n", 1, 2, 1 + 2);
	printf("%d + %d = %d\n", n1, n2, n1 + n2);
	int result = n1 + n2;
	printf("%d + %d = %d\n", n1, n2, result);
}
``` 
### 결과 
```
1+2=3
```

### 설명
- 정수 덧셈을 출력하는 방법을 여러가지로 보여줌
- 계산한 후-> result에 저장한 후 출력
- 직접 값 입력-> 실시간 계산-> 변수 사용-> 결과를 변수에 저장해서 출력

## 코드 2
```c
#include <stdio.h>
int main()
{
	int n = 10;

	printf("%d, %d\n", sizeof(int), sizeof(n));
}
```
### 결과 
```
4, 4
```

### 설명 
- sizeof 함수: sizeof()의 괄호 안의 값이 몇 바이트 인지 묻는 함수이다. 

## 코드3 
```c
#include <stdio.h>
int main()
{
	char c = 10;
	short s = 10;
	int n = 10;
	long l = 10;
	float f = 10;
	double d = 10;

	printf("%d, %d\n", sizeof(char), sizeof(c));
	printf("%d, %d\n", sizeof(short), sizeof(s));
	printf("%d, %d\n", sizeof(int), sizeof(n));
	printf("%d, %d\n", sizeof(long), sizeof(l));
	printf("%d, %d\n", sizeof(float), sizeof(f));
	printf("%d, %d\n", sizeof(double), sizeof(d));
}
```

### 결과
```
1, 1
2, 2
4, 4
8, 8
4, 4
8, 8
```


### 설명
- 다양한 기본 자료형의 크기 출력하여 sizeof연산자의 동작을 확인
1. char -> 1byte(바이트)
2. short -> 2byte(바이트) 
3. int, long , float-> 4 byte(바이트) 
4. long, double-> 8ybyte(바이트) 



## 코드 4
```c
#include <stdio.h>
int main()
{
	int n = 10;

	printf("%p, %d\n", &n, n);
	printf("%p, %d\n", &n+1, n+1);
}
```

### 결과 
```
0000005759B2F7F4, 10
0000005759B2F7F8, 11
```


### 설명
- &n은 n의 메모리 주소를 의미함
- &n +1(포인터 연산) -> n의 주소에 sizeof(int)만큼 더한 주소를 의미함
- n +1은 그냥 정수 덧셈 결과임



## 코드 5
```c
#include <stdio.h>
int main()
{
	if (1)
	{
		printf("Hello True\n");
	}
	else
	{
		printf("Hello False\n");
	}
}
```
### 결과
```
Hello True
```
 
### 설명
- C언어에서 if문을 사용한 아주 기본적인 조건문 예제 
- if(1)은 항상 참(True)임
- C언어에서는 0이 아니면 모두 참(True)로 간주 
- 따라서 printf("Hello True\n"); 만 실행되고 else 블록은 무시함
* cf)  
if (1)-> 참, if (0)-> 거짓, if (-3)-> 참

## 코드 6
```c
#include <stdio.h>
int main()
{
	int a = 10;
	int b = 5;
	if (a < b)
	{
		printf("Hello True\n");
	}
	if (a >= b)
	{
		printf("Hello False\n");
	}
}
```

### 결과
```
Hello False
- a<b는 거짓이므로 "Hello True" 출력 X
- a>=b는 참이므로 "Hello False" 출력O 
```

### 설명 
- 두 개의 if문을 이용하여 조건을 각각 검사하는 예제 
- if와 else 사용X -> 독립적으로 조건을 확인하는 방식임
- cf) 두 조건은 서로 반대되는 관계이므로 if+ else 사용 가능


## 코드 7
```c
#include <stdio.h>
int main()
{
	int a = 10;
	int b = 20;
	if (a < b)
	{
		printf("Hello True\n");
	}
	else
	{
		printf("Hello False\n");
	}
}

```

### 결과 
```
Hello True
```

### 설명
- if~else 조건문을 사용한 기본적인 비교 예제
- 변수 a<b는 참(True)이므로  "Hello True"가 출력됨
- else는 실행되지 않음

## 코드 8 
```c
#include <stdio.h>
int main()
{
	switch (2)
	{
	case 1:
		printf("Hello : %d\n", 1);
		break;
	case 2:
		printf("Hello : %d\n", 2);
		break;
	case 3:
		printf("Hello : %d\n", 3);
		break;
	}
}
```
### 결과
```
Hello : 2
```

### 설명
- switch문을 사용하여 정수 값에 따라 분기하는 구조
- switch (2)->  case 2: 로 이동 
-출력: Hello  : 2
- break ; 를 만남 -> case 3 실행 X 


## 코드 9 
```c
#include <stdio.h>
#include <conio.h>
int main()
{
	switch ( _getch() - '0') //키보드 입력 대기 - '0'<<
	{
	case 1:
		printf("Hello : %d\n", 1);
		break;
	case 2:
		printf("Hello : %d\n", 2);
		break;
	case 3:
		printf("Hello : %d\n", 3);
		break;
	default:
		printf("default\n");
		break;
	}
}
```

### 결과 
``` 
```
-문자 1~9 입력시 숫자 1~9로 변환

### 설명 
-_getch()로 키보드에서 숫자 키를 입력-> 해당 숫자에 따라 실행되도록 만듦
* _getch():  한 문자를 입력-> 화면에 표시 X 
-'0' 문자를 뺌 -> 입력된 문자-> 1,2,3을 정수 1,2,3 로 변환
-따라서 숫자 키를 입력할 시, case에 맞게 분기됨

## 코드 10 
```c
#include <stdio.h>
int main()
{
	for (int i = 1; i <= 5; ++i)
	{
		printf("Hello\n");
	}
}
```

### 결과 
```
Hello
Hello
Hello
Hello
Hello
```

### 설명 
- for반복문을 사용하여 "Hello"를 5번 출력
- int i = 1 -> 반복 변수 i를 1로 초기화 
- i <= 5-> i가 5이하일 동안 반복 
- ++i-> 반복할 때마다 i를 1씩 증가 
- printf("Hello\n");-> 반복될때마다 "Hello" 를 출력 


## 코드 11
```c
#include <stdio.h>
int main()
{
	for (int i = 1; i <= 5; ++i)
	{
		printf("Hello : %d\n", i);
	}
}
```

### 결과 
```
Hello : 1
Hello : 2
Hello : 3
Hello : 4
Hello : 5
```

### 설명
- " Hello" 와 함께 현재 반복 횟수 (i)를 출력하는 예제 
- i는 1부터 5까지 1씩 증가
- 각 반복마다 "Hello : i " 형태로 출력 


## 코드 12
```c
#include <stdio.h>
int main()
{
	int i = 0;
	while ( i < 5 )
	{
		printf("[%d] : %d\n", i, i + 1);
		++i;
	}
}
```

### 결과
```
[0] : 1
[1] : 2
[2] : 3
[3] : 4
[4] : 5
- 첫 번째 값: i(현재 인덱스) 
- 두 번째 값: i + 1(1부터 시작하는 번호처럼 출력됨) 
```

### 설명
- While 반복문을 사용하여 i의 값을 증가시키며 출력하는 예제
- i는 0부터 시작해서 4까지 반복(총 5번)
- 각 반복에서 i와 i + 1을 함께 출력
- ++i ; 로 i 값을 1씩 증가
- cf) for문으로도 같은 결과를 만들 수 있음. 



## 코드 13
```c
#include <stdio.h>
#include <conio.h>
int main()
{
	while (1)
	{
		printf("문자 입력(종료:q) : ");
		char c = _getch();
		if (c == 'q')
			break;
		printf("Hello : %c\n", c);
	}
}
```

### 설명 
- 무한 루프 (while(1)) 를 사용 -> 사용자가 문자를 입력할 때마다 반응, 'q'를 입력하면 종료하는 구조
* 주요 포인트
-_getch() 은 입력한 문자를 화면에 출력하지 않고 바로 반환
- if(c=='q')  -> q 입력시 break로 루프 탈출 
- 그 외 문자 입력시 "Hello: <입력문자>" 출력됨 


## 코드 14
```c
#include <stdio.h>
int main()
{
	for (int i = 2; i <= 10; i = i + 2)
	{
		printf("%d\n", i);
	}
}
```

### 결과 
```
2
4
6
8
10
```

### 설명 
- for 반복문을 이용 -> 2~10까지 짝수만 출력하는 예제 
- int i = 2-> 시작값은 2 
- i <= 10-> 10이하일 동안 반복
- i= i + 2 -> 매번 2씩 증가(짝수만 출력) 
- printf("%d\n", i); -> 현재 i 출력



## 코드 15 
```c
#include <stdio.h>
int main()
{
	for (int i = 1; i <= 10; i = i + 1)
	{
		if (i % 2 == 0)
			printf("even : %d\n", i);
		else
			printf("odd : %d\n", i);
	}
}
```

### 결과 
```
odd : 1
even : 2
odd : 3
even : 4
odd : 5
even : 6
odd : 7
even : 8
odd : 9
even : 10
```

### 설명 
- 1부터 10까지 숫자를 순회하면서 짝수(even)와 홀수(odd)를 각각 구분해서 출력하는 예제
- % 는 나머지 연산자
- i % 2 ==0-> 짝수 
- i % 2 ==1-> 홀수
- i는 1씩 증가하며 10까지 반복

##코드 16 
```c
#include <stdio.h>
int main()
{
	for (int i = 1; i <= 10; i = i + 1)
	{
		if (i % 2 == 0)
			printf("even : %d\n", i);
		if (i % 2 == 1)
			printf("odd : %d\n", i);
	}
}
```

### 결과
```c
odd : 1
even : 2
odd : 3
even : 4
odd : 5
even : 6
odd : 7
even : 8
odd : 9
even : 10
```


### 설명 
-for (int i = 1; i <= 10; i++): 1부터 10까지 반복

-i % 2 == 0: 짝수인 경우

-i % 2 == 1: 홀수인 경우



## 코드 17 
```c
#include <stdio.h>
int main()
{
	for (int i = 1; i <= 10; i = i + 1)
	{
		if (i % 2 == 0)
			printf("even : %d\n", i);
		if (i % 2 == 1)
			printf("odd : %d\n", i);
	}

	int sum = 0;
	printf("sum = %d\n", sum);
	sum = sum + 1;
	printf("sum = %d\n", sum);
	sum = sum + 2;
	printf("sum = %d\n", sum);
	sum = sum + 3;
	printf("sum = %d\n", sum);
}
```

### 결과 
```
odd : 1
even : 2
odd : 3
even : 4
odd : 5
even : 6
odd : 7
even : 8
odd : 9
even : 10
sum = 0
sum = 1
sum = 3
sum = 6
```

### 설명 
1.  첫 번째 for 루프 – 홀수/짝수 구분 출력
- 1~10까지의 숫자를 홀수와 짝수를 나눠서 출력 


2. 두 번째 for 루프 – 누적합 출력 
- sum은 누적합을 구하는 변수 
- "덧셈을 하기 전의 값"을 출력

cf)
sum = 0 → 출력

sum = sum + 1 → sum은 이제 1

다음 반복에서 출력: sum = 1

이런 식으로 이전까지의 합이 계속 출력됨

 
## 코드 18
```c
#include <stdio.h>
int main()
{
	for (int i = 1; i <= 10; i = i + 1)
	{
		if (i % 2 == 0)
			printf("even : %d\n", i);
		if (i % 2 == 1)
			printf("odd : %d\n", i);
	}

	int sum = 0;
	for (int i = 1; i <= 10; ++i)
	{
		printf("sum = %d\n", sum);
		sum = sum + i;
	}
}
```

### 결과 
```odd : 1
even : 2
odd : 3
even : 4
odd : 5
even : 6
odd : 7
even : 8
odd : 9
even : 10
sum = 0
sum = 1
sum = 3
sum = 6
sum = 10
sum = 15
sum = 21
sum = 28
sum = 36
sum = 45
```

### 설명 
-  두 개의 for 루프를 사용
-> 첫 번째 루프
1. 1~10까지의 숫자를 홀수/짝수로 구분해 출력

2. 1~10까지의 합을 누적하면서 중간 상태를 출력

-> 두 번째 루프 해석 (누적합)
- sum에 더하기 전의 값을 출력
=>> i를 더하기 전의 누적 상태를 출력한 것. 

## 코드 19
```c
#include <stdio.h>
int main()
{
	for (int i = 1; i <= 10; i = i + 1)
	{
		if (i % 2 == 0)
			printf("even : %d\n", i);
		if (i % 2 == 1)
			printf("odd : %d\n", i);
	}

	int sum = 0;
	for (int i = 1; i <= 3; ++i)
	{
		sum = sum + i;
	}
	printf("sum = %d\n", sum);
}
```

### 결과
```
odd : 1
even : 2
odd : 3
even : 4
odd : 5
even : 6
odd : 7
even : 8
odd : 9
even : 10
sum = 6
```

### 설명 
1. 홀수/ 짝수 출력(1~10) 
- i % 2 == 0이면 짝수 (even)

  i % 2 == 1이면 홀수 (odd)

=> 순서대로 odd-even-odd-even... 출력됨

2. 누적합 계산
-sum에 1 + 2 + 3을 누적한 후 출력.
-> 결과 : sum = 6

