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
