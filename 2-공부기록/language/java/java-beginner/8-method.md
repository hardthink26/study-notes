## 1. 하나의 일을 하는 코드 묶음, 메서드 

### 메서드란?
- 특정 작업을 수행하는 코드의 묶음으로, 프로그램을 더 간결하고 체계적으로 만들어주는 도구입니다. 
### 메서드 만들기: 정의와 호출
- 메서드 정의(definition)
- 메서드 호출(call) 
```java
package chap_08;  
  
public class _01_Method {  
    public static void sayHello(){  
        System.out.println("안녕하세요? 메서드입니다.");  
    }  
    public static void main(String[] args){  
        System.out.println("메서드 호출 전");  
        sayHello();  
        System.out.println("메서드 호출 후");  
    }  
}
```

### 한 번 만들어 계속 사용하기 
- 메서드의 장점은 재사용 가능입니다. 

## 2. 메서드에 생명을 불어넣는 전달값

### 메서드에 값 하나 전달하기 
- 값을 전달하려면 메서드가 외부로부터 값을 받을 수 있는 통로가 필요합니다. 이 통로 역할을 하는 것이 **매개변수**입니다. 
```java
package chap_08;  
  
public class _02_Parameter {  
    public static void power(int number){  
        int result = number * number;  
        System.out.println(number + "의 제곱은 " + result + "입니다.");  
    }  
    public static void main(String[] args){  
        power(2);  
        power(3);  
    }  
}
```

### 매서드에 여러 값 전달하기 
```java
package chap_08;  
  
public class _02_Parameter {  
    public static void power(int number, int exponent){  
        int result = 1;  
        for (int i = 0; i < exponent; i++) {  
            result *= number;  
        }  
        System.out.println(number + "의 " + exponent + "승은 " + result +"입니다.");  
    }  
    public static void main(String[] args){  
        power(2, 3);  
        power(3, 0);   
    }  
}
```

## 3. 값을 반환하는 메서드 
### 반환값이 있는 메서드 만들기 
```java
package chap_08;  
  
public class _03_Return {  
    public static String getPhoneNumber(){  
        String phoneNumber = " 02-1234-5678 ";  
        return phoneNumber;  
    }  
    public static void main(String[] args){  
        String contactNumber = getPhoneNumber();  
        System.out.println("호텔 전화번호: " + contactNumber);  
    }  
}
```
- 반환값이 있는 메서드는 결과를 직접 출력하는 것에 더해 값을 변수에 저장해 여러 번 사용하거나 다른 계산이나 조건 판단의 재료로 사용할 수 있습니다. 

### 더 간단하게 반환하고 사용하기 
- 값 바로 반환하기 
```java
package chap_08;  
  
public class _03_Return {  
        public static String getAddress(){  
            return "서울시 어딘가";  
        }  
        public static void main(String[] args){  
            String address = getAddress();  
            System.out.println("호텔주소: " + address);  
  
        }  
    }
```
- 변수없이 반환값 바로 사용하기 
```java
package chap_08;  
  
public class _03_Return {  
        public static String getActivities(){  
            return "볼링장, 탁구장, 노래방";  
        }  
        public static void main(String[] args){  
            System.out.println("호텔 엑티비티: " + getActivities());  
        }  
    }
```

- **값을 여러 번 사용할 때**: 메서드의 반환값을 변수에 저장해두고, 필요할 때마다 변수를 사용합니다.
- **값을 한 번만 사용할 때**: 변수를 만들지 말고, System.out.println()처럼 바로 사용 

## 4. 전달값과 반환값이 있는 메서드 
### 숫자를 받아 제곱을 반환하기
```java
package chap_08;  
  
public class _03_Return {  
    public static int getPower(int number){  
        int result = number * number;  
        return result;  
    }  
    public static void main(String[] args){  
        int retval = getPower(2);  
        System.out.println(retval);  
        retval = getPower(3);  
        System.out.println(retval);  
    }  
    }
```
### 숫자 2개로 거듭제곱하기
```java
package chap_08;  
  
public class _03_Return {  
    public static int getPowerByExp(int number, int exponent){  
        int result = 1 ;  
        for (int i = 0; i < exponent; i++) {  
            result *= number;  
        }  
        return result;  
    }  
    public static void main(String[] args){  
        int retVal = getPowerByExp(3, 3);  
        System.out.println(retVal);  
        System.out.println(getPowerByExp(2, 4));  
    }  
    }
```

