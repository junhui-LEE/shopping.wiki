# 회원시스템

### 사용자는 회원 등록(회원가입)버튼을 누른다.</br>
**POST,GET** / 서버주소 / register / add==> 여기로 요청을 보낸다. <br>
&nbsp;&nbsp; return "registerForm"; <br> 

### 사용자는 회원 등록(회원가입)한다.</br>
계정을 만드는 상황 <br><br>
`**POST** / 서버주소 / register / save ==> 여기로 요청을 보낸다. <br>
* Request<br>
   {
      <br> &emsp;&emsp;id : string
      <br> &emsp;&emsp;pwd : string 
      <br> &emsp;&emsp;name : string 
      <br> &emsp;&emsp;email  : string 
      <br> &emsp;&emsp;birth : string <br>
   }<br><br>
* Response<br> 
   {<br>
      &emsp;&emsp;code : 200, <br>
      &emsp;&emsp;message : Success<br>
   }<br>
유효성 검사를 통과하면 DB에 신규회원 정보를 저장하고 return "registerInfo"; <br> 
유효성 검사를 실패하면 return "forward: /register/add"; <br> 

### 사용자는 (index페이지의)로그인 버튼을 누른다.</br>
계정을 가진 사용자가 로그인을 하려는 상황<br><br>
`**GET** / 서버주소 / login / login==> 여기로 요청을 보낸다. <br>
&nbsp;&nbsp; return "loginForm"; 

### 사용자는 본인의 계정을 입력하고 로그인 버튼을 누른다.</br>
계정을 가진 사용자가 로그인을 하려는 상황<br><br>
`**POST** / 서버주소 / login / login==> 여기로 요청을 보낸다. <br>
* Request<br>
   {
      <br> &emsp;&emsp;id  : string
      <br> &emsp;&emsp;pwd : string 
      <br> &emsp;&emsp;toURL : string
      <br> &emsp;&emsp;rememberId : boolean
      <br> &emsp;&emsp;request : HttpServletRequest
      <br> &emsp;&emsp;response : HttpServletResponse
   }<br><br>
* Response<br> 
   {<br>
       &emsp;&emsp;code : 300 <br>
       &emsp;&emsp;message : Redirect <br>
   }<br>

### 사용자는 로그아웃 버튼을 누른다.</br>
`**GET** / 서버주소 / login / logout==> 여기로 요청을 보낸다. <br>
* Request<br>
   {<br>
     &emsp;&emsp;session : HttpSession<br>
   }<br><br>
* Response<br> 
   {<br>
       &emsp;&emsp;code : 300 <br>
       &emsp;&emsp;message : Redirect <br>
   }<br>


# 게시판

### 사용자는 게시물목록에서 "글쓰기"버튼을 누른다. </br>
`**GET** / 서버주소 / write ==> 여기로 요청을 보낸다. <br>
* Request<br>
   {<br>
    
   }<br><br>
* Response<br> 
   {<br>
       code : 200 <br>
   }<br>
&nbsp;&nbsp; return "board"; 

### 사용자는 게시판에 내용을 쓰고"등록"버튼을 누른다. </br>
`**POST** / 서버주소 / write ==> 여기로 요청을 보낸다. <br>
* Request<br>
   {<br>
    BoardDto boardDto
    RedirectAttributes rattr
   }<br><br>
* Response<br> 
   {<br>
       code : 200 <br>
   }<br>
&nbsp;&nbsp; return "board"; 


**

<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>

### 사용자는 회원 수정(개인정보 수정)한다.
개인정보 수정하는 상황 

**PATCH** / 서버주소 / members / {userID} <br>
* Request <br>
   { <br>
      "id" : string <br>
      "password" : string <br>
      "name" : string <br>
      "sex" : string <br>
      "phone_number" : string <br>
   } <br>
* Response <br>
   { <br>
      "code" : 200, <br>
      "message" : "Success" <br>
      "id" : string <br>
      "password" : string <br>
   } <br>

### 사용자는 회원 삭제(계정 삭제)한다.
계정 삭제 하는 상황 

**DELETE** / 서버주소 / members / {userID} <br>
* Request <br>
   { <br>
      "id" : string <br>
      "password" : string <br>
   } <br>
* Response <br>
   { <br>
      "code" : 200, <br>
      "message" : "Success" <br>
   } <br>

### 사용자는 회원 삭제(계정 삭제)한다.
계정 삭제 하는 상황 

**DELETE** / 서버주소 / members / {userID} <br>
* Request <br>
   { <br>
      "id" : string <br>
      "password" : string <br>
   } <br>
* Response <br>
   { <br>
      "code" : 200, <br>
      "message" : "Success" <br>
   } <br>

2)주문시스템 
---------
### 사용자는 주문 등록한다.
장바구니에 담는 상황

**POST** / 서버주소 / orders / {userID} <br>
* Request <br>
   {
      "id" : string <br>
      "password" : string <br>
      "name" : string <br>
      "order" : string <br>
      "order_cnt : integer <br>
   } <br>
* Response <br>
   { <br>
      "code" : 200, <br>
      "message" : "Success" <br>
      "order" : string <br>
      "order_cnt" : integer <br>
   } <br>

### 사용자는 주문 수정한다.
장바구니의 요소(ex : 수량)를 수정하는 상황 

