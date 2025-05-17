## Personal Information
- **Name:** Ömer Faruk Bayram  
- **Student ID:** 2023400333
- **Group Number:** 3  

## Tasks & Contributions

1. **Backend Team Leadership**  
   - Guided and coordinated the backend sub-team through project planning, code reviews, and weekly communications.  
   - Managed GitHub issues and pull requests: created, prioritized, and assigned backend tasks (e.g., folder structure, API design, bug fixes).  
   - See [Backend issues opened by me](https://github.com/bounswe/bounswe2025group3/issues?q=is%3Aissue%20%20author%3Aomerfaruqb)

2. **Domain-Driven Project Structure & Task Distribution**  
   - Designed and implemented the domain-driven folder layout, creating apps: `authentication`, `waste`, `challenges`, `user`, `leaderboard`, `notifications`, `rewards`, `community`, `course`, `goals`, and `session`.  
   - Though the branch is deleted, from some pr's the commits can be traced. See [feat/waste pr's](https://github.com/bounswe/bounswe2025group3/pull/89)
   - Since I made the task distribution generally, I tackled with the merges and pull requests a lot. Here is a list of them [pr list](https://github.com/bounswe/bounswe2025group3/pulls?q=is%3Apr+user%3Aomerfaruqb) 
   - Broke down features into tickets and assigned them: you can see the issues in the [above link](https://github.com/bounswe/bounswe2025group3/issues?q=is%3Aissue%20%20author%3Aomerfaruqb) and others opened by me.

3. **Waste Log Feature Implementation**  
   - Developed Django models, serializers, viewsets, and routes for waste logging and subcategory management.  
   - See [Waste Log Implementation PR](https://github.com/bounswe/bounswe2025group3/pull/89)  
   - Integrated with frontend for CRUD functionality.

4. **Authentication & Authorization**  
   - Configured custom user model and set up JWT-based auth using `dj-rest-auth` and `django-allauth`.  
   - Implemented GitHub OAuth login.  
   - See [Authentication PR](https://github.com/bounswe/bounswe2025group3/pull/85)

5. **Deployment to Render**  
   - Wrote [`render.yaml`](https://github.com/bounswe/bounswe2025group3/blob/main/render.yaml) to deploy backend, frontend, and PostgreSQL database.  
   - Set up environment variables and deployment flow.

6. **Support for API Documentation**  
   - Helped configure **drf-spectacular** to generate OpenAPI 3.0 schema with Swagger and ReDoc UIs.  
   - Added example `@extend_schema` docstrings. 
   - See the [Developer Docs Page](https://github.com/bounswe/bounswe2025group3/blob/main/practice-app/backend/docs/api_documentation_guide.md) . This shows the documentation page i created for other developers in the team. I routed openAPI documentation to be served on the local host as seen in the docs.