### Note!
- 어떤 값을 계산해서 가져오는 역할을 하는 메서드는 이름 앞에 get을 붙이는 경우가 많습니다. 

## 5. 같은 이름으로 다양한 작업을 하는 메서드 오버로딩
- 메서드 오버로딩을 사용하면 하나의 이름으로 다양한 상황에 대응하는 메서드를 만들 수 있습니다. 

### 같은 이름의 메서드 여러 개 정의하기 
- 가능 조건
	- 전달값의 종류(자료형)가 다를 때 
	- 전달값의 개수가 다를 때 

### 전달값의 종류가 다를 때 
```java
package chap_08;  
  
public class _03_Return {  
    public static int getPower(int number){  
        return number * number;  
    }  
    public static int getPower(String strNumber){  
        int number = Integer.parseInt(strNumber);  
        return number * number;  
    }  
    public static void main(String[] args){  
        System.out.println(getPower(3));  
        System.out.println(getPower("3"));  
    }  
    }
```
### Note
- Integer.parseInt()
	- 문자열로 된 숫자를 정수값으로 변환해주는 메서드입니다. 

### 전달값의 개수가 다를 때 
```java
package chap_08;  
  
public class _03_Return {  
    public static int getPower(int number){  
        return number * number;  
    }  
    public static int getPower(int number, int exponent){  
        int result = 1;  
        for (int i = 0; i < exponent; i++) {  
            result *= number;  
        }  
        return result;  
    }  
    public static void main(String[] args){  
        System.out.println(getPower(3));  
        System.out.println(getPower(3, 3));  
    }  
    }
```
- 메서드 오버로딩을 사용하면 같은 기능을 하나의 이름으로 통일할 수 있으므로 메서드의 목적을 쉽게 파악하고 코드를 더욱 직관적으로 사용할 수 있습니다. 
### 메서드 오버로딩 사용 규칙
- **반환형만 다른 경우는 오버로딩으로 인정되지 않는다!!!**
```java
package chap_08;  
  
public class _03_Return {  
    public static int getPower(int number){  
        return number * number;  
    }  
    public static double getPower(int number){  
    return number * number;  
    }  
}
```
- 메서드 오버로딩에서 자바가 메서드를 구분하는 기준은 메서드 이름과 전달값(종류, 개수)이며, 반환형은 포함되지 않습니다. 

## 6. 메서드가 필요한 이유
- 메서드를 사용하면 코드가 간결해지는 것 뿐 아니라 유지보수가 휠씬 쉬워집니다. 

## 7.변수의 사용범위 
- 변수는 선언된 위치에 따라 사용할 수 있는 범위가 정해져 있습니다. 이 범위를 스코프라고 합니다. 

### 지역 변수의 사용 범위 
- 메서드나 반복문처럼 특정 중괄호 블록 안에 선언한 변수는 그 블록 안에서만 사용할 수 있습니다. 
	- 이처럼 제한된 범위에서만 사용할 수 있는 변수를 지역 변수라고 합니다. 

### 중괄호가 만드는 새로운 스코프 
- for문이나 단순한 중괄호 자체도 새로운 스코프를 생성합니다. 

### 안쪽 스코프와 바깥쪽 스코프와의 관계
- 안쪽 스코프에서는 바깥쪽 스코프를 사용할 수 있지만, 바깥쪽 스코프에서 안쪽은 사용 불가 !!! 

## 8. 프로그램의 시작점, main 메서드 
### main 메서드의 역할 
- main 메서드는 자바에서 특별한 역할을 맡도록 약속된 메서드입니다. 
- 자바 프로그램이 시작될 때 가장 먼저 호출되는 프로그램의 시작점(entry point)역할을 합니다. 
- 구성 요소 분석 
	- public static void
		- 프로그램 실행을 위해 필요한 약속된 형태 
	- main
		- 메서드의 이름입니다. 자바는 이 이름을 기준으로 시작점을 찾기 때문에 다른 이름으로 바꾸면 안됩니다. 
	- String[] args
		- 프로그램을 실행할 때 외부에서 문자열 값을 전달받는 통로입니다. 
### 프로그램을 실행할 때 값 전달하기
