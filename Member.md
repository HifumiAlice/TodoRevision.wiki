Todo에서는 회원가입 및 로그인을 수행합니다.

-----------------------------
### 목차
[전체 Code](#Code)

[회원가입](#회원가입)

[로그인](#로그인)

------------------------

### Code

<details>
<summary> Controller </summary>
<div markdown="1">

    @RestController
    @RequestMapping("/members")
    class MemberController(
        private val memberService: MemberService
    ) {
    
        @PostMapping("signup")
        fun signup(@Valid @RequestBody request: MemberSignupRequest): ResponseEntity<MemberResponse> {
            return ResponseEntity
                .status(HttpStatus.CREATED)
                .body(memberService.signup(request))
        }
    
        @PostMapping("/login")
        fun login(@Valid @RequestBody request: MemberLoginRequest): ResponseEntity<LoginResponse> {
            return ResponseEntity
                .status(HttpStatus.OK)
                .body(memberService.login(request))
        }
    }

</div>
</details>

<details>
<summary> Service </summary>
<div markdown="1">

    @Service
    class MemberService(
        private val memberRepository: MemberRepository,
        private val jwtService: JwtService,
        private val passwordEncode: PasswordEncode
    ) {
    
        fun signup(request: MemberSignupRequest): MemberResponse {
    
            validateSignupRequest(request.email, request.nickname, request.password, request.passwordConfirmation)
    
            val member: Member = Member(
                email = request.email,
                profile = Profile(
                    nickname = request.nickname,
                ),
                password = passwordEncode.encodePassword(request.password)
            )
    
            memberRepository.save(member)
    
            return member.toResponse()
        }
    
        private fun validateSignupRequest(email: String, nickname: String, pw1: String, pw2: String) {
    
            if (pw1.length in 4..15) {
                if (nickname in pw1) {
                    throw IllegalArgumentException("비밀번호 안에 닉네임이 포함될 수 없습니다.")
                }
                if (pw1 != pw2) {
                    throw IllegalArgumentException("비밀번호를 확인해주세요")
                }
            } else {
                throw IllegalArgumentException("비밀번호가 너무 짧거나 깁니다.\n4자리 이상 15자리 이하로 입력해주세요")
            }
    
            if (nickname.length in 3..10) {
                nickname.forEach {
                    if (it !in 'a'..'z' && it !in 'A'..'Z' && it !in '0'..'9')
                        throw IllegalArgumentException("닉네임 에러")
                }
            }
    
            if (memberRepository.existsByEmail(email)) {
                throw IllegalArgumentException("이메일이 이미 존재합니다.")
            } else if (memberRepository.existsByProfile(Profile(nickname))) {
                throw IllegalArgumentException("닉네임이 이미 존재합니다.")
            }
        }
    
        fun login(request: MemberLoginRequest): LoginResponse {
            val member: Member =
                memberRepository.findByEmail(request.email) ?: throw IllegalArgumentException("존재하지 않는 이메일입니다.")
    
            if (member.getPassword() != passwordEncode.encodePassword(request.password)) {
                throw IllegalArgumentException("비밀번호가 틀립니다.")
            }
    
            val id = member.getId()!!
            val email = member.getEmail()
            val nickname = member.getProfile().getNickname()
            val role = member.getRole()
    
            val accessToken = jwtService.generateToken(id, email, nickname, role)
    
            return LoginResponse(accessToken)
        }
    
    
    }

</div>
</details>

<details>
<summary> Member(Entity) </summary>
<div markdown="1">

    @Entity
    @Table(name = "member")
    class Member(
        @Column(name = "email", nullable = false)
        private var email: String,
    
        @Column(name = "password", nullable = false)
        private var password: String,
    
        @Embedded
        private val profile: Profile,
    
        @Id
        @GeneratedValue(strategy = GenerationType.IDENTITY)
        private var id: Long? = null,
    
        @Column(name = "role", nullable = false)
        private var role: String = "USER"
    
    ) {
    
        fun getEmail(): String = email
        fun getProfile(): Profile = profile
        fun getPassword(): String = password
        fun getId(): Long? = id
        fun getRole(): String = role
    
        fun toResponse(): MemberResponse {
            return MemberResponse(
                memberId = id ?: 1L,
                nickname = profile.getNickname()
            )
        }
    }

    @Embeddable
    class Profile(
        @Column(name = "nickname", nullable = false)
        private var nickname: String
    ) {
        fun getNickname(): String = nickname
    }
</div>
</details>

<details>
<summary> Response </summary>
<div markdown="1">

    data class MemberResponse(
        val memberId: Long,
        val nickname: String
    )


</div>
</details>

---------------------

### 회원가입

<details>
<summary> Controller </summary>
<div markdown="1">

    @PostMapping("signup")
    fun signup(@Valid @RequestBody request: MemberSignupRequest): ResponseEntity<MemberResponse> {
        return ResponseEntity
            .status(HttpStatus.CREATED)
            .body(memberService.signup(request))
    }

</div>
</details>

<details>
<summary> Service </summary>
<div markdown="1">

    fun signup(request: MemberSignupRequest): MemberResponse {

        validateSignupRequest(request.email, request.nickname, request.password, request.passwordConfirmation)

        val member: Member = Member(
            email = request.email,
            profile = Profile(
                nickname = request.nickname,
            ),
            password = passwordEncode.encodePassword(request.password)
        )

        memberRepository.save(member)

        return member.toResponse()
    }

    private fun validateSignupRequest(email: String, nickname: String, pw1: String, pw2: String) {

        if (pw1.length in 4..15) {
            if (nickname in pw1) {
                throw IllegalArgumentException("비밀번호 안에 닉네임이 포함될 수 없습니다.")
            }
            if (pw1 != pw2) {
                throw IllegalArgumentException("비밀번호를 확인해주세요")
            }
        } else {
            throw IllegalArgumentException("비밀번호가 너무 짧거나 깁니다.\n4자리 이상 15자리 이하로 입력해주세요")
        }

        if (nickname.length in 3..10) {
            nickname.forEach {
                if (it !in 'a'..'z' && it !in 'A'..'Z' && it !in '0'..'9')
                    throw IllegalArgumentException("닉네임 에러")
            }
        }

        if (memberRepository.existsByEmail(email)) {
            throw IllegalArgumentException("이메일이 이미 존재합니다.")
        } else if (memberRepository.existsByProfile(Profile(nickname))) {
            throw IllegalArgumentException("닉네임이 이미 존재합니다.")
        }
    }
</div>
</details>

+ 회원가입 시 email, nickname, password를 입력받습니다.
+ email과 nickname은 이미 존재하면 가입할 수 없습니다.
+ nickname은 3~10자 사이와 영어 또는 숫자로만 구성됩니다.
+ 비밀번호 안에 nickname이 포함될 수 없습니다.
+ 모든 과정이 확인되어 문제가 없으면 db에 저장합니다.
+ db에 저장할 때 비밀번호는 암호화 해서 저장됩니다.
+ 모든 과정이 완료되면 MemberResponse DTO로 반환됩니다.

-----------------

### 로그인

<details>
<summary> Controller </summary>
<div markdown="1">

    @PostMapping("/login")
    fun login(@Valid @RequestBody request: MemberLoginRequest): ResponseEntity<LoginResponse> {
        return ResponseEntity
            .status(HttpStatus.OK)
            .body(memberService.login(request))
    }

</div>
</details>

<details>
<summary> Service </summary>
<div markdown="1">

    fun login(request: MemberLoginRequest): LoginResponse {
        val member: Member =
            memberRepository.findByEmail(request.email) ?: throw IllegalArgumentException("존재하지 않는 이메일입니다.")

        if (member.getPassword() != passwordEncode.encodePassword(request.password)) {
            throw IllegalArgumentException("비밀번호가 틀립니다.")
        }

        val id = member.getId()!!
        val email = member.getEmail()
        val nickname = member.getProfile().getNickname()
        val role = member.getRole()

        val accessToken = jwtService.generateToken(id, email, nickname, role)

        return LoginResponse(accessToken)
    }

</div>
</details>

<details>
<summary> LoginResponse </summary>
<div markdown="1">

    data class LoginResponse(
        val accessToken: String
    )

</div>
</details>

+ 로그인 시 이메일과 비밀번호를 확인합니다.
+ 문제 없는 경우 jwt토큰 형식으로 사용자에게 반환합니다.
+ jwt에는 db에 있는 유저의 id와 이메일, 닉네임, 역할이 담겨 있습니다.
