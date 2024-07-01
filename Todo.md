Todo에서는 생성, 수정, 삭제와 id로 단 건 조회, 전체조회 및 페이지 조회를 합니다.

-----------------------------
### 목차
[전체 Code](#Code)

[생성하기](#생성하기)

[조회하기](#조회하기)

[수정하기](#수정하기)

[삭제하기](#삭제하기)

----------------------

### Code

<details>
<summary> TodoController </summary>
<div markdown="1">

     @RestController
     @RequestMapping("/todos")
     class TodoController(
         private val todoService: TodoService,
     ) {
         @PreAuthorize("USER")
         @PostMapping()
         fun createTodo(
             @RequestBody request: TodoCreateRequest,
             @Parameter(hidden = true) @AuthenticationUserPrincipal userPrincipal: UserPrincipal?
         ): ResponseEntity<TodoResponse> {
     
             return ResponseEntity.status(HttpStatus.CREATED).body(todoService.createTodo(request, userPrincipal?.id!!))
         }
     
         @GetMapping()
         fun getTodos(
             @RequestParam(name = "topic", required = false) topic: String = "",
             @RequestParam(name = "keyword", required = false) keyword: String = "",
             @RequestParam(name = "order", required = false) order: String = "createdAt",
             @RequestParam(name = "ascend", required = false) ascend: Boolean = false,
             @Parameter(hidden = true) @AuthenticationUserPrincipal userPrincipal: UserPrincipal?
         ): ResponseEntity<List<TodoResponse>> {
             return ResponseEntity.status(HttpStatus.OK)
                 .body(todoService.getTodos(topic, keyword, order, ascend, userPrincipal?.id))
         }
     
         @GetMapping("/{id}")
         fun getTodoById(
             @PathVariable(value = "id") todoId: Long,
             @Parameter(hidden = true) @AuthenticationUserPrincipal userPrincipal: UserPrincipal?
         ): ResponseEntity<TodoWithCommentsResponse> {
             return ResponseEntity.status(HttpStatus.OK).body(todoService.getTodoById(todoId, userPrincipal?.id))
         }
     
         @GetMapping("/page")
         fun getPageTodos(
             @ModelAttribute myPage: MyPageable,
             @Parameter(required = false) @ModelAttribute findType: FindType,
             @RequestParam(name = "date", required = false) date: LocalDate?,
             @RequestParam(name = "dateBefore", required = false) before: Boolean,
             @Parameter(hidden = true) @AuthenticationUserPrincipal userPrincipal: UserPrincipal?
         ): ResponseEntity<Page<TodoResponse>> {
     
             val sort: List<String> = myPage.sort.split(",")
             val direction: Direction = when (sort[1].uppercase()) {
                 "ASC" -> Direction.ASC
                 "DESC" -> Direction.DESC
                 else -> Direction.DESC
             }
             val order: Order = Order(direction, sort[0])
             val pageNumber = if (myPage.pageNumber - 1 < 0) 0 else myPage.pageNumber - 1
             val pageRequest: PageRequest = PageRequest.of(pageNumber, myPage.size, Sort.by(order))
     
             return ResponseEntity.status(HttpStatus.OK)
                 .body(todoService.getPage(pageRequest, findType, date, before, userPrincipal?.id))
         }
     
         @PreAuthorize("USER")
         @PutMapping("/{id}")
         fun updateTodo(
             @PathVariable(value = "id") todoId: Long,
             @RequestBody request: TodoUpdateRequest,
             @Parameter(hidden = true) @AuthenticationUserPrincipal userPrincipal: UserPrincipal?
         ): ResponseEntity<TodoResponse> {
             return ResponseEntity.status(HttpStatus.OK).body(todoService.updateTodo(todoId, request, userPrincipal?.id!!))
         }
     
         @PreAuthorize("USER")
         @PatchMapping("/{id}")
         fun updateTodoDone(
             @PathVariable(value = "id") todoId: Long,
             @Parameter(hidden = true) @AuthenticationUserPrincipal userPrincipal: UserPrincipal?
         ): ResponseEntity<TodoResponse> {
             return ResponseEntity.status(HttpStatus.OK).body(todoService.updateTodoDone(todoId, userPrincipal?.id!!))
         }
     
         @PreAuthorize("USER")
         @DeleteMapping("/{id}")
         fun deleteTodo(
             @PathVariable(value = "id") todoId: Long,
             @Parameter(hidden = true) @AuthenticationUserPrincipal userPrincipal: UserPrincipal?
         ): ResponseEntity<Unit> {
     
             return ResponseEntity.status(HttpStatus.NO_CONTENT).body(todoService.deleteTodo(todoId, userPrincipal?.id!!))
         }
     
     }


</div>
</details>


<details>
<summary> TodoService </summary>
<div markdown="1">

    @Service
    @Transactional
    class TodoService(
        private val todoRepository: TodoRepository,
        private val memberRepository: MemberRepository,
        private val likeRepository: LikeRepository,
    ) {
        fun createTodo(request: TodoCreateRequest, memberId: Long): TodoResponse {
    
            checkTitleAndContent(request.title, request.content)
    
            val member: Member =
                memberRepository.findByIdOrNull(memberId) ?: throw IllegalArgumentException("멤버가 존재하지 않습니다. ${memberId}")
    
            val todo: Todo = Todo(
                title = request.title,
                content = request.content,
                member = member
            )
    
            todoRepository.save(todo)
    
            return todo.toResponse(false)
        }
    
        @Transactional(readOnly = true)
        fun getTodoById(todoId: Long, memberId: Long?): TodoWithCommentsResponse {
    
            val todo: Todo =
                todoRepository.findByIdOrNull(todoId) ?: throw ModelNotFoundException("Todo", todoId)
    
            if (memberId == null) {
                return todo.toWithCommentsResponse(false)
            }
    
            return todo.toWithCommentsResponse(likeRepository.existsByTodoIdAndMemberId(todo.getId()!!, memberId))
        }
    
        @Transactional(readOnly = true)
        fun getTodos(
            topic: String,
            keyword: String,
            orderBy: String,
            ascend: Boolean,
            memberId: Long?
        ): List<TodoResponse> {
    
            val likeTodoIds: List<Long> = likeRepository.findAllByMemberId(memberId).map { it.getTodoId() }
            val todos: List<Todo> = todoRepository.todoList(topic, keyword, orderBy, ascend)
    
            if (memberId == null) {
                return todos.map { it.toResponse(false) }
            }
    
            return todos.map { it.toResponse(likeTodoIds.find { item -> item == it.getId()!! } != null) }
        }
    
        fun getPage(
            myPage: Pageable,
            findType: FindType,
            date: LocalDate?,
            before: Boolean,
            memberId: Long?
        ): Page<TodoResponse> {
            val page: Page<Todo> = todoRepository.todoPage(myPage, findType, date, before)
            val likeTodoIds = likeRepository.findAllByMemberId(memberId).map { it.getTodoId() }
            return page.map { it.toResponse(likeTodoIds.find { item -> item == it.getId()!! } != null) }
        }
    
        fun updateTodo(todoId: Long, request: TodoUpdateRequest, memberId: Long): TodoResponse {
    
            val todo: Todo =
                todoRepository.findByIdOrNull(todoId) ?: throw ModelNotFoundException("Todo", todoId)
    
            if (!checkMyTodo(todo.getMember().getId()!!, memberId)) {
                throw UnAuthorizeException("자신의 게시글이 아닙니다. 수정할 수 업습니다.")
            }
    
            if (todo.getDone()) {
                throw IllegalStateException("이미 완료된 할 일입니다. 수정할 수 없습니다.")
            }
    
            checkTitleAndContent(request.title, request.content)
    
            todoRepository.save(todo.updateTitleAndContent(request.title, request.content))
    
            return todo.toResponse(false)
        }
    
        fun updateTodoDone(todoId: Long, memberId: Long): TodoResponse {
    
            val todo: Todo =
                todoRepository.findByIdOrNull(todoId) ?: throw ModelNotFoundException("Todo", todoId)
    
            if (!checkMyTodo(todo.getMember().getId()!!, memberId)) {
                throw UnAuthorizeException("자신의 게시글이 아닙니다. 수정할 수 업습니다.")
            }
    
    
            todo.updateDone()
    
            todoRepository.save(todo)
    
            return todo.toResponse(false) // 내거는 좋아요 불가
        }
    
        fun deleteTodo(todoId: Long, memberId: Long): Unit {
    
            val todo: Todo =
                todoRepository.findByIdOrNull(todoId) ?: throw ModelNotFoundException("Todo", todoId)
    
            if (!checkMyTodo(todo.getMember().getId()!!, memberId)) {
                throw UnAuthorizeException("자신의 게시글이 아닙니다. 삭제할 수 없습니다.")
            }
    
    
            todoRepository.delete(todo)
        }
    
        private fun checkTitleAndContent(title: String, content: String) {
            if (title.length !in 1..500) throw IllegalArgumentException("제목은 500자 까지 가능합니다.")
            if (content.length !in 0..5000) throw IllegalArgumentException("내용은 5000자 까지 가능합니다.")
        }
    
        private fun checkMyTodo(todoMemberId: Long, memberId: Long): Boolean {
    
            val member: Member =
                memberRepository.findByIdOrNull(memberId) ?: throw ModelNotFoundException("Member", memberId)
    
            return todoMemberId == member.getId()
        }
    
    
    }

</div>
</details>

<details>
<summary> Todo(Entity) </summary>
<div markdown="1">

    @Entity
    @Table(name = "todo")
    class Todo(

        @Column(name = "title", nullable = false)
        private var title: String,

        @Column(name = "content", nullable = false)
        private var content: String,

        @Column(name = "created_at", nullable = false)
        private val createdAt: LocalDateTime = LocalDateTime.now(),

        @Column(name = "done", nullable = false)
        private var done: Boolean = false,

        @ManyToOne(fetch = FetchType.LAZY)
        @JoinColumn(name = "member_id", nullable = false)
        private var member: Member,

        @OneToMany(fetch = FetchType.LAZY, cascade = [(CascadeType.ALL)], orphanRemoval = true)
        @JoinColumn(name = "todo_id", nullable = false)
        private val comments: MutableList<Comment> = mutableListOf(),

        @Id
        @GeneratedValue(strategy = GenerationType.IDENTITY)
        private var id: Long? = null

    ) {

        fun getId(): Long? = this.id
        fun getTitle(): String = this.title
        fun getContent(): String = this.content
        fun getCreatedAt(): LocalDateTime = this.createdAt
        fun getDone(): Boolean = this.done
        fun getMember(): Member = this.member
        fun getComments(): MutableList<Comment> = this.comments

        fun toResponse(liked: Boolean): TodoResponse {
            return TodoResponse(
                id = id ?: 1L,
                title = title,
                content = content,
                createdAt = createdAt,
                done = done,
                member = member.toResponse(),
                liked = liked
            )
        }

        fun toWithCommentsResponse(liked: Boolean): TodoWithCommentsResponse {
            return TodoWithCommentsResponse(
                id = id!!,
                title = title,
                content = content,
                createdAt = createdAt,
                done = done,
                member = member.toResponse(),
                liked = liked,
                comments = comments.map { it.toResponse() }
            )

        }

        fun updateTitleAndContent(title: String, content: String): Todo {
            this.title = title
            this.content = content
            return this
        }

        fun updateDone(): Todo {
            done = !done
            return this
        }

        fun addComment(comment: Comment) {
            this.comments.add(comment)
        }

        fun deleteComment(comment: Comment) {
            this.comments.remove(comment)
        }
    }


</div>
</details>

<details>
<summary> TodoResponse </summary>
<div markdown="1">

    data class TodoResponse(
        val id: Long,
        val title: String,
        val content: String,
        @JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "yyyy-MM-dd HH:mm:ss", timezone = "Asia/Seoul")
        val createdAt: LocalDateTime,
        val done: Boolean,
        val member: MemberResponse,
        val liked: Boolean
    )

</div>
</details>

<details>
<summary> TodoResponseWithComments </summary>
<div markdown="1">

    data class TodoWithCommentsResponse(
        val id: Long,
        val title: String,
        val content: String,
        @JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "yyyy-MM-dd HH:mm:ss", timezone = "Asia/Seoul")
        val createdAt: LocalDateTime,
        val done: Boolean,
        val member: MemberResponse,
        val liked: Boolean,
        val comments: List<CommentResponse>
    )

</div>
</details>

+ @PreAuthorize은 JWT에서 Role이 해당할 경우만 API를 실행할 수 있습니다.
+ @AuthenticationPrincipal은 로그인한 사용자이면 정보를 가져오고 로그인이 안됐으면 null을 반환합니다. 
+ Response에 liked는 사용자가 좋아요를 눌렀는지 여부입니다. 

-------------------------

### 생성하기

<details>
<summary> Controller </summary>
<div markdown="1">

    @PreAuthorize("USER")
    @PostMapping()
    fun createTodo(
        @RequestBody request: TodoCreateRequest,
        @Parameter(hidden = true) @AuthenticationUserPrincipal userPrincipal: UserPrincipal?
    ): ResponseEntity<TodoResponse> {

        return ResponseEntity.status(HttpStatus.CREATED).body(todoService.createTodo(request, userPrincipal?.id!!))
    }

</div>
</details>

<details>
<summary> Serivce </summary>
<div markdown="1">

    fun createTodo(request: TodoCreateRequest, memberId: Long): TodoResponse {

        checkTitleAndContent(request.title, request.content)

        val member: Member =
            memberRepository.findByIdOrNull(memberId) ?: throw IllegalArgumentException("멤버가 존재하지 않습니다. ${memberId}")

        val todo: Todo = Todo(
            title = request.title,
            content = request.content,
            member = member
        )

        todoRepository.save(todo)

        return todo.toResponse(false)
    }

    private fun checkTitleAndContent(title: String, content: String) {
        if (title.length !in 1..500) throw IllegalArgumentException("제목은 500자 까지 가능합니다.")
        if (content.length !in 0..5000) throw IllegalArgumentException("내용은 5000자 까지 가능합니다.")
    }

</div>
</details>

<details>
<summary> TodoCreateRequest </summary>
<div markdown="1">

    data class TodoCreateRequest(
        val title: String,
        val content: String
    )

</div>
</details>

+ Controller에서는 헤더로 JWT토큰을 Body로 TodoCreateRequest로 제목과 내용을 요청 받습니다.
+ service에서 사용자가 정상적으로 존재하는지 확인 후 제목과 내용이 올바른지 검사하고 DB에 저장합니다.
+ DB에 저장이 완료되면 TodoResponse를 이용해 결과를 반환합니다.


---------------------------

### 조회하기

---------------------

#### 단건 조회

<details>
<summary> Controller </summary>
<div markdown="1">

    @GetMapping("/{id}")
    fun getTodoById(
        @PathVariable(value = "id") todoId: Long,
        @Parameter(hidden = true) @AuthenticationUserPrincipal userPrincipal: UserPrincipal?
    ): ResponseEntity<TodoWithCommentsResponse> {
        return ResponseEntity.status(HttpStatus.OK).body(todoService.getTodoById(todoId, userPrincipal?.id))
    }

</div>
</details>

<details>
<summary> Service </summary>
<div markdown="1">

    @Transactional(readOnly = true)
    fun getTodoById(todoId: Long, memberId: Long?): TodoWithCommentsResponse {

        val todo: Todo =
            todoRepository.findByIdOrNull(todoId) ?: throw ModelNotFoundException("Todo", todoId)

        if (memberId == null) {
            return todo.toWithCommentsResponse(false)
        }

        return todo.toWithCommentsResponse(likeRepository.existsByTodoIdAndMemberId(todo.getId()!!, memberId))
    }

</div>
</details>

+ 단 건 조회는 Todo의 Id로만 조회가 가능합니다.
+ Todo가 존재하면 Todo에 존재하는 전체 댓글을 함께 반환합니다.
+ 반환할 때 TodoResponseWithComments DTO를 이용합니다.

------------------------

#### 전체조회하기

<details>
<summary> Controller </summary>
<div markdown="1">

    @GetMapping()
    fun getTodos(
        @RequestParam(name = "topic", required = false) topic: String = "",
        @RequestParam(name = "keyword", required = false) keyword: String = "",
        @RequestParam(name = "order", required = false) order: String = "createdAt",
        @RequestParam(name = "ascend", required = false) ascend: Boolean = false,
        @Parameter(hidden = true) @AuthenticationUserPrincipal userPrincipal: UserPrincipal?
    ): ResponseEntity<List<TodoResponse>> {
        return ResponseEntity.status(HttpStatus.OK)
            .body(todoService.getTodos(topic, keyword, order, ascend, userPrincipal?.id))
    }

</div>
</details>

<details>
<summary> Service </summary>
<div markdown="1">

    @Transactional(readOnly = true)
    fun getTodos(
        topic: String,
        keyword: String,
        orderBy: String,
        ascend: Boolean,
        memberId: Long?
    ): List<TodoResponse> {

        val likeTodoIds: List<Long> = likeRepository.findAllByMemberId(memberId).map { it.getTodoId() }
        val todos: List<Todo> = todoRepository.todoList(topic, keyword, orderBy, ascend)

        if (memberId == null) {
            return todos.map { it.toResponse(false) }
        }

        return todos.map { it.toResponse(likeTodoIds.find { item -> item == it.getId()!! } != null) }
    }

</div>
</details>

<details>
<summary> Repository </summary>
<div markdown="1">

    override fun todoList(topic: String, keyword: String, orderBy: String, ascend: Boolean): List<Todo> {
        val booleanBuilder: BooleanBuilder = BooleanBuilder()

        if (topic.isNotEmpty()) {

            if (keyword.isEmpty()) throw IllegalArgumentException("Keyword can't be empty")

            when (topic) {
                "title" -> booleanBuilder.and(todo.title.containsIgnoreCase(keyword))
                "content" -> booleanBuilder.and(todo.content.containsIgnoreCase(keyword))
                "author" -> booleanBuilder.and(todo.member.profile.nickname.containsIgnoreCase(keyword))
            }
        }

        when (orderBy) {
            "title", "member", "createdAt" -> return queryFactory.select(todo).from(todo).where(booleanBuilder)
                .orderBy(getOrderSpecifier(todo, orderBy, ascend)).fetch()

            else -> throw IllegalArgumentException("정렬기준이 없습니다.")
        }

    }

    private fun getOrderSpecifier(path: EntityPathBase<*>, orderBy: String, ascend: Boolean): OrderSpecifier<*> {
        val pathBuilder = PathBuilder(path.type, path.metadata)

        return OrderSpecifier(
            if (ascend) Order.ASC else Order.DESC,
            pathBuilder.get(orderBy) as Expression<Comparable<*>>
        )
    }

</div>
</details>

+ topic은 검색할 주제에 대해서 받습니다. ex) 제목, 내용 ...
+ keyword는 검색어를 입력 받습니다. 검색어는 포함되면 모든 걸 찾습니다.
+ orderBy는 정렬할 기준을 받습니다. 기본 값은 생성일입니다.
+ ascend는 오름차순 또는 내림차순에 대해 받습니다. 기본값은 내림차순입니다.

---------------------------

#### 페이지 조회하기

<details>
<summary> Controller </summary>
<div markdown="1">

    @GetMapping("/page")
    fun getPageTodos(
        @ModelAttribute myPage: MyPageable,
        @Parameter(required = false) @ModelAttribute findType: FindType,
        @RequestParam(name = "date", required = false) date: LocalDate?,
        @RequestParam(name = "dateBefore", required = false) before: Boolean,
        @Parameter(hidden = true) @AuthenticationUserPrincipal userPrincipal: UserPrincipal?
    ): ResponseEntity<Page<TodoResponse>> {

        val sort: List<String> = myPage.sort.split(",")
        val direction: Direction = when (sort[1].uppercase()) {
            "ASC" -> Direction.ASC
            "DESC" -> Direction.DESC
            else -> Direction.DESC
        }
        val order: Order = Order(direction, sort[0])
        val pageNumber = if (myPage.pageNumber - 1 < 0) 0 else myPage.pageNumber - 1
        val pageRequest: PageRequest = PageRequest.of(pageNumber, myPage.size, Sort.by(order))

        return ResponseEntity.status(HttpStatus.OK)
            .body(todoService.getPage(pageRequest, findType, date, before, userPrincipal?.id))
    }


</div>
</details>

<details>
<summary> Service </summary>
<div markdown="1">

    fun getPage(
        myPage: Pageable,
        findType: FindType,
        date: LocalDate?,
        before: Boolean,
        memberId: Long?
    ): Page<TodoResponse> {
        val page: Page<Todo> = todoRepository.todoPage(myPage, findType, date, before)
        val likeTodoIds = likeRepository.findAllByMemberId(memberId).map { it.getTodoId() }
        return page.map { it.toResponse(likeTodoIds.find { item -> item == it.getId()!! } != null) }
    }

</div>
</details>

<details>
<summary> Repository </summary>
<div markdown="1">

    override fun todoPage(
        pageable: Pageable,
        types: FindType,
        date: LocalDate?,
        before: Boolean
    ): Page<Todo> {
        val whereBuilder: BooleanBuilder = BooleanBuilder()
        val typesBuilder: BooleanBuilder = BooleanBuilder()

        if (types.title != "null") {
            typesBuilder.or(todo.title.containsIgnoreCase(types.title))
        }
        if (types.content != "null") {
            typesBuilder.or(todo.content.containsIgnoreCase(types.content))
        }
        if (types.author != "null") {
            typesBuilder.or(todo.member.profile.nickname.eq(types.author))
        }

        if (date != null) {
            if (before) {
                whereBuilder.and(todo.createdAt.before(LocalDateTime.of(date, LocalTime.MIDNIGHT)))
            } else {
                whereBuilder.and(todo.createdAt.after(LocalDateTime.of(date, LocalTime.MIDNIGHT)))
            }
        }

        val totalCount: Long =
            queryFactory.select(todo.count()).from(todo).where(whereBuilder.and(typesBuilder)).fetchOne() ?: 0L

        val contents =
            queryFactory.select(todo).from(todo)
                .where(whereBuilder.and(typesBuilder))
                .offset(pageable.offset)
                .limit(pageable.pageSize.toLong())
                .orderBy(* getOrderPageSpecifire(pageable, todo))
                .fetch()

        return PageImpl(contents, pageable, totalCount)
    }

    private fun getOrderPageSpecifire(pageable: Pageable, path: EntityPathBase<*>): Array<OrderSpecifier<*>> {
        val path = PathBuilder(path.type, path.metadata)

        return pageable.sort.toList().map {
            OrderSpecifier(
                if (it.isAscending) Order.ASC else Order.DESC,
                path.get(it.property) as Expression<Comparable<*>>
            )
        }.toTypedArray()
    }
}

</div>
</details>

<details>
<summary> FindType </summary>
<div markdown="1">

    data class FindType(
        @Schema(example = "null", required = false)
        val title: String,
        @Schema(example = "null", required = false)
        val content: String,
        @Schema(example = "null", required = false)
        val author: String,
    )

</div>
</details>

<details>
<summary> MyPageable </summary>
<div markdown="1">

    data class MyPageable(
        @Schema(example = "1", description = "1부터 n 페이지 중 선택", defaultValue = "1")
        val pageNumber: Int,
        @Schema(example = "5", description = "한 페이지에 보여줄 개수", defaultValue = "5")
        val size: Int,
        @Schema(example = "createdAt,DESC", defaultValue = "createdAt,DESC", description = "정렬기준,ASC|DESC")
        val sort: String
    )

</div>
</details>

+ MyPageable을 통해서 Page에 필요한 요소들을 받습니다.
+ MyPageable의 sort는 배열이 아닌 하나의 문자열 값으로 하나만 정렬할 수 있습니다.
+ FindType은 제목, 내용, 작성자에 대해서 검색 키워드를 받습니다.
+ 제목과 내용, 작성자의 검색이 있다면 포함한 내용을 찾습니다. 없는 경우 모든 Todo를 찾습니다.
+ date가 null이면 모든 Todo 아니면 날짜 기준으로 찾습니다.
+ before가 true면 기준 날짜 이전만 찾고 false면 기준 날짜 이후만 찾습니다.

-------------------

### 수정하기 

---------------
#### 제목 및 내용 수정하기

<details>
<summary> Controller </summary>
<div markdown="1">

    @PreAuthorize("USER")
    @PutMapping("/{id}")
    fun updateTodo(
        @PathVariable(value = "id") todoId: Long,
        @RequestBody request: TodoUpdateRequest,
        @Parameter(hidden = true) @AuthenticationUserPrincipal userPrincipal: UserPrincipal?
    ): ResponseEntity<TodoResponse> {
        return ResponseEntity.status(HttpStatus.OK).body(todoService.updateTodo(todoId, request, userPrincipal?.id!!))
    }

</div>
</details>

<details>
<summary> Service </summary>
<div markdown="1">

    fun updateTodo(todoId: Long, request: TodoUpdateRequest, memberId: Long): TodoResponse {

        val todo: Todo =
            todoRepository.findByIdOrNull(todoId) ?: throw ModelNotFoundException("Todo", todoId)

        if (!checkMyTodo(todo.getMember().getId()!!, memberId)) {
            throw UnAuthorizeException("자신의 게시글이 아닙니다. 수정할 수 업습니다.")
        }

        if (todo.getDone()) {
            throw IllegalStateException("이미 완료된 할 일입니다. 수정할 수 없습니다.")
        }

        checkTitleAndContent(request.title, request.content)

        todoRepository.save(todo.updateTitleAndContent(request.title, request.content))

        return todo.toResponse(false)
    }

</div>
</details>

<details>
<summary> TodoUpdateRequest </summary>
<div markdown="1">

    data class TodoUpdateRequest(
        val title: String,
        val content: String
    )

</div>
</details>


+ id로 Todo를 찾습니다. 만약 존재하지 않으면 에러를 반환합니다.
+ Todo가 존재할 경우 자신의 Todo이면 제목과 내용을 검사 후 문제 없으면 내용을 수정합니다.

-----

#### 완료 여부 수정하기

<details>
<summary> Controller </summary>
<div markdown="1">

    @PreAuthorize("USER")
    @PatchMapping("/{id}")
    fun updateTodoDone(
        @PathVariable(value = "id") todoId: Long,
        @Parameter(hidden = true) @AuthenticationUserPrincipal userPrincipal: UserPrincipal?
    ): ResponseEntity<TodoResponse> {
        return ResponseEntity.status(HttpStatus.OK).body(todoService.updateTodoDone(todoId, userPrincipal?.id!!))
    }

</div>
</details>

<details>
<summary> Service </summary>
<div markdown="1">

    fun updateTodoDone(todoId: Long, memberId: Long): TodoResponse {

        val todo: Todo =
            todoRepository.findByIdOrNull(todoId) ?: throw ModelNotFoundException("Todo", todoId)

        if (!checkMyTodo(todo.getMember().getId()!!, memberId)) {
            throw UnAuthorizeException("자신의 게시글이 아닙니다. 수정할 수 업습니다.")
        }


        todo.updateDone()

        todoRepository.save(todo)

        return todo.toResponse(false) // 내거는 좋아요 불가
    }

</div>
</details>

+ Todo가 존재하고 자신의 Todo인 경우 완료 여부를 수정합니다.
+ True -> False / False -> True
----------------

<details>
<summary> Controller </summary>
<div markdown="1">

    @PreAuthorize("USER")
    @DeleteMapping("/{id}")
    fun deleteTodo(
        @PathVariable(value = "id") todoId: Long,
        @Parameter(hidden = true) @AuthenticationUserPrincipal userPrincipal: UserPrincipal?
    ): ResponseEntity<Unit> {

        return ResponseEntity.status(HttpStatus.NO_CONTENT).body(todoService.deleteTodo(todoId, userPrincipal?.id!!))
    }

</div>
</details>

<details>
<summary> Service </summary>
<div markdown="1">

    fun deleteTodo(todoId: Long, memberId: Long): Unit {

        val todo: Todo =
            todoRepository.findByIdOrNull(todoId) ?: throw ModelNotFoundException("Todo", todoId)

        if (!checkMyTodo(todo.getMember().getId()!!, memberId)) {
            throw UnAuthorizeException("자신의 게시글이 아닙니다. 삭제할 수 없습니다.")
        }


        todoRepository.delete(todo)
    }

</div>
</details>

+ Todo가 존재하고 자신의 Todo이면 삭제합니다.

