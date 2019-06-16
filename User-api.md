
## 회원가입

<br>
<table>
    <tr>
    	<td><b>메소드</b></td>
        <td><b>경로</b></td>
        <td><b>설명</b></td>
    </tr>
    <tr>
    	<td>POST</td>
        <td>student/auth/signUp</td>
        <td>사용자 회원가입</td>
    </tr>
</table>
<br>


- **요청 바디**

  ```json
  {
      "name" : "name",
      "username" : "username",
      "password" : "password",
      "email" : "eamil@sample.com"
  }
  ```

  <table>
  	<tr>
      	<td><b>필드이름</b></td>
          <td><b>설명</b></td>
      </tr>
      <tr>
      	<td>name</td>
          <td>사용자 이름</td>
      </tr>  
      <tr>
      	<td>username</td>
          <td>사용자 ID</td>
      </tr>  
      <tr>
      	<td>password</td>
          <td>시용자 비밀번호</td>
      </tr>  
      <tr>
      	<td>email</td>
          <td>사용자 이메일</td>
      </tr>  
  </table>
<br>
  

- **응답 바디**

  - 회원가입 성공

    ```json
    {
        "code": 201,
        "status": "Created",
        "message": "학생 생성 성공",
        "data": null
    }
    ```

    

  - 이미 등록된 ID

    ```json
    {
        "timestamp": "yyyy-MM-dd'T'HH:mm:ss.SSSZ",
        "status": 409,
        "error": "Conflict",
        "message": "{username} 은 이미 등록된 아이디입니다.",
        "path": "/student/auth/signUp"
    }
    ```

    

  - 비밀번호 강도가 약한 경우

    ```
    {
        "timestamp": "yyyy-MM-dd'T'HH:mm:ss.SSSZ",
        "status": 412,
        "error": "Precondition Failed",
        "message": "비밀번호 강도가 약합니다.",
        "path": "/student/auth/signUp"
    }
    ```

    

  - 이미 등록된 email

    ```json
    {
        "timestamp": "yyyy-MM-dd'T'HH:mm:ss.SSSZ",
        "status": 409,
        "error": "Conflict",
        "message": "{email} 은 이미 등록된 이메일입니다.",
        "path": "/student/auth/signUp"
    }
    ```
<br>




## 로그인


<br>
<table>
    <tr>
    	<td><b>메소드</b></td>
        <td><b>경로</b></td>
        <td><b>설명</b></td>
    </tr>
    <tr>
    	<td>POST</td>
        <td>student/auth/login</td>
        <td>사용자 로그인</td>
    </tr>
</table>
<br>


- **요청 바디**

  ```json
  {
  	"username" : "test1",
  	"password" : "test12345"
  }
  ```

  <table>
      <tr>
      	<td><b>필드이름</b></td>
          <td><b>설명</b></td>
      </tr>
      <tr>
      	<td>username</td>
          <td>사용자 ID</td>
      </tr>
      <tr>
      	<td>password</td>
          <td>사용자 비밀번호</td>
      </tr>
  </table>
<br>
  

- **응답 바디**

  - 로그인 성공

    ```json
    {
        "code": 201,
        "status": "Created",
        "message": "로그인 성공",
        "data": {
            "token": "token value",
            "refreshToken": "refreshToken value"
        }
    }
    ```

  - 등록된 아이디가 아닌 경우

    ```json
    {
        "timestamp": "yyyy-MM-dd'T'HH:mm:ss.SSSZ",
        "status": 404,
        "error": "Not Found",
        "message": "{username}에 해당하는 유저가 없습니다.",
        "path": "/student/auth/login"
    }
    ```

  - 비밀번호가 일치하지 않는 경우

    ```json
    {
        "timestamp": "yyyy-MM-dd'T'HH:mm:ss.SSSZ",
        "status": 401,
        "error": "Unauthorized",
        "message": "비밀번호가 다릅니다.",
        "path": "/student/auth/login"
    }
    ```
<br>




## 토큰 재발급


<br>
<table>
    <tr>
    	<td><b>메소드</b></td>
        <td><b>경로</b></td>
        <td><b>설명</b></td>
    </tr>
    <tr>
    	<td>POST</td>
        <td>student/auth/token</td>
        <td>토큰 재발급</td>
    </tr>
</table>
<br>


- **요청 바디**

  ```json
  {
  	"refreshToken" : "refreshToken value"
  }
  ```

  <table>
      <tr>
      	<td><b>필드이름</b></td>
          <td><b>설명</b></td>
      </tr>
      <tr>
      	<td>refreshToken</td>
          <td>로그인 시 발급받은 refresh token</td>
      </tr>
  </table>
<br>


- **응답 바디**

  - 토큰 재발급 성공

    ```
    {
        "code": 201,
        "status": "Created",
        "message": "토큰 재발급 완료",
        "data": {
            "token": "token value"
        }
    }
    ```

  - refresh token이 아닌 다른 token을 요청 바디에 넣은 경우

    ```
    {
        "timestamp": "yyyy-MM-dd'T'HH:mm:ss.SSSZ",
        "status": 400,
        "error": "Bad Request",
        "message": "리프레시 토큰이 아닙니다.",
        "path": "/student/auth/token"
    }
    ```

  - refresh token이 변형된 경우

    ```
    {
        "timestamp": "yyyy-MM-dd'T'HH:mm:ss.SSSZ",
        "status": 400,
        "error": "Bad Request",
        "message": "INVALID",
        "path": "/student/auth/token"
    }
    ```

  - refresh token이 만료된 경우

    ```
    {
        "timestamp": "yyyy-MM-dd'T'HH:mm:ss.SSSZ",
        "status": 400,
        "error": "Bad Request",
        "message": "EXPIRED",
        "path": "/student/auth/token"
    }
    ```

    

