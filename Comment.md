Comment에서는 생성, 수정, 삭제를 합니다.

-----------------------------
### 목차
[전체 Code](#Code)

[생성하기](#생성하기)

[수정하기](#수정하기)

[삭제하기](#삭제하기)

--------------------------

### Code

<details>
<summary> Controller </summary>
<div markdown="1">

    @RequestMapping("/comments")
    @RestController
    class CommentController(
        private val commentService: CommentService
    ) {
    
        @MemberPrincipal("USER")
        @PostMapping("/{todoId}")
        fun createComment(
            @PathVariable todoId: Long,
            @RequestHeader headers: HttpHeaders,
            @Parameter(hidden = true) @ModelAttribute memberDetails: MemberDetails,
            @RequestBody request: CommentCreateRequest
        ): ResponseEntity<CommentResponse> {
    
            return ResponseEntity
                .status(HttpStatus.CREATED)
                .body(commentService.createComment(todoId, request, memberDetails.id!!))
        }
    
        @MemberPrincipal("USER")
        @PutMapping("/{commentId}")
        fun updateComment(
            @PathVariable commentId: Long,
            @RequestHeader headers: HttpHeaders,
            @Parameter(hidden = true) @ModelAttribute memberDetails: MemberDetails,
            @RequestBody request: CommentUpdateRequest
        ): ResponseEntity<CommentResponse> {
    
            return ResponseEntity
                .status(HttpStatus.OK)
                .body(commentService.updateComment(commentId, request, memberDetails.id!!))
        }
    
        @MemberPrincipal("USER")
        @DeleteMapping("/{commentId}")
        fun deleteComment(
            @PathVariable commentId: Long,
            @RequestHeader headers: HttpHeaders,
            @Parameter(hidden = true) @ModelAttribute memberDetails: MemberDetails,
        ): ResponseEntity<Unit> {
    
            return ResponseEntity
                .status(HttpStatus.NO_CONTENT)
                .body(commentService.deleteComment(commentId, memberDetails.id!!))
        }
    }

</div>
</details>

<details>
<summary> Service</summary>
<div markdown="1">

    @Service
    @Transactional
    class CommentService(
        private val commentRepository: CommentRepository,
        private val memberRepository: MemberRepository,
        private val todoRepository: TodoRepository
    ) {
    
        fun createComment(todoId: Long, request: CommentCreateRequest, memberId: Long): CommentResponse {
            val todo: Todo = todoRepository.findByIdOrNull(todoId) ?: throw ModelNotFoundException("Todo", todoId)
            val member: Member =
                memberRepository.findByIdOrNull(memberId) ?: throw ModelNotFoundException("Member", memberId)
    
            val comment: Comment = Comment(
                content = request.content,
                member = member
            )
    
            todo.addComment(comment)
    
            commentRepository.save(comment)
    
            return comment.toResponse()
        }
    
        fun updateComment(commentId: Long, request: CommentUpdateRequest, memberId: Long): CommentResponse {
    
            val comment: Comment =
                commentRepository.findByIdOrNull(commentId) ?: throw ModelNotFoundException("Comment", commentId)
    
            if (!checkMyComment(comment.getMember().getId()!!, memberId)) {
                throw UnAuthorizeException("자신의 댓글이 아닙니다. 삭제할 수 없습니다.")
            }
    
            comment.updateContent(request.content)
    
            commentRepository.save(comment)
    
            return comment.toResponse()
    
        }
    
        fun deleteComment(commentId: Long, memberId: Long): Unit {
    
            val comment: Comment =
                commentRepository.findByIdOrNull(commentId) ?: throw ModelNotFoundException("Comment", commentId)
    
            if (!checkMyComment(comment.getMember().getId()!!, memberId)) {
                throw UnAuthorizeException("자신의 댓글이 아닙니다. 삭제할 수 없습니다.")
            }
    
            commentRepository.delete(comment)
        }
    
        private fun checkMyComment(commentMemberId: Long, memberId: Long): Boolean {
            val member: Member = memberRepository.findByIdOrNull(memberId) ?: throw ModelNotFoundException("Member", memberId)
    
            return commentMemberId == member.getId()
        }
    }

</div>
</details>

<details>
<summary> Comment(Entity) </summary>
<div markdown="1">

    @Entity
    @Table(name = "comment")
    class Comment(
    
        @Column(name = "content", nullable = false)
        private var content: String,
    
        @ManyToOne(fetch = FetchType.LAZY)
        @JoinColumn(name = "member_id", nullable = false)
        private var member: Member,
        @Id
        @GeneratedValue(strategy = GenerationType.IDENTITY)
        private var id: Long? = null,
    
    ) {
        @Column(name = "create_at", nullable = false)
        private var createdAt: LocalDateTime = LocalDateTime.now()
    
        fun getContent(): String = content
        fun getCreatedAt(): LocalDateTime = createdAt
        fun getMember(): Member = member
        fun getId(): Long? = id
    
        fun updateContent(content: String) {
            this.content = content
        }
    
        fun toResponse(): CommentResponse {
            return CommentResponse(
                commentId = id!!,
                content = content,
                createdAt = createdAt,
                member = member.toResponse()
            )
        }
    
    
    }

</div>
</details>

<details>
<summary> Response </summary>
<div markdown="1">

    data class CommentResponse(
        val commentId: Long,
        val content: String,
        @JsonFormat(pattern = "yyyy-MM-dd'T'HH:mm:ss", timezone = "Asia/Seoul", shape = JsonFormat.Shape.STRING)
        val createdAt: LocalDateTime,
        val member: MemberResponse,
    )

</div>
</details>

+ @MemberPrincipal은 API를 실행할 수 있는 권한 체크와 유저 정보를 반환하는 역할을 합니다.

+ 유저 정보는 JWT에서 찾아서 MemberDetails에 담겨 반환 됩니다.

+ 만약 JWT가 없으면 MemberDetails의 id에 null이 반환 됩니다.

------------------

### 생성하기

<details>
<summary> Controller </summary>
<div markdown="1">

    @MemberPrincipal("USER")
    @PostMapping("/{todoId}")
    fun createComment(
        @PathVariable todoId: Long,
        @RequestHeader headers: HttpHeaders,
        @Parameter(hidden = true) @ModelAttribute memberDetails: MemberDetails,
        @RequestBody request: CommentCreateRequest
    ): ResponseEntity<CommentResponse> {

        return ResponseEntity
            .status(HttpStatus.CREATED)
            .body(commentService.createComment(todoId, request, memberDetails.id!!))
    }

</div>
</details>

<details>
<summary> Service </summary>
<div markdown="1">

    fun createComment(todoId: Long, request: CommentCreateRequest, memberId: Long): CommentResponse {
        val todo: Todo = todoRepository.findByIdOrNull(todoId) ?: throw ModelNotFoundException("Todo", todoId)
        val member: Member =
            memberRepository.findByIdOrNull(memberId) ?: throw ModelNotFoundException("Member", memberId)

        val comment: Comment = Comment(
            content = request.content,
            member = member
        )

        todo.addComment(comment)

        commentRepository.save(comment)

        return comment.toResponse()
    }

</div>
</details>

<details>
<summary> CommentCreateRequest </summary>
<div markdown="1">

    data class CommentCreateRequest(
        val content: String
    )

</div>
</details>

+ todo가 존재하면 댓글을 작성할 수 있습니다.


-----------------------------------

### 수정하기

<details>
<summary> Controller </summary>
<div markdown="1">

    @MemberPrincipal("USER")
    @PutMapping("/{commentId}")
    fun updateComment(
        @PathVariable commentId: Long,
        @RequestHeader headers: HttpHeaders,
        @Parameter(hidden = true) @ModelAttribute memberDetails: MemberDetails,
        @RequestBody request: CommentUpdateRequest
    ): ResponseEntity<CommentResponse> {

        return ResponseEntity
            .status(HttpStatus.OK)
            .body(commentService.updateComment(commentId, request, memberDetails.id!!))
    }

</div>
</details>

<details>
<summary> Service </summary>
<div markdown="1">

    fun updateComment(commentId: Long, request: CommentUpdateRequest, memberId: Long): CommentResponse {

        val comment: Comment =
            commentRepository.findByIdOrNull(commentId) ?: throw ModelNotFoundException("Comment", commentId)

        if (!checkMyComment(comment.getMember().getId()!!, memberId)) {
            throw UnAuthorizeException("자신의 댓글이 아닙니다. 삭제할 수 없습니다.")
        }

        comment.updateContent(request.content)

        commentRepository.save(comment)

        return comment.toResponse()

    }

</div>
</details>

<details>
<summary> CommentUpdateRequest </summary>
<div markdown="1">

    data class CommentUpdateRequest(
        val content: String
    )


</div>
</details>

+ 자신의 댓글인 경우만 수정이 가능합니다.

-----------------------

### 삭제하기

<details>
<summary> Controller </summary>
<div markdown="1">

    @MemberPrincipal("USER")
    @DeleteMapping("/{commentId}")
    fun deleteComment(
        @PathVariable commentId: Long,
        @RequestHeader headers: HttpHeaders,
        @Parameter(hidden = true) @ModelAttribute memberDetails: MemberDetails,
    ): ResponseEntity<Unit> {

        return ResponseEntity
            .status(HttpStatus.NO_CONTENT)
            .body(commentService.deleteComment(commentId, memberDetails.id!!))
    }

</div>
</details>

<details>
<summary> Service </summary>
<div markdown="1">

    fun deleteComment(commentId: Long, memberId: Long): Unit {

        val comment: Comment =
            commentRepository.findByIdOrNull(commentId) ?: throw ModelNotFoundException("Comment", commentId)

        if (!checkMyComment(comment.getMember().getId()!!, memberId)) {
            throw UnAuthorizeException("자신의 댓글이 아닙니다. 삭제할 수 없습니다.")
        }

        commentRepository.delete(comment)
    }

</div>
</details>

+ 자신의 댓글이 아니면 삭제가 불가능 합니다.
