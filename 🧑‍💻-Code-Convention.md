## Naming Convention
### 변수 
함수 매개 변수 및 지역 변수, 전역 변수에 `camelCase`를 사용합니다.
```C#
int attackSpeed = 1;
```

### 상수
필드와 지역 상수 모두 상수 이름에 `PascalCase`를 사용합니다.
```C#
const int MovementSpeed = 3;
```

### 클래스와 함수
클래스 이름과 함수 이름에는 `PascalCase`를 사용합니다.
```C#
public class DataService
{

}
```

### 프라이빗
프라이빗 인스턴스 필드는 밑줄(_)로 시작하고 나머지 텍스트는 `camelCased`입니다.
```C#
public class DataService
{
    private IWorkerQueue _workerQueue;
}
```

### 파일
파일 이름에는 `snake_case`를 사용합니다

### 오브젝트
오브젝트 이름은 `PascalCase`를 사용합니다.   
<br>
![image](https://github.com/user-attachments/assets/9184ac33-9f70-4005-9b1f-089a247bf3ea)


<br><br>
## Annotation Convention
주석은 해당 코드 위에 작성합니다. 모든 주석은 `//`으로 작성합니다.
```C#
// 만약 index가 0보다 크다면
// 주석이 두 줄인 경우
if(index > 0)
{
    return;
}
```
<br><br>
## Bracket Convention
괄호의 앞,뒤는 여백이 없으며, 중괄호의 경우 BSD 스타일로 작성합니다.
```C#
if(index > 0)
{
    return;
}
```
<br><br>
## Spacing Convention
### 콜론 & 세미콜론
여백 없이 붙여 작성합니다.
```C#
switch(true){
    case 1:
    return;
}
```

### 콤마, 연산자
콤마의 경우 앞은 붙여쓰되 뒤는 띄어쓰고, 연산자의 경우 앞,뒤 모두 띄어씁니다.
```C#
int a, b, c;
a += b;
int a = 1;
```
<br><br>
## Other Convention
- 들여쓰기는 스페이스 4칸을 사용하며, tab을 이용합니다.
- 줄 바꿈은 2중 이상 존재해서는 안됩니다.
- Magic Number(코드에서 숫자를 직접 사용하는 경우)를 지양합니다.
