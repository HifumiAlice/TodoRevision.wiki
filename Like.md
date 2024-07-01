Like에서는 좋아요 신청 및 취소를 합니다.

-----------------------------
### 목차
[전체 Code](#Code)

[좋아요](#신청하기)

[취소하기](#취소하기)

---------------------------

### Code


<details>
<summary> Controller </summary>
<div markdown="1">

    @RestController
    @RequestMapping("/likes")
    class LikeController(
        private val likeService: LikeService
    ) {
    
        @PreAuthorize("USER")
        @PostMapping()
        fun createTodoLike(
            @RequestParam(name = "todoId") todoId: Long,
            @Parameter(hidden = true) @AuthenticationUserPrincipal userPrincipal: UserPrincipal?
        ): ResponseEntity<LikeResponse> {
            return ResponseEntity
                .status(HttpStatus.CREATED)
                .body(likeService.createTodoLike(todoId, userPrincipal?.id!!))
        }
    
        @PreAuthorize("USER")
        @DeleteMapping()
        fun deleteTodoLike(
            @RequestParam(name = "todoId") todoId: Long,
            @Parameter(hidden = true) @AuthenticationUserPrincipal userPrincipal: UserPrincipal?
        ): ResponseEntity<Unit> {
            return ResponseEntity.status(HttpStatus.NO_CONTENT)
                .body(likeService.deleteTodoLike(todoId, userPrincipal?.id!!))
        }
    
    }

</div>
</details>

<details>
<summary> Service </summary>
<div markdown="1">

    @Transactional
    @Service
    class LikeService(
        private val memberRepository: MemberRepository,
        private val todoRepository: TodoRepository,
        private val likeRepository: LikeRepository
    ) {
    
        fun createTodoLike(todoId: Long, memberId: Long): LikeResponse {
    
            val todo: Todo = todoRepository.findByIdOrNull(todoId) ?: throw ModelNotFoundException("Todo", todoId)
            val member: Member =
                memberRepository.findByIdOrNull(memberId) ?: throw ModelNotFoundException("Member", memberId)
    
            if (todo.getMember().getId() == member.getId()) {
                throw UnAuthorizeException("자기 게시물은 좋아요를 누를 수 없습니다.")
            }
    
            if (likeRepository.existsByTodoIdAndMemberId(todoId, memberId)) {
                throw IllegalStateException("이미 좋아요를 눌렀습니다.")
            }
    
            val like = Like(memberId = member.getId()!!, todoId = todo.getId()!!)
    
            likeRepository.save(like)
    
            return like.toResponse()
        }
    
        fun deleteTodoLike(todoId: Long, memberId: Long): Unit {
    
            val todo: Todo = todoRepository.findByIdOrNull(todoId) ?: throw ModelNotFoundException("Todo", todoId)
            val member: Member =
                memberRepository.findByIdOrNull(memberId) ?: throw ModelNotFoundException("Member", memberId)
    
            if (todo.getMember().getId() == member.getId()) {
                throw IllegalStateException("자기 게시물이라 좋아요가 존재할 수 없습니다.")
            }
    
            val like: Like = likeRepository.findByTodoIdAndMemberId(todo.getId()!!, member.getId()!!)
                ?: throw IllegalStateException("좋아요를 누른 적이 없습니다.")
    
            likeRepository.delete(like)
        }
    
    
    }

</div>
</details>

<details>
<summary> Like(Entity) </summary>
<div markdown="1">

    @Entity
    @Table(name = "todo_like")
    class Like(
        @Column(name = "member_id", nullable = false)
        private var memberId: Long,
    
        @Column(name = "todo_id", nullable = false)
        private var todoId: Long,
    
        @Id
        @GeneratedValue(strategy = GenerationType.IDENTITY)
        private var id: Long? = null
    ) {
    
        fun toResponse(): LikeResponse {
            return LikeResponse(
                id = id!!
            )
        }
    
        fun getMemberId(): Long = memberId
        fun getTodoId(): Long = todoId
        fun getId(): Long? = id
    }

</div>
</details>

<details>
<summary> LikeResponse </summary>
<div markdown="1">

    data class LikeResponse(
     val id: Long
    )

</div>
</details>

------------

### 신청하기


<details>
<summary> Controller </summary>
<div markdown="1">

    @PreAuthorize("USER")
    @PostMapping()
    fun createTodoLike(
        @RequestParam(name = "todoId") todoId: Long,
        @Parameter(hidden = true) @AuthenticationUserPrincipal userPrincipal: UserPrincipal?
    ): ResponseEntity<LikeResponse> {
        return ResponseEntity
            .status(HttpStatus.CREATED)
            .body(likeService.createTodoLike(todoId, userPrincipal?.id!!))
    }

</div>
</details>

<details>
<summary> Service </summary>
<div markdown="1">

    fun createTodoLike(todoId: Long, memberId: Long): LikeResponse {

        val todo: Todo = todoRepository.findByIdOrNull(todoId) ?: throw ModelNotFoundException("Todo", todoId)
        val member: Member =
            memberRepository.findByIdOrNull(memberId) ?: throw ModelNotFoundException("Member", memberId)

        if (todo.getMember().getId() == member.getId()) {
            throw UnAuthorizeException("자기 게시물은 좋아요를 누를 수 없습니다.")
        }

        if (likeRepository.existsByTodoIdAndMemberId(todoId, memberId)) {
            throw IllegalStateException("이미 좋아요를 눌렀습니다.")
        }

        val like = Like(memberId = member.getId()!!, todoId = todo.getId()!!)

        likeRepository.save(like)

        return like.toResponse()
    }

</div>
</details>

+ Todo의 id를 받아서 Todo가 존재하지 않으면 Error를 반환합니다.
+ 만약 자신의 게시글인 경우 좋아요 신청을 하지 못합니다.
+ 만약 이미 좋아요를 신청한 경우 에러를 반환합니다.



------------

### 취소하기

<details>
<summary> Controller </summary>
<div markdown="1">

    @PreAuthorize("USER")
    @DeleteMapping()
    fun deleteTodoLike(
        @RequestParam(name = "todoId") todoId: Long,
        @Parameter(hidden = true) @AuthenticationUserPrincipal userPrincipal: UserPrincipal?
    ): ResponseEntity<Unit> {
        return ResponseEntity.status(HttpStatus.NO_CONTENT)
            .body(likeService.deleteTodoLike(todoId, userPrincipal?.id!!))
    }

</div>
</details>

<details>
<summary> Service </summary>
<div markdown="1">

    fun deleteTodoLike(todoId: Long, memberId: Long): Unit {

        val todo: Todo = todoRepository.findByIdOrNull(todoId) ?: throw ModelNotFoundException("Todo", todoId)
        val member: Member =
            memberRepository.findByIdOrNull(memberId) ?: throw ModelNotFoundException("Member", memberId)

        if (todo.getMember().getId() == member.getId()) {
            throw IllegalStateException("자기 게시물이라 좋아요가 존재할 수 없습니다.")
        }

        val like: Like = likeRepository.findByTodoIdAndMemberId(todo.getId()!!, member.getId()!!)
            ?: throw IllegalStateException("좋아요를 누른 적이 없습니다.")

        likeRepository.delete(like)
    }

</div>
</details>

+ Todo의 Id를 입력받아 Todo가 존재하는지 확인합니다.
+ 만약 자신의 게시물인 경우 '좋아요가 존재할 수 없습니다.'라는 에러를 반환합니다.
+ 좋아요를 누른 적이 없는 경우 취소를 할 수 없습니다.