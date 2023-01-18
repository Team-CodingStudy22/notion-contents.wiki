# #1. 자료구조와 알고리즘 / #2. 순환 - 현지

# 1. 자료구조와 알고리즘

- 자료구조와 알고리즘의 개념을 이해한다.
- 추상 자료형 도입의 필요를 이해한다.
- 시간 복잡도의 개념을 이해한다.
- 빅오 표기법에 의한 알고리즘 분석 기법을 이해한다.
- 자료구조 표기법을 이해한다.

## 1-1. 자료구조와 알고리즘

프로그램 = 자료구조 + 알고리즘 

자료구조 정의 : 프로그램에서 자료들을 정리하여 보관하는 여러 구조들 

알고리즘 정의 : 컴퓨터가 수행하여야 할 단계적인 절차를 자세히 기술한 것 

- 입력 : 0개 이상
- 출력 : 1개 이상
- 명백성 : 모호X
- 유한성 : 반드시 종료
- 유효성 : 실행 가능한 연산

알고리즘 기술 방법

- 자연어 (한글, 영어)
- 흐름도 flowchart
- 의사코드 pseudo-code
- 프로그래밍 언어

<aside>
❓ 1. 문제를 풀기 위한 단계적인 절차는 **알고리즘**이다.                                                                              2. 알고리즘을 기술하기 위한 방법에는 자연어, 흐름도, **의사코드**, 프로그래밍 언어가 있다.                3. 알고리즘이 되기 위한 조건이 아닌 것은? a. 출력 b. 명백성 c. 유효성 **d. 반복성**

</aside>

## 1-2. 추상 자료형

추상화 : 어떤 시스템의 간략화된 기술 또는 명세, 핵심 구조와 동작에 집중. 

- 연산의 이름, 매개 변수, 반환형은 정의 O
- 연산을 구현하는 구체적인 코드는 정의 X
- 전체 프로그램을 변경 가능성이 있는 구현의 세부사항으로부터 보호 → 정보 은닉 ADT

<aside>
❓ 1. 자료형은 객체(object)와 이 객체간의 **연산자(operation)**의 집합으로 정의된다.                              2. **추상** 자료형(abstract data type)은 객체와 연산들의 명세가 구현으로부터 분리된 자료형을 말한다.                                                                                                                                               3. Nat_No 추상 자료형에 is_greater(x,y) 연산을 추가하여 보자.

</aside>

```kotlin
Nat_Number is_greater(x,y)   ::= if(x=<y) return y        
																 else return x
```

## 1-3. 알고리즘의 성능 분석

- 수행시간 측정방법
    - clock() 함수 이용
        
        호출 프로세스에 의하여 사용된 CPU 시간을 계산한다. 
        
        - 알고리즘 구현의 부담
        - 똑같은 하드웨어를 사용해야만 함
        - 사용한 소프트웨어 환경 동일
    - time() 함수 이용
        
        초 단위로 측정된 시간 반환 
        
- 알고리즘의 복잡도 분석방법
    
    구현하지 않고서도 효율성 따져보기 가능 
    
    - 시간 복잡도(time complexity) ← 주로 이걸 말함
        
        알고리즘을 이루고 있는 연산들이 몇 번이나 수행되는가 
        
        - 함수 : T(n)
    - 공간 복잡도(space complexity)
- 빅오표기법
    
    차수가 가장 큰 항이 가장 큰 영향을 미친다. 
    
    - f(n) = O()
    - log n은 없애버리면 안 된다.
    
    `O(1)` < `O(log n)` < `O(n)` < `O(n log n)` < `O(n^2)` < `O(2^n)` < `O(n!)`
    
    - 빅오메가, 빅세타 표기법

<aside>
❓ 1. 다음의 시간 복잡도 함수를 빅오 표기법으로 표시하라                                                                        (1) 9n^2 + 8n + 1 → O(n^2)                                                                                                                 (2) n! + 2^n → O(n!)                                                                                                                                              (3) n^2 + n log2 n + 1 → O(n^2)                                                                                                        (4) O(n^2)

</aside>


# 2. 순환

