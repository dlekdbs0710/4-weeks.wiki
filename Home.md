# 내용정리

## 코드 1
```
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
```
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
```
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
2. int -> 2byte(바이트) 
3. short, float-> 4 byte(바이트) 
4. long, double-> 8ybyte(바이트) 



## 코드 4
```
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


설명
- &n은 n의 메모리 주소를 의미함
- &n +1(포인터 연산) -> n의 주소에 sizeof(int)만큼 더한 주소를 의미함
- n +1은 그냥 정수 덧셈 결과임



## 코드 5
```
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

##코드 6
```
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




