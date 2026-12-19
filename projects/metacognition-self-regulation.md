# Educational platform for metacognition and self-regulation

[Back to profile](../README.md) · [Perfil en español](../README_ES.md)

**Context:** collaborative Software Engineering degree project at Universidad de Cundinamarca. Formal academic period: November 2025–November 2026. Formal degree conferral is pending.

## Problem and objective

The project combines an educational web platform with an academic data science workflow to organize questionnaires, evaluations and exploratory results concerning university students' metacognitive and self-regulation skills. Software implementation and experimental research are presented with separate limits.

## Architecture

```mermaid
flowchart LR
  Browser[Web interface] --> Frontend[Next.js and React]
  Frontend --> API[Express REST API]
  API --> ORM[Prisma ORM]
  ORM --> DB[(MySQL)]
  API --> ML[Python FastAPI inference service]
  Research[Authorized research workflow] --> Artifacts[Reviewed model artifacts]
  Artifacts --> ML
```

The frontend uses TypeScript, Next.js, React and Tailwind CSS. The backend is organized into routes, validation, controllers, services and repositories. Prisma provides relational persistence in MySQL. The inference service is separate from browser access and is called through the backend.

## Functional modules and integration

- Authentication, sessions and authorization by role and resource scope.
- Academic management, questionnaire configuration and evaluation assignment.
- Answer persistence, progress tracking and evaluation completion.
- Inference requests, response validation and storage of prediction results.
- Role-specific dashboards and operational trends.

The API applies authorization on the server. Authentication uses JSON Web Tokens. The browser session implementation uses local storage, which requires particular care against unauthorized script execution. This overview does not assert that the application has passed a production security assessment.

## Data science workflow

The research notebooks cover dataset understanding, cleaning, preprocessing, feature engineering, exploratory analysis, training, evaluation, interpretability and artifact export. Verified libraries include Python, Pandas, NumPy, scikit-learn, XGBoost and Matplotlib.

The implemented classification workflow compares SVM, Random Forest and XGBoost. The training target is **self-reported dropout intention**, not observed dropout. Experimental evaluation uses a held-out split and classification metrics, including precision, recall, F1 and ROC-AUC. No performance percentage is presented here without the full authorized experimental context.

The application integrates inference through a defined feature contract and a separate HTTP service. Experimental metrics do not establish scientific efficacy, psychological diagnosis, generalization to other populations or guaranteed production performance.

## Contribution and working method

Santiago Andrés Ávila Bohórquez participated in collaborative Full Stack development, API and database integration, data processing, technical documentation and Scrum project work. This description does not assign all team implementation to one contributor.

## Verification and current limits

The source documentation includes component installation guides, TypeScript checks, Node.js tests, backend contract checks and Python unittest suites. The portfolio publication did not rerun the application's test suites or deploy it.

The full repository is under publication review. This public case excludes student records, questionnaire responses, research datasets, trained model files, institutional documents and private configuration. It provides no unrestricted download or reproduction instructions for those resources. Code access will be linked once its publication conditions are satisfied.
