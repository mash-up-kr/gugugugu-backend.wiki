## 회원가입

### POST /sign-up

**Request**

- Body

```json
{
	"tokenId":"abcd1234"
	"name":"구구구구"
	"nickname":"gugugugu"
	"email":"gugu@gmail.com"
}
```

**Response**

- Success

  - Response Header

  | Key           | Value                                      |
  | ------------- | ------------------------------------------ |
  | Authorization | eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzd |

  - StatusCode : 200

  - Body

    ```json
    {
      "userId":1,
     	"name":"구구구구",
      "nickname":"gugugugu",
      "email":"gugu@gmail.com"
    }
    ```

- Fail

  - StatusCode

  - Body

    ```json
    {
    	"message":"회원가입에 실패했습니다."
    }
    ```

## 로그인

### POST /sign-in

**Request**

- Body

  ```json
  {
  	"tokenId":"abcd1234"
  	"email":"gugu@gmail.com"
  }
  ```

**Response**

| Key           | Value                                      |
| ------------- | ------------------------------------------ |
| Authorization | eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzd |

- Success

  - StatusCode : 200

  - Body

    ```json
    {
    	"user":
      {
        "userId":1,
        "name":"구구구구",
        "nickname":"gugugugu",
        "email":"gugu@gmail.com"
      }
    }
    ```

- Fail

  - StatusCode : 

  - Body

    ```json
    {
      "errorMessage":""
    }
    ```



---



**Request Header**

| Key           | Value                                      |
| ------------- | ------------------------------------------ |
| Authorization | eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzd |



## 메일함

### GET /postbox

**Request**

- Body

  ```json
  {
  	"userId":1
  }
  ```

**Response**

- Success

  - StatusCode:

  - Body

    ```json
    {
      "letters": [
        {
          "sendingLetter": 
          {
            "letterId"
            "reciverId":"", 
            "senderId":"",
            "senderName":"", 
            "reciverName":"", 
            "title":"", 
            "content":"", 
            "createDate":"" 
          },
          "receivingLetter": 
          { 
            "letterId"
            "reciverId":"", 
            "senderId":"", 
            "senderName":"", 
            "reciverName":"", 
            "title":"", 
            "content":"", 
            "createDate":"" 
          }
        }
      ]
    }
    ```

- Fail

  - StatusCode

  - Body

    ```json
    {
    	"message":""
    }
    ```



## 편지쓰기

### POST /letter

**Request**

- Body

  ```json
  {
    "userId":1,
    "senderName":1,
    "recieverName":"",
    "title":"",
    "content":"",
    "preLetterId":""
  }
  ```

  

**Response**

- Success

  - StatusCode

  - Body

    ```json
    {
      "letters": [
        {
          "sendingLetter": {
            "letterId":1
            "reciverId":2, 
            "senderId":1, 
            "senderName":"", 
            "reciverName":"", 
            "title":"", 
            "content":"", 
            "createDate":""
          },
          "receivingLetter": {
            "letterId":1
            "reciverId":1, 
            "senderId":2, 
            "senderName":"", 
            "reciverName":"", 
            "title":"", 
            "content":"", 
            "createDate":"" 
          }
        }
      ]
    }
    ```



## 편지 삭제

### DELETE /letter

**Request**

- Body

  ```json
  {
    "userId":1
    "letterId":[1,2]
  }
  ```

**Response**

- Success

  - StatusCode

  - Body

    ```json
    {
      "letters": [
        {
          "sendingLetter": 
          { 
            "letterId":2,
            "reciverId":3, 
            "senderId":1, 
            "senderName":"", 
            "reciverName":"", 
            "title":"", 
            "content":"",
            "createDate":""
          },
          "receivingLetter": 
          { 
            "letterId":3,
            "reciverID":1, 
            "senderID":3, 
            "senderName":"", 
            "reciverName":"", 
            "title":"",
            "content":"", 
            "createDate":"" 
          }
        }
      ]
    }
    ```



## 마이페이지

### GET /mypage

**Request**

- Body

  ```json
  {
  	"userId":1
  }
  ```

**Response**

- Success

  - StatusCode

  - Body

    ```json
    {
    	"user": 
    	{
    		"userId":1, 
    		"name":"", 
    		"nickname":"", 
    		"email":"", 
    		"subscribe":""
    	}
    }
    ```

- Fail

  - StatusCode

  - Body

    ```json
    "message":""
    ```



## 알림설정


### POST /mypage/setting

**Request**

- Body

  ```json
  {
  	"userId":1,
  	"subscribe":true
  }
  ```

**Response**

- Success

  - StatusCode

  - Body

    ```json
    {
      "subscribe":false
    }
    ```

    

- Fail

  - StatusCode

  - Body

    ```json
    {
    	"message":
    }
    ```



## 닉네임 변경

### PUT /mypage

**Request**

- StatusCode

- Body

  ```json
  {
  	"userId":1
  	"nickname":
  }
  ```

**Response**

- Success

  - StatusCode

  - Body

    ```json
    {
      "user":{
        "nickname":""
      }
    }
    ```

- Fail

  - StatusCode

  - Body

    ```json
    {
    	"message":
    }
    ```