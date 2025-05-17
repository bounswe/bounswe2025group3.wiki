## Personal Information
- **Name:** Ömer Faruk Bayram  
- **Student ID:** 2023400333
- **Group Number:** 3  

## Tasks & Contributions

1. **Backend Team Leadership**  
   - Guided and coordinated the backend sub-team through project planning, code reviews, and weekly communications.  
   - Managed GitHub issues and pull requests: created, prioritized and assigned backend tasks (folder structure, API design, bug fixes).

2. **Domain-Driven Project Structure & Task Distribution**  
   - Designed and implemented the domain-driven folder layout, creating apps: `authentication`, `waste`, `challenges`, `user`, `leaderboard`, `notifications`, `rewards`, `community`, `course`, `goals`, and `session`.  
   - Broke down features into clear tickets and distributed them among team members to minimize merge conflicts.

3. **Waste Log Feature Implementation**  
   - Developed Django models, serializers, viewsets and routes for waste logging and subcategory management.  
   - Integrated waste-log endpoints with the front-end, enabling full CRUD operations via REST API.

4. **Authentication & Authorization**  
   - Configured a custom user model and set up JWT-based auth with `dj-rest-auth` + `django-allauth`.  
   - Implemented registration, login/logout, token refresh, password reset, and Google OAuth flows.

5. **Deployment to Render**  
   - Authored `render.yaml` to deploy backend, frontend, and PostgreSQL database to Render.com.  
   - Automated some database initialization scripts and managed environment variables for secure, reproducible deployments.

6. **Support for API Documentation**  
   - Assisted in configuring **drf-spectacular** for OpenAPI 3.0 schema, Swagger UI and ReDoc.  
   - Contributed example `@extend_schema` docs for backend endpoints and helped maintain the developer guide.