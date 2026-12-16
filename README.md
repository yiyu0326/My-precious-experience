我的学习记录

来分享下我的学习经历，我基本都是在网上自学的。知道 GitHub 是个很好的平台，所以打算把自己的想法都更在上面，和更多人交流。

2026.11.23

学习目标

到 2028 年 6 月，打算把 Java 后端和 AI Agent 开发的技能练扎实，做能自己跑起来、能部署、也能讲明白的项目。然后准备实习

学习路线图

1. Java 基础：把面向对象、集合、异常、泛型、基础并发再过一遍，把后端的底子打牢。
2. Web 与数据库：学 HTTP、REST 接口、MySQL 表设计、索引和事务，搞懂服务是怎么收请求、存数据的。
3. Spring Boot 后端开发：学 Spring Boot、Spring MVC 和 MyBatis，做一个对接 MySQL 的校园服务或者任务管理接口。
4. Python 与大模型接口：学 Python、FastAPI 和 Pydantic，对接大语言模型，处理结构化输出和流式响应。
5. 智能体工具调用：让模型根据用户需求自己选工具，应用端校验并执行工具调用，再把结果返回给模型。
6. 整合与工程化：通过接口打通 Java 后端和 Python 智能体服务，学测试、Git、Docker 和 Linux。
7. 检索增强与工作流：补上知识检索、来源引用、状态管理和效果评估，等用得上的时候再学 LangGraph、MCP 和多智能体系统。
8. 按需补后端组件：根据项目需求学 Redis、消息队列，不为了堆技术栈盲目加东西。
9. 实习准备：把项目文档和演示做好，复习数据结构、计算机网络、操作系统、数据库，还有 Java/Spring 的常见考点。

作为初学者经常会觉得内容太多、不知道从哪下手。我知道大方向是 Java 后端和 AI 智能体开发，但具体细节和学习顺序还在慢慢摸。一直在和 GPT 对话一步步梳理路线，后面学到新东西也会持续补充。

2026.11.24

今天正式开始学 Java。主要看了排序算法，熟悉了 ArrayList、Set、Map 这几个常用集合，对相关的数据结构有了初步了解。搞懂了这些容器是怎么存数据、怎么组织的，各自有什么特点、什么时候用。后面会接着在这记录进度，多写代码巩固。

2026.11.26

今天深入看了数据结构里的二叉树和红黑树，理了下它们底层的存储逻辑，还有插入数据的时候怎么转节点、怎么调整结构。发现核心思路和之前学数据库时接触的 MySQL InnoDB 的 B + 树索引挺像的。
另外还看了 Set 集合的体系和哈希表的实现原理，重点研究了 JDK 8 以后哈希表的底层结构 —— 数组 + 链表 + 红黑树，以及对应的功能特点。

2026.11.30

今天把 Java 集合框架从头到尾理了一遍。

先从整体结构说起：Collection 和 Map 是两条并行的线，不是谁包含谁。Collection 下面分 List（有序、可重复、按索引访问）、Set（元素不重复）和 Queue/Deque（队列 / 双端队列）；Map 存的是键值对。一个很重要的点：大部分 Set 其实就是对应 Map 套了层壳 ——HashSet 底层就是只用键的 HashMap，TreeSet 就是只用键的 TreeMap。

然后是 List。ArrayList 底层是 Object 数组，但它不等于数组：Java 数组长度是固定的，ArrayList 是靠申请 1.5 倍大的新数组、拷贝元素、替换引用来实现动态扩容的。还搞懂了容量和 size 不是一回事，底层数组是懒加载的（第一次 add 的时候默认初始容量 10），所以知道元素数量的话提前预设容量很重要。LinkedList 实际没教材里说的那么好用，因为找位置还是 O (n)，做栈和队列用 ArrayDeque 更合适。

Set 部分对比了 HashSet、LinkedHashSet 和 TreeSet：区别主要在有序性和怎么判断重复 —— 哈希实现的用 hashCode 加 equals，树实现的用 compare () 返回 0 来判断。

HashMap 是看得最细的。JDK 8 里是数组 + 链表 + 红黑树。容量永远是 2 的幂，这样就能用`(n - 1) & hash`代替取模。哈希值会做一次扰动`h ^ (h >>> 16)`，让高位也影响桶的选择。冲突的元素先链成链表，当一个桶里有 8 个节点且总桶数≥64 的时候，链表就转成红黑树；节点降到 6 个又转回链表。负载因子 0.75，扩容的时候数组翻倍，用高低位拆分的方式重新分配元素。还了解了 LinkedHashMap 的访问顺序模式可以做 LRU 缓存，还有 ConcurrentHashMap 从分段锁进化到逐桶锁的原理。

