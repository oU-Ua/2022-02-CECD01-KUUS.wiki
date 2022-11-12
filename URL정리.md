## My Flight Aware / KUUS

<details>
<summary>/api/users/register - 로그인 회원 등록</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
|메소드|경로|설명|
|------|---|---|
|post|/api/users/register|회원가입할 때 입력하는 내용|

### 요청 body
```
{
    "name" : ""
    "email": "",
    "password": ""
}
```
### 응답성공
```
{success: true}
```
### 응답실패
```
{ success: false, err }
```
</details>


