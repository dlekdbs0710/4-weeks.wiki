~~~
#include <stdio.h>
#include <conio.h>
int main()
{
	int run = 1; 
	while (run)
	{
		printf("문자입력(종료:q) :");
		char c = _getch();
		if (c == 'q')
			run = 0;
		else
			printf("Hello: %c\n", c);
	}
}
```