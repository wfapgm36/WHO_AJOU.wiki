SERVER REST API 

<h3>1. 회원가입</h3>
<h4>username/password/nickname/email/major</h4>
router.post('/api/signup') // 회원 가입<br>

<h3>2. 로그인</h3>
router.post("/api/login") // login 정보를 통해 login 가능 여부 판단 후 로그인 정보 반환<br>
( login 실패시 message return ) <br>

<h3>3. 게시판</h3>
<h4>writer/title/contents/comments/count/createAt/deleted</h4>
<h4>게시글 읽기</h4>
router.get("/api/board") // Database에 저장된 모든 게시글 목록 반환<br>  
router.get("/api/board/view/:id") // 게시글 상세 정보 반환<br>
<h4>게시글 쓰기 / 수정 / 삭제</h4>
router.post("/api/board") // 작성한 게시글을 db에 저장<br>
router.put("/api/board") // 작성한 게시글 수정<br>
router.delete("/api/board") // 작성한 게시글 지우기<br>

<h4>게시글 댓글</h4>
router.get("/api/board/comments") // 게시글 댓글 정보 반환<br>
router.post("/api/board/comments") // 게시글에 댓글 작성 <br>
router.put("/api/board/comments") // 게시글 댓글 수정<br>
router.delete("/api/board/comments") // 게시글 댓글 삭제<br>

<h3>4. 회원정보</h3>
router.get("/api/user") // username 에 해당하는 user의 정보 반환 (profile)<br>
router.put("/api/user") // profile 수정(nickname) 후 db에 저장<br>
router.delete("/api/user") // 회원탈퇴<br>
router.get("/api/user/list") // 회원 목록 반환

<h3>5. 이메일 인증</h3>
router.get('/api/email-verification/:URL') //e-mail 인증시 인증페이지

<h3>6. class(lecture) </h3>
<h4>강의 스키마: major/name/professor/description/prrequisite/isPre/semester/classId/type</h4>
<h4>강의평가 스키마: writer/teamProject_grade{grade,count}/homework_grade{grade,count}/test_grade{grade,count}/</h4>
<h4>skill_grade{grade,count}/enrollment_level/memo1/memo2/memo3/memo4</h4>
router.get("/api/class/allclass") // 존재하는 모든 class 정보 반환<br>
router.post("/api/class/create") // 강의 생성<br>
router.post("/api/class/evaluation") // 강의 평가 작성<br>
router.get("api/class/evaluation/:name") // 해당 과목의 강의평가 정보 반환(강의 반환)