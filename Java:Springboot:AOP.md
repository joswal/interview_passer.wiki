    This is for Questions related to Aspect Oriented Programming specifically in Spring Boot

1. <details>
     <summary> How is an annotation Implemented in Springboot and what are some common annotations and how they work?</summary>

     **Answer:**
     In Spring Boot, annotations are implemented using Java’s reflection mechanism and Aspect-Oriented Programming (AOP) to provide declarative programming capabilities. These annotations help in configuring beans, defining dependencies, handling transactions, and much more. Custom annotations using Java’s **@Retention** for making the annotation available at runtime and **@Target** for specifying where the annotation can be used.

    Here’s how annotations work in Spring Boot:
    - **Reflection API**: Spring scans classes at runtime and detects annotations to apply corresponding behaviors.
    - **Aspect-Oriented Programming (AOP)**: Some annotations (like **@Transactional**, **@Async**) use proxies or bytecode manipulation to apply cross-cutting concerns.

    Here are some examples of common annotations in springboot and how they work:
    - **Component Scanning Annotations**: these annotations mark classes as Spring-managed components so that Spring can scan for them using **@ComponentScan** and registers them as beans. Common examples include **@Component**, **@Service**, **@Repository**, **@Controller**.
    - **Dependency Injection Annotations**: these annotations are used for depedency injection (constructor, field, or setter injection). Spring’s **BeanPostProcessor** resolves and injects dependencies at runtime. examples are **@Autowired**, **@Inject**.
    - **Configuration and Bean Annotations**: these annotations are used to define custom Beans in Spring Application context. Examples are **@Configuration**, **@Bean**
    - **Web Annotations**: these annotations are used in Spring applications to define REST APIs. examples are **@RestController**, **@RequestMapping** and **@PostMapping**
    - **Transaction Management Annotations**: these annotations use Spring AOP (proxy-based or AspectJ) to manage transactions at method level. Examples are **@Trasactional**.
   </details>

1. <details>
     <summary> How is @Transactional annotation implemented?</summary>

     **Answer:**
     The **@Transactional** annotation in Spring Boot is implemented using Spring AOP (Aspect-Oriented Programming) and Proxy Pattern. It manages database transactions automatically, ensuring atomicity, consistency, isolation, and durability (ACID properties).

    When you annotate a method with @Transactional; to make it work internally, Spring does the following:
    - Creates a Proxy:
      - If your class is an interface-based Spring bean, Spring uses JDK dynamic proxies.
      - If it’s a regular class, Spring uses CGLIB proxies.
    - Intercepts Method Calls:
      - The proxy intercepts the method call before execution.
    - Manages Transactions:
      - Begins a transaction before method execution.
      - If the method completes successfully, it commits the transaction.
      - If the method throws an unchecked exception (RuntimeException), it rolls back the transaction.
      - Checked exceptions (Exception) do not trigger a rollback unless explicitly configured.
    - Delegates Execution:
      - Executes the actual method inside a transaction.
   </details>