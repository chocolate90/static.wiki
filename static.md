### static 

* static 제한자는 변수, 메서드에 적용되는 자바의 키워드다.
* static 메서드나 변수는 해당 클래스의 객체 없이도 참조할 수 있다.
* static 블록안에는 static 변수만 사용해야 하고 static 메서드만 호출할 수 있다.
* static 제한자는 지정된 변수와 메서드를 객체와 무관하게 만들어 주기 때문에   
  this를 가질 수 없다.
* static 메서드는 non-static 메서드로 오버라이딩 될 수 없다.
* static에 단순히 {} 을 사용한 경우에는 정적 초기화자라고 부르며   
  static 변수를 초기화 하는 역할을 가지고 클래스가 로딩될 때 main() 메서드가   
  있더라도 그보다 앞서 딱 한번 실행된다.

* 라이브러리 클래스
```
package static_.basic;

public class Calculator {

	/*
	 * 계산기마다 색깔이나 결과값은 다르기 떄문에 일반 멤버변수가 된다.
	 * 반면에
	 * 계산기마다 원주율은 동일하기 때문에 static으로 선언하는게 좋다.  
	 */
	
	private int result;
	private String color;
	
	public static double pi = 3.14; // 어디서나 굳이 객체를 만들지 않고 사용할 수 있는 장점이 있다.
	
	/*
	 * 일반 멤버변수를 참조하고 있는 메서드는 static으로 선언하면 안된다. 
	 */
	
	public void setColor(String color) {
		this.color = color;
	}
	
	public String getColor() {
		return color;
	}
	
	// result에 누적하는 add() 
	
	public void add(int a) {
		result += a;
	}
	
	public int getResult() {
		return result;
	}
	
	/*
	 *  메서드 내부에서 일반 멤버변수를 쓰지 않고,
	 *  범용성 있게 사용하는 메서드는 static 키워드를 쓰는 편이 좋다.
	 */
	
	public static double areaCircle(int r) {
		return pi * r * r;
	}
	
	public static double areaRect(int side) {
		return side * side;
	}

	
}

```

* 메인클래스
```
package static_.basic;

import java.util.Arrays;
import java.util.Scanner;

public class CalculatorMain {

	public static void main(String[] args) {
		
		/*
		 *  1. 계산기 두개를 만들고 각각 색상을 지정.
		 *  2. 계산기 색상을 확인 하세요.
		 *  3. result 값을 받환받는 getResult()를 생성
		 *  4. pi와 circle() 메서드를 이용해서 원의 넓이를 구하시오.
		 */
		
		Calculator c = new Calculator();
		Calculator c1 = new Calculator();
		
		c.setColor("하늘색");
		System.out.println("c 계산기의 색상:" + c.getColor());
		
		c1.setColor("흰색");
		System.out.println("c1 계산기의 색상:" + c1.getColor());
		
		c.add(5);
		System.out.println(c.getResult());
		c.add(10);
		System.out.println(c.getResult());

		System.out.println("원의 넓이:" + Calculator.pi * 4 * 4);
		System.out.println("원의 넓이:" + Calculator.areaCircle(5));
		
		
		// 
		
		int[] arr = {1, 2, 3};
		System.out.println(ArrayPrint.printArray(arr));
		
		Arrays.toString(arr); 
		
		
		
	}
}

```