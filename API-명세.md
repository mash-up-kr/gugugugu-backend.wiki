### POST /sign-up
**Request**
token_id
name
nickname
email

**Response**
- success
statusCode : 200
token
user: {user_id, name, nickname, email}

- fail
statusCode : 
errorMessage :


### POST /sign-in

**Request**
token_id
email

**Response**
- success
statusCode : 200
token
user: {user_id, name, nickname, email}

- fail
statusCode : 
errorMessage :

---
header
Authorization: token


### GET /postbox
**Request**
user_id

**Response**
{
  letters: [
    {
      sendingLetter: { reciverID, senderID, senderName, reciverName, title, content, createDate },
      receivingLetter: { reciverID, senderID, senderName, reciverName, title, content, createDate }
    }
  ]
}


### POST /letter
**Request**
user_id
sender_name
reciever_name
title
content
pre_letter_id

**Response**
{
  letters: [
    {
      sendingLetter: { reciverID, senderID, senderName, reciverName, title, content, createDate },
      receivingLetter: { reciverID, senderID, senderName, reciverName, title, content, createDate }
    }
  ]
}


### DELETE /letter/{letter_id} # 전체 삭제, 하나만 삭제
**Request**
uid


**Response**

{
  letters: [
    {
      sendingLetter: { reciverID, senderID, senderName, reciverName, title, content, createDate },
      receivingLetter: { reciverID, senderID, senderName, reciverName, title, content, createDate }
    }
  ]
}

### GET /mypage
**Request**
uid

**Response**
user: {user_id, name, nickname, email, subscribe}


### POST /mypage/setting
**Request**
uid
subscribe: bool

**Response**
subscribe

### PUT /mypage
**Request**
uid
nickname

**Response**
user: {nickname}