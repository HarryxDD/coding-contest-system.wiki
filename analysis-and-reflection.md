# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>

</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection

---

# Mubeen Khan

## Future Work

Caching could be extended to more endpoints like judging criteria and judge assignments since they change rarely. Hypermedia links could also be added to every resource response, not just submissions. A notification system would be a useful addition too, something simple like alerting team members when their submission gets scored.

## Lessons Learnt

I would use MongoDB instead of PostgreSQL if starting over. The relational schema felt heavier than needed for this project and I am more comfortable with a document model. I would also spend more time on database design before writing any code since we had to revise some decisions mid-project which slowed things down.

The biggest thing I took away was understanding how hexagonal architecture actually works in practice. Reading about it is one thing but implementing it across 9 modules made it click in a way that theory alone never would have.

## Comments about the project

Database design was the hardest part. Getting the relationships right between all the entities took a few iterations and some early decisions needed to be reworked. Once the architecture was solid, adding new endpoints in NestJS was straightforward since the pattern is consistent across modules.

## Comments about the course

Good practical course that covers the full backend development cycle. The feedback from the teaching staff during meetings was particularly useful. Instead of just pointing out problems, the questions raised made us think about why we made certain choices, which genuinely improved our understanding of REST principles.

---

# Vu Truong

## Future Work
For future work, I would focus on the deployment side by adding HTTPS and setting up CI/CD for smoother updates. A logging mechanism to track API health is also something we really need. Besides that, I would improve authentication by adding third-party login options. That would make the API much easier to integrate with other tools, so it could be used for various university contests.

## Lessons Learnt
My biggest takeaway was learning about Hexagonal Architecture. It is a fantastic pattern for keeping applications loosely coupled, which is incredibly useful for enterprise software. It also gives us the flexibility to swap databases easily, like moving to MongoDB as Mubeen suggested.

Another huge lesson was working with Personal Access Tokens. I had only ever used JWT for authentication before. Lecturer Ivan pointed us toward PATs, and it gave me a totally new perspective on how enterprise applications and third-party integrations handle security.

Deploying to the cloud was another great learning moment. Our team worked together to figure out how to deploy the application to CSC cPouta using an instance with a public IP.

Finally, writing the documentation was helpful. It looks professional, and honestly, writing it made us understand our own project much better. Furthermore, anyone joining the team later can easily read it and dive right into the work.

## Comments about the project
The project was definitely challenging, but I believe that we delivered a solid product. The hardest part for me was the Personal Access Tokens, simply because I had never used them before and had to build my knowledge from scratch. In the end, we feel the project is very polished. It is one of the most complete products I have ever built.

## Comments about the course
The teamwork was excellent, and the feedback from our lecturer during meetings was incredibly helpful. I really liked the course structure. It covered the entire backend development cycle and gave us a solid foundation in designing and implementing RESTful APIs. I learned a massive amount, and I believe this is a great course for CSE students to learn how to work professionally while building strong technical skills.

---

# Eshmam Rayed

## Future Work

WebSocket support would be a valuable addition so clients can receive real-time score updates instead of polling the API repeatedly. More focused unit tests at the service layer would also strengthen the test suite alongside the existing E2E tests. On the infrastructure side, adding HTTPS and a proper CI/CD pipeline would make deployments cleaner and more reliable.

## Lessons Learnt

My background is mostly in deep learning and Python research, so this project pushed me into unfamiliar territory. TypeScript, NestJS, and even drawing state diagrams were all new to me coming in. What surprised me most was how much structure a well-designed backend needs compared to research code. Hexagonal architecture in particular was a concept I had never worked with before, and seeing how it separates business logic from infrastructure across all the modules made a lot of sense once I understood it. I also learned how Personal Access Tokens work in practice, which gave me a new perspective on API security beyond just JWT.

## Comments about the project

The learning curve at the start was steep since I was picking up a new language and framework while also trying to contribute meaningfully to the project. The entity relationships and how TypeORM handles them were particularly tricky early on. Once the patterns became familiar though, things moved much faster. The part I found most satisfying was seeing the scores module come together with proper judge assignment validation and max score checks all working correctly.

## Comments about the course

The course was a good complement to my research background. It gave me exposure to the kind of structured, production-oriented development that is quite different from academic code. The feedback during sessions was honest and specific, which I appreciated. It raised questions that made us defend our design decisions rather than just accepting them, and that kind of critical thinking is useful regardless of what kind of software you are building.

---

# Muhammad Abdur Rehman

## Future Work

The system can be improved by integrating OAuth2/OpenID Connect and introducing fine-grained token scopes for stronger security. Expanding caching to stable endpoints with selective invalidation would enhance performance. Production readiness can be strengthened through optimized Docker builds, health checks, secure secrets management, and CI/CD pipelines.

## Lessons Learnt

Hexagonal architecture was completely new to me, but I learned how it separates business logic from other parts of the system, making the code easier to manage and extend. I also gained practical knowledge of Personal Access Tokens, which helped me understand API security beyond just using JWT.

## Comments about the project

Understanding entity relationships and TypeORM behavior was challenging in the beginning. Once I got familiar with the patterns, development became much faster. The most satisfying part was building the scores module, especially getting judge validation and score limits working correctly.

## Comments about the course

This course had a good mix of theory and practical work, helping us understand real-world API development. Writing Swagger docs during development was very useful and realistic. Feedback focused on design decisions, which improved our thinking and understanding. Teamwork also helped us learn version control and maintain consistent code.

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| Personal reflection, future work, and course feedback | Mubeen Khan 			| 2h |
| Personal reflection, future work, and course feedback | Vu Truong 			| 2h |
| Personal reflection, future work, and course feedback | Eshmam Rayed 			| 2h |
| Personal reflection, future work, and course feedback | Muhammad Abdur Rehman         | 2h |