SERVER REST API 

<h4>1. 회원가입</h4>
<h5>username/password/nickname/email/major</h5>
router.post('/signup')<br>

<h4>2. 로그인</h4>
router.post("/login") // login 정보를 통해 login 가능 여부 판단 ( login 실패시 message return ) <br>


router.get("/boards") // Database에 저장된 모든 게시글 목록 불러오기<br>  
router.get("/boards/view") // 게시글 상세보기<br>
router.get("/")<br>
//컬렉션을 쿼리하고 가장 최근 사용자를 먼저 반환(descending) <- main page로 임시 설정<br><br>

router.post("/boards") // 작성한 게시글을 db에 저장<br>
router.get("/board_write")<br>
// 게시글 작성 페이지로 rendering ( 이건 프론트에서 쓰시면 저희 쪽에서 지우면 되는 코드입니다.)<br><br>


router.get("/users/:username") // username 에 해당하는 user의 정보 반환 (profile)


router.get("/logout")// logout page로 rendering (이건 프론트에서 쓰시면 저희 쪽에서 지우면 되는 코드입니다.)


router.post("/edit")// 수정된 profile 내역 db에 저장

router.get('/email-verification/:URL') //e-mail 인증시 인증페이지