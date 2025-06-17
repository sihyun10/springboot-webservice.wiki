## 구글 로그인 연동하기  

<img width="1217" alt="image" src="https://github.com/user-attachments/assets/83072c6e-807b-4eac-b891-4fcc125ff639" />

본인의 계정을 선택하면 로그인 과정이 진행된다.  

<img width="1510" alt="image" src="https://github.com/user-attachments/assets/707709c1-da78-43a8-b9f2-0dedae1c1992" />

로그인이 성공하면 다음과 같이 구글 계정에 등록된 이름이 화면에 노출되는 것을 확인할 수 있다.  

<img width="999" alt="image" src="https://github.com/user-attachments/assets/e56e5694-20ae-4c49-83dd-4141f2d34340" />

```
SELECT email, name, picture, role FROM USERS
```

회원가입이 잘 되어있는지 확인하기 위해 `USERS` 테이블을 확인해보았더니   
데이터베이스에 정상적으로 회원정보가 들어간 것을 확인할 수 있었다.  

---

### 권한 관리 체크  

현재 로그인된 사용자의 권한은 **GUEST**이다.  
이 상태에서는 `posts` 기능을 전혀 쓸 수 없다.  

<img width="558" alt="image" src="https://github.com/user-attachments/assets/11516b10-5720-4031-83f5-1698120caa92" />

<img width="798" alt="image" src="https://github.com/user-attachments/assets/13aa7460-ad61-4fc9-bdb9-4a0d69400606" />

글쓰기를 진행하면 다음과 같이 `403`(권한 거부) 에러가 발생한 것을 볼 수 있다.  

권한을 변경해서 다시 시도!  

`h2-console`로 가서 사용자의 `role`을 `USER`로 변경한다.  

<br>

<img width="793" alt="image" src="https://github.com/user-attachments/assets/581908b8-8622-4b62-bb2e-6a7ad5b456f7" />

```
SELECT email, name, picture, role FROM USERS;

UPDATE USERS SET role = 'USER';
```

위와 같이 작성하면 된다.  

세션에는 이미 GUEST인 정보로 저장되어있어 로그아웃한 후에 다시 로그인하여   
세션 정보를 최신 정보로 갱신한 후에 글 등록을 한다.  
그럼 다음과 같이 정상적으로 글이 등록되는 것을 확인할 수 있다.  

<img width="1011" alt="image" src="https://github.com/user-attachments/assets/6ee494d0-8d0a-4659-afa1-b6db01ab0bc0" />

<img width="1260" alt="image" src="https://github.com/user-attachments/assets/8485a088-1755-4c18-80bb-8ab473385f07" />

---

여기까지 기본적인 구글 로그인, 로그아웃, 회원가입, 권한관리 기능이 모두 구현되었다.  