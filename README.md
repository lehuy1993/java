Dưới đây là **bộ câu hỏi được chọn lọc — “thực tế nhất”, “hay gặp nhất” và “bị hỏi nhiều nhất”** khi phỏng vấn Java + Spring Boot (Junior → Middle → Senior).
Tổng số rút gọn còn **~80 câu**, chia theo nhóm, đủ dùng khi phỏng vấn thật.

---

# I. JAVA CORE – CÂU HỎI THỰC TẾ NHẤT (20 câu)

1. Java là gì? Tính chất “Write once, run anywhere”.
2. JVM, JRE, JDK khác nhau thế nào?
3. Bytecode là gì?
4. 4 tính chất OOP? Ví dụ thực tế.
5. Constructor là gì? Có các loại nào?
6. Overloading vs Overriding.
7. Interface vs Abstract class.
8. this và super dùng khi nào?
9. static là gì? static method có nhược điểm gì?
10. final là gì? Khác nhau ở class/method/variable.
11. Immutable object là gì? Tại sao String immutable?
12. String Pool hoạt động thế nào?
13. So sánh String vs StringBuilder vs StringBuffer.
14. equals() vs == khác nhau?
15. hashCode() dùng để làm gì?
16. Tại sao phải override cả equals() và hashCode()?
17. Wrapper class, Auto-boxing và Unboxing.
18. Pass-by-value trong Java là gì? Dễ nhầm chỗ nào?
19. Java có multiple inheritance không?
20. Lambda expression và Functional interface.

---

# II. COLLECTION & GENERICS – CÂU HỎI THỰC TẾ NHẤT (15 câu)

21. Collection Framework là gì?
22. List, Set, Map khác nhau thế nào?
23. ArrayList vs LinkedList → khi nào dùng cái nào?
24. HashMap hoạt động nội bộ thế nào (hash, bucket, resize)?
25. HashMap vs ConcurrentHashMap.
26. Khi nào HashMap chuyển bucket từ list sang tree? (Java 8)
27. Iterator là gì?
28. Fail-fast vs Fail-safe iterator.
29. Comparable vs Comparator.
30. Generics là gì? Tại sao dùng?
31. Type erasure là gì? Ảnh hưởng gì?
32. Wildcard: ?, ? extends, ? super khác gì nhau?
33. LinkedHashMap dùng để làm gì? LRU cache?
34. Khi nào nên dùng CopyOnWriteArrayList?
35. Tại sao ArrayList không thread-safe?

---

# III. EXCEPTION – CÂU HỎI THỰC TẾ NHẤT (6 câu)

36. Checked vs Unchecked exception.
37. Error vs Exception.
38. try–catch–finally hoạt động thế nào?
39. throws vs throw khác nhau?
40. Custom exception dùng khi nào?
41. Best practice khi xử lý exception.

---

# IV. MULTITHREADING – CÂU HỎI CẬP NHẬT, HAY GẶP (12 câu)

42. Process vs Thread.
43. Thread lifecycle.
44. Runnable vs Callable.
45. synchronized là gì? synchronized block vs method?
46. Deadlock là gì? Ví dụ.
47. Race condition là gì?
48. volatile dùng khi nào?
49. ExecutorService là gì?
50. Future vs CompletableFuture.
51. ThreadPoolExecutor có bao nhiêu loại pool?
52. Semaphore vs CountDownLatch.
53. ThreadLocal dùng khi nào?

---

# V. JVM & HIỆU NĂNG – CÂU HỎI THỰC TẾ (10 câu)

54. JVM memory structure gồm những vùng nào?
55. Heap vs Stack.
56. ClassLoader là gì?
57. Garbage Collector hoạt động thế nào?
58. Minor GC vs Major GC khác gì?
59. G1 GC là gì?
60. Khi nào xảy ra OutOfMemoryError: Heap Space?
61. Khi nào xảy ra OutOfMemoryError: Metaspace?
62. Memory leak là gì?
63. Công cụ optimize, profile ứng dụng Java (JFR, JVisualVM, YourKit).

---

# VI. SPRING BOOT – CÂU HỎI 100% PHỎNG VẤN (20 câu)

### Spring Core

64. IOC/DI là gì?
65. Bean trong Spring là gì? Bean scope?
66. @Component, @Service, @Repository khác nhau?
67. @Autowired hoạt động như thế nào?
68. Constructor injection vs Field injection.
69. ApplicationContext là gì?
70. Bean lifecycle (init, destroy).
71. @Configuration và @Bean khác gì nhau?
72. AOP là gì? JoinPoint, Advice, PointCut?

### Spring Boot

73. Spring Boot Starter là gì?
74. @SpringBootApplication gồm những gì?
75. AutoConfiguration hoạt động thế nào?
76. Actuator dùng để làm gì?
77. Cách cấu hình profile dev/test/prod.
78. @ConfigurationProperties dùng khi nào?
79. CORS là gì? Cách enable?

---

# VII. SPRING MVC & REST API – THỰC TẾ NHẤT (12 câu)

80. REST là gì?
81. Các phương thức HTTP? Ý nghĩa?
82. Idempotent là gì?
83. @RestController vs @Controller.
84. @RequestParam vs @PathVariable.
85. @RequestBody hoạt động thế nào?
86. DTO dùng để làm gì?
87. Validation: @Valid, @NotNull…
88. @ExceptionHandler và @ControllerAdvice.
89. Các status code phổ biến.
90. Pagination chuẩn nên implement thế nào?
91. CORS là gì? Khi nào lỗi? (Frontend rất hay bị)
GRAPHQL trong java

---

# VIII. SPRING SECURITY – CÂU HỎI PHỔ BIẾN (8 câu)

92. Authentication vs Authorization.
93. Filter Chain trong Spring Security 6.
94. BCrypt dùng để làm gì?
95. JWT là gì? Hoạt động thế nào?
96. OAuth2 là gì?
97. CSRF là gì?
98. Basic Auth vs Bearer Token.
99. Tùy chỉnh UserDetailsService thế nào?

---

# IX. JPA/HIBERNATE – CÂU HỎI THỰC TẾ NHẤT (12 câu)

100. ORM là gì?
101. JPA vs Hibernate.
102. Entity là gì?
103. @OneToOne, @OneToMany, @ManyToMany.
104. FetchType LAZY vs EAGER.
105. N+1 query là gì?
106. Cách tránh N+1 (JOIN FETCH, @EntityGraph…).
107. @Transactional hoạt động thế nào?
108. CascadeType dùng khi nào?
109. @JoinColumn vs @JoinTable.
110. Dirty checking là gì?
111. Tại sao không nên return Entity ra API?

---

# X. MICROSERVICES – CÂU HỎI THỰC TẾ (8 câu)

112. Microservices là gì?
113. API Gateway là gì?
114. Service Discovery (Eureka/Consul).
115. Circuit Breaker (Resilience4j) là gì?
116. Distributed tracing là gì?
117. Message Queue (Kafka/RabbitMQ) dùng khi nào?
118. Saga pattern là gì?
119. Idempotency trong microservices?

---

# XI. DATABASE & CLOUD – THƯỜNG GẶP (6 câu)

120. Connection Pool là gì?
121. HikariCP là gì? Vì sao nhanh?
122. Caching (Redis) trong Spring Boot.
123. Pagination DB làm việc thế nào?
124. Database Migration (Flyway/Liquibase).
125. SQL vs NoSQL → khi nào chọn cái nào?

---


