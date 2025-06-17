## `SessionUser`
### 왜 User 클래스를 쓰지 않고 새로 만들어서 쓸까?   

만약 `User` 클래스를 그대로 사용한다면 다음과 같은 에러가 발생한다.  

> Failed to convert from type [java.lang.Object] to type [byte[]] for value 'springboot.domain.user.User@4a43d6'  

이는 세션에 저장하기 위해 `User` 클래스를 세션에 저장하려고 하니,  
`User` 클래스에 **직렬화를 구현하지 않았다**는 의미의 에러이다.  

그럼 오류를 해결하기 위해 `User` 클래스에 직렬화 코드를 넣으면 될까?  
그것에 대해선 생각해 볼 것이 많다.  

그 이유는 `User` 클래스가 **엔티티**이기 때문이다.  
엔티티 클래스에는 언제 다른 엔티티와 관계가 형성될지 모른다.  

예를들어, `@OneToMany`, `@ManyToMany` 등 자식 엔티티를 갖고 있다면  
직렬화 대상에 자식들까지 포함되니 **성능 이슈**, **부수 효과**가 발생할 확률이 높다.  

그래서 **직렬화 기능을 가진 세션 Dto**를 하나 추가로 만드는 것이 이후 운영 및 유지보수 때 많은 도움이 된다.  

---

### **SessionUser는 User를 감싸는 직렬화 가능한 클래스여야 한다**  

`User`를 직접 세션에 저장하면 문제가 생길 수 있다.  
따라서 `User` 엔티티 객체에서 필요한 정보만 꺼내어 별도의 클래스(`SessionUser`)에 담는 것을 **감싼다**(`wrap`)고 표현한다.  

```java
package springboot.config.auth.dto;

import lombok.Getter;
import springboot.domain.user.User;

import java.io.Serializable;

// SessionUser에는 인증된 사용자 정보만 필요하다.
// 그 외에 필요한 정보들은 없어서 name, email, picture만 필드로 선언한다.

@Getter
public class SessionUser implements Serializable {
    private String name;
    private String email;
    private String picture;

    public SessionUser(User user) {
        this.name = user.getName();
        this.email = user.getEmail();
        this.picture = user.getPicture();
    }
}
```  

위 코드처럼 `User`객체를 생성자에 넘겨주고, 필요한 정보만 뽑아서 `SessionUser`필드에 저장한다.  
즉, `SessionUser`는 `User`를 직접 저장하지 않고, `User`의 일부 정보를 복사해서 들고 있는 클래스이다.  

---

### 직렬화 가능한 클래스여야 한다 (`implements Serializable`)  

세션에 객체를 저장하려면, 그 객체가 **직렬화(Serializable)** 가능해야 한다.  
직렬화란? 객체를 파일이나 네트워크로 전송 가능한 이진 형식으로 바꾸는 것을 의미하며, 세션 저장 시 필수 조건이다!  

따라서 `SessionUser` 클래스는 반드시 `Serializable` 인터페이스를 구현해야한다.