- 순환의 개념을 이해한다.
- 순환 알고리즘의 구조를 이해한다.
- 순환 호출 사용 시 주의점을 이해한다.
- 순환 호출 응용력을 배양한다.

## 2-1. 순환의 소개

프로그래밍 언어에서 되풀이하는 방법 : 반복, 순환 

- 분할정복 이용

<aside>
❓ 1. 다음과 같은 함수를 sub(10)으로 호출하는 경우에 어떤 값이 반환되는가? **22**                      2. 위의 함수를 반복기법을 이용하여 반복 함수로 다시 작성하시오.

</aside>

```c
result = 0
for(int i=0; i<n; i+=3)
		result += i; 
```

## 2-2. 거듭제곱값 계산

<aside>
❓ 1. **64** 2. **X**

</aside>

## 2-3. 피보나치 수열의 계산

- 시간복잡도 : O(2^n)

## 2-4. 하노이탑 문제
그림 생략

# #3. 배열,구조체, 포인터 - 유빈
# 1. 배열

## 3-1. 배열의 개념

<인덱스, 값> 의 쌍으로 이루어진 집합

## 3-2. 1차원 배열 - **배열 ADT의 연산**

Create 연산 `int list[6];`

Set 연산 `list[0] = 100;`

Get 연산 `value = list[0];`

## 3-3. 2차원 배열

가로줄을 행(row) 세로줄을 열(column)이라고 한다. 

`ex) int list[3][5]`

## Quiz

73p. 

01. 위와 같이 create, set, get연산으로 이루어져 있다.

02. base + 5*sizeof(int)

75p.

01.

```c
typedef struct {
	int x, y;
} Point;
```

02. Point p1, p2;

03. Point p1={1,2}; Point p2 = {9,8};

