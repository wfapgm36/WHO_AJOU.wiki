SERVER REST API 

<h1> 1. 회원가입 </h1>
router.get("/boards") // Database에 저장된 모든 게시글 목록 불러오기<br>  
router.get("/boards/view") // 게시글 상세보기<br>
router.get("/")<br>
//컬렉션을 쿼리하고 가장 최근 사용자를 먼저 반환(descending) <- main page로 임시 설정<br><br>
router.get("/signup")<br>
// signup 페이지로 rendering (이건 프론트에서 쓰시면 저희 쪽에서 지우면 되는 코드입니다.)<br><br>
router.post("/boards") // 작성한 게시글을 db에 저장<br>
router.get("/board_write")<br>
// 게시글 작성 페이지로 rendering ( 이건 프론트에서 쓰시면 저희 쪽에서 지우면 되는 코드입니다.)<br><br>

router.post('/signup') // 회원가입 db에 저장<br>
※ front에서 정보를 꼭 받아야하는 회원정보 스키마<br>
    username: String,<br>
    password: String, ( back-end에서 저장시 hash값으로 변환해서 저장합니다! 그냥 string으로 보내주세요!)<br> 
    nickname: String,<br>
    email: String,<br>
    major: String,<br>
 <br>
router.get("/users/:username") // username 에 해당하는 user의 정보 반환 (profile)

router.get("/login")// login page로 rendering (이건 프론트에서 쓰시면 저희 쪽에서 지우면 되는 코드입니다.)

router.post("/login") // login 정보를 통해 login 가능 여부 판단 ( login 실패시 message return )

router.get("/logout")// logout page로 rendering (이건 프론트에서 쓰시면 저희 쪽에서 지우면 되는 코드입니다.)


router.get("/edit")//login 여부 체크후 profile edit page로 rendering<br>
(이건 프론트에서 쓰시면 저희 쪽에서 지우면 되는 코드입니다.)

router.post("/edit")// 수정된 profile 내역 db에 저장

router.get('/email-verification/:URL') //e-mail 인증시 인증페이지