最后是 TreeSet 和 TreeMap。核心就是：TreeSet 本质上就是调用`TreeMap.put(element, PRESENT)`，共用一棵红黑树，时间复杂度都是 O (log n)。区别只在存的东西：一个存单个元素，一个存键值对；一个按元素排序，一个按键排序；一个用 compare () 判重，一个用 equals ()。把 API 挨个对比了一遍 ——first/last、floor/ceiling、lower/higher、subSet/subMap—— 注意范围方法返回的是实时视图，左闭右开。最后整理了踩坑点：compare () 决定相等、自然排序下的 null 处理、键要能相互比较、put 会静默覆盖值之类的。

实际用下来的感觉：平时写代码 ArrayList 加 HashMap 基本能覆盖绝大多数场景；只有真的需要范围查询、找邻近值的时候，才用得上树结构的集合。

2026.12.1

今天学了不少东西。把 Java 集合收尾了，TreeMap 和 TreeSet 都看完了。接着过了一遍 Java 的异常处理。打算很快开个项目，边做边学 Spring Boot、MyBatis 这些框架。现在感觉知识点还没串起来，还是得动手做项目才能真正吃透。

2026.12.3

学完了 Python 基础语法。位运算还挺有意思的 —— 与、或、左移右移。之后开始动手做一个 AI 医疗助手的项目练手。今天学了怎么配置和调用接口，也发现 Lombok 的 @Data 注解生成 getter setter 是真的方便。

2026.12.12

今天把 Spring Boot 的核心概念和三层架构的规范理清楚了，也对着自己项目里的登录接口从头到尾捋了一遍。

核心知识点这块：搞懂了 @Component、@Service、@RestController 这些注解到底是啥、有啥区别 —— 本质都是把类交给 Spring 容器管理成 Bean，只是用来区分不同层级而已；明白了 Spring Bean 默认是单例的，并发的时候要注意什么，还有配合 @RequiredArgsConstructor 用构造器注入的标准写法。

把 Web 项目三层的分工理清楚了：Controller 层收前端请求、返回统一结果；Service 层写业务逻辑；Mapper 层和数据库打交道。也学了 DTO 的用法，知道用 DTO 传数据可以藏住敏感字段、把数据库表和接口解耦，还有用 @Builder 链式组装对象的写法。

对着项目把登录接口的完整流程顺了一遍：前端发请求→Controller 收参数→Service 处理业务→Mapper 查数据库→生成 Token→转换器组装返回的 DTO→返回给前端。过程中还发现自己代码里一个逻辑错误：登录查询条件里错把邮箱和密码匹配了，正确的应该是按用户名或者邮箱查账号，密码单独用 BCrypt 去校验。

2026.12.14
今天复习了 Java 面向对象相关内容：抽象类不能直接实例化，普通子类继承时必须实现全部抽象方法，抽象子类则可以选择不实现；接口是一种规范契约，Java8 之后除了抽象方法，还支持 default 默认方法、static 静态方法；super 关键字只能访问直接父类，不存在 super.super 这种写法；JavaBean 是用于封装数据的规范类，要注意和 Spring 中用来注入对象的 @Bean 注解区分开。同时学习了 Spring Security 结合 JWT 做权限控制，CSRF 攻击利用浏览器自动携带 Cookie 的特性伪造跨站请求，我的思路是本项目把凭证放在 Authorization 请求头使用 Bearer JWT，不再依靠 Cookie 自动携带身份凭证，因此选择关闭 CSRF 校验；再配置 STATELESS 无会话模式，让 Spring Security 不再创建、依赖 HttpSession，适配 JWT 无状态的设计思路，也避免 CSRF 和 Session 机制产生冲突。整体设计思路是自定义 JWT 过滤器提前解析校验 token，校验通过后将认证信息存入 SecurityContext，再通过白名单配置公开路径直接放行，其余接口都要求完成认证；JWT 和 Session 两种认证方案各有优劣，Session 便于实时踢下线，JWT 更适合集群部署，但默认情况下签发后的 token 不容易撤销，选型时要根据业务需求取舍。另外学习了 @Bean 注解，它修饰在方法上，作用是把该方法返回的对象交给 Spring 容器管理，方法可以无参，也可以带参；不带额外注解的参数默认会从 Spring 容器中寻找已经存在的 Bean，基础类型、字符串不能直接自动注入，需要搭配 @Value 等方式处理。@Component 则标注在类上，Spring 通过包扫描自动帮我们创建实例；@Bean 适合第三方类、框架组件、需要手动控制对象创建流程的场景，@Component 适合自己编写、可以修改源码的业务类和工具类。在 @Configuration 配置类内部直接调用 @Bean 方法，会被 Spring 代理拦截，拿到容器里的单例，而不是重复新建对象；其他地方不能直接调用这个方法获取实例，要使用注入的方式。我们项目里通过 @Bean 构建过滤器，再添加到安全过滤链中，过滤器本身的类定义、内部逻辑和入参规则保持不变，区别只在于这个实例是否被 Spring 容器托管。

