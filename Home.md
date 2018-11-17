SERVER REST API 

<h3>1. 회원가입</h3>
<h4>username/password/nickname/email/major</h4>
router.post('/signup')<br>

<h3>2. 로그인</h3>
router.post("/login") // login 정보를 통해 login 가능 여부 판단 후 로그인 정보 반환<br>
( login 실패시 message return ) <br>

<h3>3. 게시판</h3>
<h4>writer/title/contents/comments/count/createAt/deleted</h4>
<h4>게시글 읽기</h4>
router.get("/board") // Database에 저장된 모든 게시글 목록 반환<br>  
router.get("/board/view") // 게시글 상세 정보 반환<br>
<h4>게시글 쓰기</h4>
router.post("/board") // 작성한 게시글을 db에 저장<br>
<h4>게시글 수정</h4>
router.put("/board") // 작성한 게시글 수정<br>
<h4>게시글 지우기</h4>
router.delete("/board") // 작성한 게시글 지우기<br>


<h4>게시글 댓글</h4>
router.get("board/comments") // 게시글 댓글 정보 반환<br>
router.post("/board/comments") // 게시글에 댓글 작성 <br>
router.put("/board/comments") // 게시글 댓글 수정<br>
router.delete("/board/comments") // 게시글 댓글 삭제<br>
<h3>4. 회원정보</h3>
router.get("/user") // username 에 해당하는 user의 정보 반환 (profile)<br>
router.put("/user") // profile 수정(nickname) 후 db에 저장<br>
router.delete("/user") // 회원탈퇴<br>
router.get("/user/list") // 회원 내역 반환

<h3>5. 이메일 인증</h3>
router.get('/email-verification/:URL') //e-mail 인증시 인증페이지

<h3>6. class </h3>