04. get_distance(Point p1, Point p2) {

# 2. 구조체

## 2-1. 구조체의 개념

타입이 다른 데이터를 묶는 방법.

```c
typedef studentTag {
	char name[10]; // 문자배열로 된 이름
	int age; // 나이를 나타내는 정수값
	double gpa; // 평균평점을 나타내는 실수값
} student;
```

배열의 응용: 다항식 / 희소행렬

# 3. 포인터

### & 연산자 - 주소 연산자

변수의 주소를 추출하는 연산자. 포인터가 특정한 변수를 가르키게 하려면 주소를 &연산자로 추출하여 대입한다.

### * 연산자 - 간접참조 연산자 (= 역참조 연산자)

포인터가 가리키는 장소에 값을 저장하는 연산자.

# 4. 동적 메모리 할당

```c
int *p;
p = (int *)malloc(sizeof(int)); // 1. 동적 메모리 할당
*p = 1000; // 2. 동적 메모리 사용
free(p); // 3. 동적 메모리 반납
```

# #4. 스택 - 현정
# 스택 정의

### 스택이란?

- 쌓아놓은 더미.
- 후입선출(LIFO) - 최근에 들어온게 가장 먼저 나감
- 구조 : **스택상단 (top)** , 스택하단, 요소

### 배열을 이용한 스택 구현

- 1차원 배열 stack[]로 이루어졌다.
- 가장 최근에 입력 되었던 자료를 top(변수) 이 가르킨다.
- 가장 먼저 들어온 요소 : stack[0] 에 저장
- 가장 최근에 들어온 요소 : stack[top] 에 저장

# 스택 연산

- **create(size)**

: 최대 크기 size 만큼 공백 스택 생성

: 구조체 배열을 이용하여 스택을 생성

: 배열의 요소를 element 타입으로 선언  

```c
typedef int element; // int 타입을 element 로 !
typedef struct {
	element data[MAX_STACK_SIZE]; // 배열의 요소는 element 타입으로 선언
	int top;
} StackType;
```

- **init()**

: 스택 초기화

: 스택은 top 이 -1 인 상태로 초기화

```c
void init(StackType* s)
{
	s->top = -1;
}
```

- **is_full()**

 : 포화상태 검사

: 스택의 top 이 MAX_STACK_SIZE -1 만큼에 도달하면 true (1) 을 return → 포화 상태

```c
int is_full(StackType* s)
{
	return (s->top == (MAX_STACK_SIZE - 1));
}
```

- **is_empty()**

: 공백상태 검사

: 스택의 top이 -1 에 있으면 true(1)을 return → 공백상태

```c
int is_empty(StackType* s)
{
	return (s->top == -1);
}
```

- **push()**

: 데이터(item) 추가

: 스택이 포화 상태가 아니라면 ! → 스택의 top 을 하나 증가시켜서 item 을 추가시킨다.

```c
void push(StackType* s, element item)
{
	if (is_full(s)) { // 스택이 포화상태인지 확인 먼저 하기
		fprintf(stderr, "스택 포화상태\n");
		return;
	}
	else
		s->data[++(s->top)] = item; // top 증가 -> item 추가
}
```

- **pop()**

: 데이터 삭제 후 반환

: 스택이 공백 상태가 아니라면 ! → 스택의 top 값을 return 하고 → top 을 하나 감소 시킨다(스택 값을 삭제한다)

```c
element pop(StackType* s)
{
	if (is_empty(s)) { // 스택이 공백상태인지 확인 먼저 하기
		fprintf(stderr, "스택 공백상태\n");
		exit(1);
	}
	else
		return s->data[(s->top)--]; // return 먼저 -> top 감소
}
```

- **peek()**

: 삭제하지 않고 반환만(보기만 함)

: 스택이 공백 상태가 아니라면! → 스택의 top 값을 return 한다. (삭제는 하지 않는다)

```c
element peek(StackType* s)
{
	if (is_empty(s)) { // 스택이 공백상태인지 확인 먼저 하기
		fprintf(stderr, "스택 공백상태\n");
		exit(1);
	}
	else
		return s->data[s->top]; // top 값 return
}
```

# 스택 응용 1 - 괄호 검사

### 조건

1. 왼쪽 괄호의 개수 == 오른쪽 괄호의 개수
2. 같은 괄호에서 왼쪽 괄호는 오른쪽 괄보보다 먼저 나와야한다
3. 괄호 사이에는 포함 관계만 존재

### 알고리즘

1. 문자열 조사 중에 왼쪽 괄호를 만나면 ! → 스택에 삽입 !
2. 오른쪽 괄호를 만나면 ! 
    1. 스택이 비어있다면! → 조건 1, 2 위배 → 괄호의 짝이 맞지 않으면 조건 3 도 위배
    2. 스택이 비어있지 않다면 ! → 스택의 top 에 있는 괄호를 pop → 오른쪽 괄호와 짝이 맞는지 검사
3. 마지막 괄호까지 조사한 후 !
    1. 스택에 괄호가 남아 있으면 → 조건 1 위배 : 0(false) 반환 
    2. 스택에 괄호가 남아 있지 않으면 → 1(true) 반환 
    

### 코드

: 위의 스택 연산 함수가 필요한 코드

: check_matching →  괄호 검사 코드

: main 함수 

```c
int check_matching(const char *in) {
StackType s;

char ch, open_ch;
int i, n = strlen(in);      // n= 문자열의 길이
init_stack(&s);             // 스택의 초기화

for (i = 0; i < n; i++) { 
	ch = in[i];              // ch = 다음 문자
	switch (ch) { 
		case '(': case '[': case '{': // 왼쪽 괄호 case
				push(&s, ch); // 우선 스택에 집어넣는다
				break;
		case ')': case ']': case '}': // 오른쪽 괄호 case 
							if (is_empty(&s)) return 0; // 스택이 비어있으면(왼쪽괄호가 없으면) 거짓 
						else { 
								open_ch = pop(&s); // 스택의 top 꺼 저장
								if ((open_ch == '(' && ch != ')') ||
										(open_ch == '[' && ch != ']') || 
										(open_ch == '{' && ch != '}')) { // 괄호가 짝이 맞는지 확인
										return 0; // 짝이 틀리면 거짓 
								}
								break;
						}
		  }
	if (!is_empty(&s)) return 0; // 스택에 남아있으면 오류
	return 1;
}
```

```c
int main(void) {
	char *p = "{ A[(i+1)]=0; }";

	if (check_matching(p) == 1)
		printf("%s 괄호검사성공\n", p);
	else
		printf("%s 괄호검사실패\n", p); 
	
	return 0;
}
```

# 스택 응용 2 - 후위 표기식 계산

### 후위 표기식 계산 방법

1. 수식을 왼쪽에서 오른쪽으로 읽는다.
2.  피연산자이면 스택에 저장, 연산자 이면 필요한 수 만큼의 피연산자를 스택에서 꺼내 연산 실행한다.
3.  연산 결과를 스택에 저장 하며 계속 연산을 실행 한다.
    
    ![스크린샷 2022-10-11 11.53.41.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/10dceae0-10f3-4006-b3e1-8225107f2c4f/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-10-11_11.53.41.png)
    

### 알고리즘

1. 스택 생성 후 초기화
2. 후위 표기식 항목을 하나씩 꺼내서 반복문을 거친다.
    1. 항목이 피연산자 → 스택에 push
    2. 항복이 연산자 → 스택에서 두 개의 피연산자를 pop → 연산자와 계산 → 계산 결과를 push
3. 마지막 결과를  반환

### 코드

: 스택 기본 코드 추가하기 ! 

: element 타입은 char 로 !  →  typedef char element

: 후위 표기 수식 계산 함수 eval 

```c
int eval(char exp[])
{
	int op1, op2, value, i = 0; // op1 (피연산자1) , op2 (피연산자2)
	int len = strlen(exp); 
	char ch;

	StackType s;
	init_stack(&s); // 초기화

	for (i = 0; i<len; i++) {
			ch = exp[i]; 
			if (ch != '+' && ch != '-' && ch != '*' && ch != '/') { // 연산자가 아니라면
			value = ch - '0'; // 입력이 피연산자이면 -> '0' 만큼 빼고 
			push(&s, value); // 스택에 넣는다 
		}
		else { //연산자이면 피연산자를 스택에서 제거 
				op2 = pop(&s); // 스택에서 피연산자2 제거
				op1 = pop(&s); // 스택에서 피연산자1 제거 
				switch (ch) { //연산을 수행하고 스택에 저장
				case '+': push(&s, op1 + op2); break;
				case '-': push(&s, op1 - op2); break; 
				case '*': push(&s, op1 * op2); break; 
				case '/': push(&s, op1 / op2); break;
				}
		 } 
	}
	return pop(&s); // final 결과 pop ! 
}
```

: main 함수

```c
int main(void) 
{
	int result;
	printf("후위표기식은 82/3-32*+\n"); 
	result = eval("82/3-32*+"); 
	printf("결과값은 %d\n", result);
	
	return 0;
}
```

# 스택 응용 2-1 - 중위표기식을 후위표기식으로 바꾸기

: 피연산자의 순서는 동일하지만 연산자 순서는 다르다 ! (우선 순위 순서)

: 연산자만 스택에 저장했다가 출력하기 

### 알고리즘

1. 스택 생성 후 초기화
2. 문자열(중위표기식)의 문자를 하나씩 불러온 후 4가지 경우로 분류 !
    1. 연산자의 경우, 연산자 우선순위를 확인 → 우선순위가 더 크거나 같으면 출력
    2. 왼쪽 괄호 경우, 스택에 push
    3. 오른쪽 괄호 경우, 왼쪽괄호를 스택에서 찾는다
    4. 피연산자 경우, 스택에 넣지않고 출력한다.
3. 문자열은 끝났는데 스택이 공백이 아니면 다 출력한다.

### 코드

: 스택 기본 코드 추가하기 ! 

: element 타입은 char 로 !  →  typedef char element

: 연산자의 우선순위 반환하는 함수 prec

```c
int prec(char op)
{
	switch (op) {
	case '(': case ')': return 0; 
	case '+': case '-': return 1;  
	case '*': case '/': return 2; // 우선순위 가장 높음
	}
	return -1;
}
```

: 중위 표기 수식 → 후위 표기 수식 함수 infix_to_postfix

```c
void infix_to_postfix(char exp[])
{
	int i = 0;
	char ch, top_op;
	int len = strlen(exp); 
	StackType s;

	init_stack(&s);   // 스택 초기화
 	for (i = 0; i<len; i++) {
						ch = exp[i];
						switch (ch) {
						case '+': case '-': case '*': case '/': // 연산자

									// 스택에 있는 연산자의 우선순위가 더 크거나 같으면 출력
									 while (!is_empty(&s) && (prec(ch) <= prec(peek(&s))))
													printf("%c", pop(&s)); 
										push(&s, ch); // ch는 push 
										break;
						case '(': // 왼쪽 괄호  
										push(&s, ch); // 스택에 push
										break;
						case ')': //오른쪽 괄호
											top_op = pop(&s); // top꺼 꺼내서 저장
											// 왼쪽 괄호를 만날때까지 출력 
											while (top_op != '(') {
													printf("%c", top_op); 
													top_op = pop(&s);
											} 
											break;
						default: // 피연산자
										printf("%c", ch); // 피연산자는 출력
										break;
					  }
			}
			while(!is_empty(&s)) // 문자열이 끝나면, 스택에 저장된(남은) 연산자들 출력
						printf("%c", pop(&s));
}
```

: main 함수

```c
int main(void) {
		char *s = "(2+3)*4+9";
		printf("중위표시수식 %s \n", s); 
		printf("후위표시수식 "); 
		infix_to_postfix(s); 
		printf("\n");
		return 0; 
}
```

# 스택 응용 3 - 미로탐색문제

: 되돌아가는 상황을 고려한 문제

: 현재의 위치에서 가능한 방향 모두를 스택에 저장 → 막다른 길을 만나면 스택에서 다른 위치(다음위치) 꺼내기

![스크린샷 2022-10-11 12.39.47.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/284601cc-dd4b-40fc-b044-93c2b8f2f8e2/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-10-11_12.39.47.png)

### 알고리즘

1. 스택 초기화, 현재 생쥐의 위치 초기화 
2. 현재의 위치가 출구가 아니면 반복문 실행
    1. 현재 위치 = 방문 한 것(방문자리는 체크하기)
    2. 현재 위치의 위, 아래, 왼쪽, 오른쪽 위치가 아직 방문하지 않았고 갈 수 있으면 → 스택에 위치를 push
        1. 출구에 오지 못했는데 갈길이 없으면 ( 스택이 비어있다면 ) → 실패
        2. 스택에서 하나의 위치를 꺼내어 다른 방향을 현재위치로 만든다
3. 현재위치 == 출구 이면, 미로탈출 성공 ! 

### 코드

: 스택 기본 코드 추가하기 ! 

: element 타입은

```c
typedef struct {
	short r;
	short c;
} element;
```

: 현재위치와 미로, 출구 초기화

: 1 은 벽, 0 은 길을 의미

```c
element here = {1, 0}, entry = {1, 0}; // element 형태 이므로 구조체이다

char maze[MAZE_SIZE][MAZE_SIZE] = {
{ '1', '1', '1', '1', '1', '1' },
{ 'e', '0', '1', '0', '0', '1' }, 
{ '1', '0', '0', '0', '1', '1' }, 
{ '1', '0', '1', '0', '1', '1' }, 
{ '1', '0', '1', '0', '0', 'x' }, 
{ '1', '1', '1', '1', '1', '1' }, 
};
```

: 위치를 스택에 삽입 → push_loc 함수

```c
void push_loc(StackType *s, int r, int c)
 {
		if (r < 0 || c < 0) return; // 음수일 경우
		if(maze[r][c] != '1' && maze[r][c] != '.') { // 벽이나, 방문했던 곳이 아니라면
					element tmp;
					tmp.r = r;
					tmp.c = c; 
					push(s, tmp); // 스택에 push
		} 
}
```

: 미로를 화면에 출력 

```c
void maze_print(char maze[MAZE_SIZE][MAZE_SIZE])
{
		printf("\n");
		for (int r = 0; r < MAZE_SIZE; r++) {
								for (int c = 0; c < MAZE_SIZE; c++) { 
														printf("%c", maze[r][c]);
								}
								printf("\n");
			  }
}
```

: main 함수

```c
int main(void) 
{
		int r, c; 
		StackType s;

		init_stack(&s);
		here = entry; // 현재위치 here
		while (maze[here.r][here.c] != 'x') { // 현재위치가 출구(x)가 아닐 때
				r = here.r;
				c = here.c;
				maze[r][c] = '.'; // 현재 위치는 방문한 것으로 표시 (방문 표시 '.')
				maze_print(maze); 
				
				//스택에 위치 후보지 담기
				push_loc(&s, r - 1, c)); // 위
				push_loc(&s, r + 1, c)); // 아래
				push_loc(&s, r, c - 1)); // 왼쪽
				push_loc(&s, r, c + 1)); // 오른쪽
				
				if (is_empty(&s)) { // 갈 후보지가 없으면 (스택이 비어있으면) -> 실패
									printf("실패\n");
									return;
				}
				else 
							here = pop(&s);
		}
		printf("성공\n");
		return 0;
}
```

#  #5. 큐 - 소망
## 연습 문제p.172
1. 

int get_Count(&QueueType q) {
if (q->front <= q->rear)
return q->rear - q->front;
else
return MAX_QUEUE_SIZE - (q->front - q->rear);
}

9.

#include<stdio.h>

#define MAX_SIZE 100

typedef struct Stacktype {
int stack[MAX_SIZE];
int top;
};

void Stack_init(Stacktype* s) {
s->top = -1;
}

void Stack_push(Stacktype* s, int item) {
s->stack[++(s->top)] = item;
return;
}

bool is_empty(Stacktype* s) {
return s->top == -1;
}

int Stack_pop(Stacktype* s) {
int t = s->stack[s->top];
s->stack[s->top] = 0;
s->top--;
return t;
}

typedef struct Queuetype {
Stacktype s1, s2;
};

void Queue_init(Queuetype* q) {
q->s1.top = -1;
q->s2.top = -1;
}

void Queue_push(Queuetype* q, int item) {
Stack_push(&(q->s1), item);
return;
}

int Queue_pop(Queuetype* q) {
if (is_empty(&(q->s2))) {
while (!is_empty(&(q->s1))) {
Stack_push(&(q->s2), Stack_pop(&(q->s1)));
}
}
return 	Stack_pop(&(q->s2));;
}

int main(void) {
Queuetype q;
Queue_init(&q);
Queue_push(&q, 5);
Queue_push(&q, 4);
Queue_push(&q, 3);
printf("%d\n", Queue_pop(&q));
printf("%d\n", Queue_pop(&q));
printf("%d\n", Queue_pop(&q));
}

10.

#include<stdio.h>
#include<stdlib.h>

#define QUEUE_MAX_SIZE 10
typedef int element;

typedef struct Queuetype {
element Queue[QUEUE_MAX_SIZE];
int front, rear;
};

void init(Queuetype* q) {
q->front = q->rear = 0;
return;
}

bool is_full(Queuetype* q) {
return ((q->rear + 1) % QUEUE_MAX_SIZE == q->front);
}

bool is_empty(Queuetype* q) {
return q->front == q->rear;
}

void push(Queuetype* q, element item) {
if (!is_full(q)) {
q->rear = (q->rear + 1) % QUEUE_MAX_SIZE;
q->Queue[q->rear] = item;
}
else {
fprintf(stderr, "메모리가 가득찼습니다.\n");
exit(1);
}
return;
}

element pop(Queuetype* q) {
if (is_empty(q)) {
fprintf(stderr, "메모리가 비어있습니다.\n");
exit(1);
}
else {
q->front = (q->front + 1) % QUEUE_MAX_SIZE;
return q->Queue[q->front];
}
}

int fibonachi(Queuetype* q, int n) {
if (n == 0)
return 0;
else if (n == 1)
return 1;

```
for (int i = 2; i <= n; i++) {
	int d = pop(q);
	push(q, d + q->Queue[q->rear]);
}
return q->Queue[q->rear];

```

}

int main(void) {
Queuetype q;
init(&q);
push(&q, 0);
push(&q, 1);
int n = 40;
printf("%d", fibonachi(&q, n));
}