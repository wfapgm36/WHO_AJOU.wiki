SERVER REST API 

<h4>1. 회원가입</h4>
<h4>username/password/nickname/email/major</h4>
router.post('/signup')<br>

<h4>2. 로그인</h4>
router.post("/login") // login 정보를 통해 login 가능 여부 판단 <br>
( login 실패시 message return ) <br>

<h4>3. 게시판</h4>
<h4>게시글 읽기</h4>
router.get("/boards") // Database에 저장된 모든 게시글 목록 불러오기<br>  
router.get("/boards/view") // 게시글 상세보기<br>
<h4>게시글 쓰기</h4>
router.post("/boards") // 작성한 게시글을 db에 저장<br>

<h4>4. 회원정보</h4>
router.get("/users/:username") // username 에 해당하는 user의 정보 반환 (profile)<br>
router.post("/edit")// 수정된 profile 내역 db에 저장<br>

<h4>5. 기타사항</h4>
router.get('/email-verification/:URL') //e-mail 인증시 인증페이지