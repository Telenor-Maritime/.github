# Organization profile

This is our **organizing guide**—the single reference for how we organize repositories, manage access, and work across the organization. We use it internally only; the org has no public-facing profile.

---

## What we do here

- **Repositories** are organized in a clear, flat structure—by **product** or **platform**.
- **Access** is managed via **GitHub Teams** (no ad-hoc per-repo permissions).
- **Naming**, **topics**, and **templates** are used consistently so everything is easy to find and reuse.

---

## Repository structure

We use one of two patterns (or a mix, agreed per area):

### Product-based

Group by **product**, then by service type:

```
productA/
  backend/   → productA-auth-service, productA-api-service
  frontend/  → productA-web-ui, productA-mobile-app
productB/
  service/   → productB-data-service
```

Use when: teams own a product end-to-end and repos are clearly tied to that product.

### Platform-based

Group by **technical domain** (shared services, platform):

```
platform/
  devops/        → config-repo, kubernetes-setup, pipelines-repo
  microservices/ → auth-service, data-service
  frontend/      → web-ui, mobile-app
  shared/        → shared-library, shared-infra
```

Use when: you have cross-product shared services or platform/DevOps-focused teams.

**Naming:** Prefer descriptive names like `productA-backend-auth-service`. Use **repository topics** (e.g. `productA`, `backend`, `microservice`) to make repos discoverable.

---

## Access and teams

- **All repository access is via GitHub Teams.** No one-off individual repo permissions.
- Examples:
  - **Product teams:** e.g. `ProductA-Team` → Write to all `productA` repos.
  - **Domain teams:** e.g. `Backend-Team`, `Ops-Team` → Access by domain (backend, devops, etc.).
  - **Shared:** e.g. `Shared-Team` → Read/Write to `shared/*` repos.

| Team          | Repositories      | Access |
| ------------- | ----------------- | ------ |
| ProductA-Team | productA-\*       | Write  |
| Ops-Team      | devops/\*, config | Admin  |
| Shared-Team   | shared/\*         | Write  |

- **Department-based teams** (e.g. Developers, Operations) can be mapped to the same structure; assign repo access by what each department needs.
- **New repo:** Create it under the right product/platform path and add the right team(s). Don’t create repos without a clear owner team.

---

## How we work (GitHub features)

1. **GitHub Actions**  
   Use for CI/CD and automation. Reusable workflows live in a dedicated repo (e.g. `devops-pipelines`).

2. **Branch protection**  
   Protect `main` and `release` with required reviews and status checks.

3. **Repository templates**  
   Use org templates for new projects (e.g. `backend-template`, `frontend-template`) so structure and defaults are consistent.

4. **Discussions & Projects**  
   Use **Discussions** for design and Q&A; use **Projects** for cross-repo work and roadmap.

---

## What you should do

- **Before creating a repo:** Decide product vs platform, pick the right parent “folder” and name, and assign the owning team(s).
- **When naming:** Use our conventions and add **topics** so others can find the repo.
- **Access:** Request access via the right **Team**; admins grant team membership, not direct repo access.
- **New to the org?** Start here—this README is our organizing guide.
- **Audits:** We periodically review team memberships and repo permissions to keep things clean and scalable.

---

## Quick reference

| Need to…              | Do this…                                                           |
| --------------------- | ------------------------------------------------------------------ |
| Find repos by product | Browse by product/area; use topics.                                |
| Get access to a repo  | Join the right GitHub Team.                                        |
| Create a new repo     | Use a template; put it under product/platform; add teams & topics. |
| Add CI/CD             | Use Actions; reuse workflows from `devops-pipelines` (or similar). |
| Propose structure     | Discuss with platform/DevOps leads.                                |