2026.12.14
今天学习了 SpringBoot 后端完整请求链路以及 JWT 认证相关内容，浏览器发出 HTTP 请求后，首先由内嵌 Tomcat 服务器接收，Tomcat 来自 spring‑boot‑starter‑web 的间接传递依赖，不需要手动安装外部 Tomcat，它负责监听端口、接收网络请求、维护线程池，执行 Filter 和 Servlet。Servlet 是一套规范，提供 HttpServletRequest、HttpServletResponse、Filter 等 API，SpringBoot3 使用 jakarta.servlet 包，response.getWriter () 可以获取字符输出流，用来手写返回给前端的 JSON 内容，使用时必须先设置状态码和响应头，再执行输出，如果直接返回不继续向后处理需要 return，避免出现 response 已提交的异常。DispatcherServlet 是 SpringMVC 的核心 Servlet，负责把请求分发到 Controller。

完整的请求流转顺序为浏览器 HTTP 请求到达 Tomcat，接着进入 Filter 过滤器链，Filter 属于 Tomcat 容器层面，执行时机早于 SpringMVC 和 Controller，适合做 JWT 校验、跨域、编码处理，我们编写的 JWT 过滤器基于 OncePerRequestFilter 实现，先通过 StringUtils.hasText 判断 token 是否存在有效内容，如果存在合法 token 就解析 token，往 SecurityContextHolder 安全上下文存入用户认证信息，调用 filterChain.doFilter 放行请求；如果没有或者 token 无效，就要调用 clearSecurityContext 清理安全上下文，直接通过 response 输出 401 错误响应并且 return 不再放行。SecurityContextHolder 底层使用 ThreadLocal 绑定 Tomcat 当前线程，因为 Tomcat 线程池会复用线程，如果不清理上下文，上一个请求残留的用户身份会被下一个请求读取，造成身份串号的安全漏洞。经过过滤器链之后请求来到 DispatcherServlet，再进入 Controller 控制层，Controller 接收前端参数，调用 Service，封装返回结果；Service 业务层处理业务逻辑、控制事务，不直接接触 HTTP 对象；Mapper 属于数据访问层也就是 DAO 层，基于 MyBatis 执行 SQL 完成数据库读写，Mapper 只做数据操作，不编写业务逻辑；之后访问 MySQL 数据库，查询的数据再沿着原链路反向返回给前端。

项目分层里，Filter 属于 web 接入层，Controller 是控制层，Service 是业务层，Mapper 是数据访问层；Entity、DTO、VO 属于数据模型载体，并不是逻辑层级，Entity 对应数据库表，DTO 用于层与层之间传输数据；Util 工具类属于基础设施，存放 JwtTokenUtil、ResponseUtil 这类通用工具，分层遵循上层调用下层，下层不能反向依赖上层的原则。同时区分 Filter 和 Interceptor，Filter 属于 Servlet 容器，Interceptor 属于 SpringMVC 内部组件。

本次遇到的报错问题里，com 和 org 只是包命名约定，com 多用于业务项目，org 多用于开源框架，语法上没有区别；两个不同包下类名同为 HttpStatus，不能同时单类型导入，会出现 IDE 报红，只保留需要的那一条导入即可；switch 表达式语法需要用变量接收返回结果，同时必须写 default 分支穷尽枚举所有情况，否则编译报错；Mapper 接口需要添加 @Mapper 注解或者启动类配置 @MapperScan，否则 Spring 无法生成代理对象。Filter 手动输出响应的常规写法为先设置状态码，再设置 contentType 和字符编码，最后写入 json 字符串。开发中需要注意几个坑，Filter 直接写响应之后必须 return，不能继续执行放行方法；token 无效时一定要清理 SecurityContext 防止身份串号；getWriter 调用要放在设置状态码、响应头之后。

2026.12.16
今天学习了 Java 基础和 JWT 校验相关内容：区分了基本类型与包装类，int、long 这类基本类型不能为 null，无法和 null 比较，而 Integer、Long 包装类可以为 null，泛型和集合只能使用包装类，包装类存在自动装箱拆箱机制，null 拆箱会抛出空指针异常，数值比较包装类应当使用 equals，避免 == 受缓存池影响出现意外结果；boolean 基本类型的 getter 方法遵循 JavaBean 规范命名为 isXxx，Boolean 包装类一般生成 getXxx。在 JWT 取值时，asLong () 返回的是 Long 包装类，如果用 long 基本类型接收会存在语法报错和空指针风险，拿到 claim 的值后需要判空校验。我们自定义了 TokenVerifyResult 作为校验返回对象，增加 boolean 类型的 valid 字段标识 token 是否有效，统一返回对象、不再返回 null，简化上层判断；手写的 isValid () 方法符合规范，IDEA 提示只是推荐使用 Lombok 的 @Getter 自动生成 getter，属于优化建议，不是代码错误，同时注意 Java 构造方法不能像 JS 一样写键值对形式传参，需要按顺序传入参数。