**PATCH** / 서버주소 / orders / {userID} <br>
* Request <br>
   { <br>
      "id" : string <br>
      "password" : string <br>
      "name" : string <br>
      "order" : string <br>
      "order_cnt : integer <br>
   } <br>
* Response <br>
   { <br>
      "code" : 200, <br>
      "message" : "Success" <br>
      "order" : string <br>
      "order_cnt" : integer <br>
   } <br>

### 사용자는 주문 삭제한다.
장바구니의 요소를 삭제하는 상황 

**DELETE** / 서버주소 / orders / {userID} <br>
* Request <br>
   { <br>
      "id" : string <br>
      "password" : string <br>
      "name" : string <br>
   } <br>
* Response <br>
   { <br>
      "code" : 200, <br>
      "message" : "Success" <br>
   } <br>

### 사용자는 주문 조회한다.
지금 어떤 품목을 장바구니에 담겨있는지 조회한다. 

**GET** / 서버주소 / orders / {userID} <br>
* Request <br>
   { <br>
      "id" : string <br>
      "password" : string <br>
      "name" : string <br>
   } <br>
* Response <br>
   { <br>
      "code" : 200, <br>
      "message" : "Success" <br>
      "id" : string <br>
      "password" : string <br>
      "name" : string <br>
      "order" : string <br>
      "order_cnt : integer <br>
   } <br>






3)결제시스템
-----------
### 사용자는 결제정보를 등록한다. 
결제를 하기 위한 정보를 입력하는 상황 (ex : 카드결제 카드번호 등록)

**POST** / 서버주소 / payments / {userID} <br>
* Request <br>
   { <br>
      "id" : string <br>
      "password" : string <br>
      "name" : string <br>
      "card_number" : string <br>  
   } <br>
* Response <br>
   { <br>
      "code" : 200, <br>
      "message" : "Success" <br>
      "id" : string <br>
      "password" : string <br>
      "name" : string <br>
   } <br>


### 사용자는 결제정보를 수정한다.
결제를 하기 위한 정보를 수정하는 상황 

**PATCH** / 서버주소 / payments / {userID}
* Request <br>
   { <br>
      "id" : string <br>
      "password" : string <br>
      "name" : string <br>
      "card_number" : string <br>  
   } <br>
* Response <br>
   { <br>
      "code" : 200, <br>
      "message" : "Success" <br>
      "id" : string <br>
      "password" : string <br>
      "name" : string <br>
      "card_number" : string <br>  
   } <br>

### 사용자는 결제정보를 삭제한다.
결제를 하기 위한 결제정보 전체를 삭제한다. 

**DELETE** / 서버주소 / payments / {userID}
* Request <br>
   { <br>
      "id" : string <br>
      "password" : string <br>
      "name" : string <br>
   } <br>
* Response <br>
   { <br>
      "code" : 200, <br>
      "message" : "Success" <br>
   } <br>

### 사용자는 결제정보를 조회한다.
지금까지 어떤 상품을 샀고, 얼마를 썼는지 조회한다. 

**GET** / 서버주소 / payments / {userID}
* Request <br>
   { <br>
      "id" : string <br>
      "password" : string <br>
      "name" : string <br>
   } <br>
* Response <br>
   { <br>
      "code" : 200, <br>
      "message" : "Success" <br>
      "payment_cnt" : integer <br> 
      "payment_price" : string
   } <br>

4)할인시스템
-----------

### 사용자는 할인을 등록한다.
할인 쿠폰이 있는경우 사용자가 쿠폰번호를 입력하려는 상황 

**POST** / 서버주소 / discounts / {userID}
* Request <br>
   { <br>
      "id" : string <br>
      "password" : string <br>
      "name" : string <br>
      "number" : integer <br> 
   } <br>
* Response <br>
   { <br>
      "code" : 200, <br>
      "message" : "Success" <br>
   } <br>

### 사용자는 할인을 수정한다. 
할인 쿠폰이 있어서 등록을 하려고 하는데 잘못 등록을 했을 경우 이를 수정한다. 

**PATCH** / 서버주소 / discounts / {userID}
* Request <br>
   { <br>
      "id" : string <br>
      "password" : string <br>
      "name" : string <br>
      "number" : integer <br> 
   } <br>
* Response <br>
   { <br>
      "code" : 200, <br>
      "message" : "Success" <br>
   } <br>
 
### 사용자는 할인을 삭제한다. 
할인 쿠폰이 있어서 할인을 하려고 했는데 할인은 안할라고 마음먹고 할인 쿠폰 적용을 철회하는 상황(페이지 뒤로가기 하고 싶은 상황) 

**DELETE** / 서버주소 / discounts / {userID}
* Request <br>
   { <br>
      "id" : string <br>
      "password" : string <br>
   } <br>
* Response <br>
   { <br>
      "code" : 200, <br>
      "message" : "Success" <br>
   } <br>
 
### 사용자는 할인을 조회한다.  
지금 내가 적용할 수 있는 할인 쿠폰이 어떤 것이 있는지 찾아보려는 상황 

**GET** / 서버주소 / discounts / {userID}
* Request <br>
   { <br>
      "id" : string <br>
      "password" : string <br>
      "content" : string <br>
   } <br>
* Response <br>
   { <br>
      "code" : 200, <br>
      "message" : "Success" <br>
      "id" : string <br>
      "password" : string <br>
      "content" : string <br>
   } <br>











 


 

 

 


 

 
