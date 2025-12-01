To run an update to the EF do this. 

dotnet ef migrations add InitialCreate --context Ccd.Bidding.Manager.Library.EF.Dbc -o "EF/Migrations"

**Deployment Workflow: Dev → Staging → Main**

**Diagram**

```
[Dev] → [Staging] → [Main]
```

**Overview**
This workflow defines a predictable, controlled path for code to move from development to production-ready state. It is designed for single developers or small teams that want a clear staging step before code is released, with automated build and deployment for verification, but without any automatic promotion to production.

**Branches**

* **Dev**:
  The active integration branch where all new features, fixes, or experimental work converge. Developers work in temporary issue branches and open pull requests (PRs) into `dev`. The `dev` branch serves as the first aggregation point for changes, allowing you to confirm functionality before staging.

* **Staging**:
  The pre-release branch. Once a set of changes in `dev` is considered ready for wider testing, you create a PR from `dev` into `staging`. The merge triggers the CI/CD pipeline to build and deploy a prerelease. This allows validation of installation, integration, and overall behavior in an environment that mirrors production. Only after testing and approval do changes move forward.

* **Main**:
  The production-ready branch. Merges into `main` occur via a PR from `staging` once all testing on the pre-release has passed. The merge into `main` triggers the final build and deployment pipeline, producing a stable release that can be consumed by end users. `main` represents the canonical source of production-ready code.

**Workflow Steps**

1. **Develop in Issue Branches**

   * Create a temporary branch for each issue or feature.
   * Work locally, test changes, then open a PR into `dev`.
   * Upon merge into `dev`, the integration pipeline runs basic automated tests to ensure code cohesion.

2. **Prepare a Staging Release**

   * Open a PR from `dev` into `staging` when the integrated changes are ready for pre-release validation.
   * The CI/CD system automatically builds and deploys the staging environment.
   * Conduct thorough testing of the prerelease, including installation, integration, and manual verification as needed.

3. **Promote to Production**

   * Open a PR from `staging` into `main` once testing is complete.
   * Merge triggers the production build and deployment pipeline.
   * The deployed release on `main` is considered stable and ready for end users.

**Guidelines and Best Practices**

* Keep issue branches short-lived to minimize conflicts and maintain focus.
* Regularly merge changes from `dev` into `staging` to ensure pre-release builds reflect all approved work.
* Use PR reviews even when working alone to maintain discipline and traceability.
* Staging builds must pass all tests before any merge into `main`.
* Maintain a clear naming convention for PRs and branches to avoid confusion.

**Summary**
This workflow provides a structured, repeatable path for code from development to production. By explicitly separating `dev`, `staging`, and `main`, it enables controlled pre-release testing while keeping production deployments stable. Automation handles building and deployment at each transition point, reducing manual steps and the risk of mistakes.