<div align="center">

# Full-Stack Web Development with the MEAN Stack

**Comprehensive Study Notes, Architecture Blueprints & Production Code Reference**

[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](#unit-2-mongodb-20)
[![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)](#unit-3-nodejs--expressjs-20)
[![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)](#unit-4-angular-30)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](#unit-3-nodejs--expressjs-20)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](#unit-4-angular-30)

[Syllabus Overview](#-syllabus-overview) • [Unit 1: Intro](#unit-1-introduction-to-web-development-and-the-mean-stack-4) • [Unit 2: MongoDB](#unit-2-mongodb-20) • [Unit 3: Node & Express](#unit-3-nodejs--expressjs-20) • [Unit 4: Angular](#unit-4-angular-30) • [Unit 5: Integration](#unit-5-integration-10) • [Unit 6: Deployment](#unit-6-deployment-and-best-practices-6) • [Unit 7: Capstone](#unit-7-final-project-10)

</div>

---

## 📊 Syllabus Overview

| Sr. | Unit / Topic | Weightage | Teaching Hours | Quick Jump |
| :---: | :--- | :---: | :---: | :---: |
| **01** | Introduction to Web Development and the MEAN Stack | `4%` | 2 hrs | [View Unit 1 →](#unit-1-introduction-to-web-development-and-the-mean-stack-4) |
| **02** | MongoDB | `20%` | 10 hrs | [View Unit 2 →](#unit-2-mongodb-20) |
| **03** | Node.js & Express.js | `20%` | 10 hrs | [View Unit 3 →](#unit-3-nodejs--expressjs-20) |
| **04** | Angular | `30%` | 13 hrs | [View Unit 4 →](#unit-4-angular-30) |
| **05** | Integration | `10%` | 3 hrs | [View Unit 5 →](#unit-5-integration-10) |
| **06** | Deployment and Best Practices | `6%` | 3 hrs | [View Unit 6 →](#unit-6-deployment-and-best-practices-6) |
| **07** | Final Project | `10%` | 4 hrs | [View Unit 7 →](#unit-7-final-project-10) |
| — | **Total Curriculum** | **`100%`** | **45 hrs** | — |

---

## Unit 1: Introduction to Web Development and the MEAN Stack (4%)

### 1.1 Overview of Web Development
* **Client-Server Architecture:** The client (browser) dispatches HTTP/HTTPS requests to a web server, which executes business logic, queries the database, and returns structured responses (HTML, JSON, or static assets).
* **Frontend vs. Backend:**
  * **Frontend (Client-Side):** Manages UI/UX rendering, local state, and user interactions using HTML5, CSS3, and TypeScript/JavaScript.
  * **Backend (Server-Side):** Manages authentication, authorization, API routing, business rules, and database persistence.
* **SPA (Single Page Application):** Loads a single HTML shell once and dynamically swaps views via JavaScript without full page reloads, delivering desktop-grade responsiveness.

### 1.2 Introduction to the MEAN Stack
MEAN provides a unified JavaScript/TypeScript ecosystem across every architectural tier:

| Layer | Technology | Core Responsibility |
| :--- | :--- | :--- |
| **Database** | **M**ongoDB | Document-oriented NoSQL database storing BSON (Binary JSON) records |
| **Backend Framework** | **E**xpress.js | Minimalist, unopinionated Node.js web framework for RESTful APIs |
| **Frontend Framework** | **A**ngular | TypeScript-based framework for scalable Single Page Applications |
| **Runtime** | **N**ode.js | Asynchronous, event-driven JavaScript runtime built on Chrome's V8 engine |

```text
┌─────────────────────┐      HTTP / JSON / WS      ┌──────────────────────────┐      Mongoose / Driver      ┌───────────────────┐
│  Angular Frontend   │ ◄────────────────────────► │  Express.js + Node.js    │ ◄─────────────────────────► │     MongoDB       │
│  (Port 4200 / SPA)  │                            │  (Port 3000 / REST API)  │                             │  (Port 27017)     │
└─────────────────────┘                            └──────────────────────────┘                             └───────────────────┘
```

### 1.3 Setting Up the Development Environment
1. **Node.js & npm:** Install the active LTS release (Node.js 26.x LTS) from [nodejs.org](https://nodejs.org):
   ```bash
   node -v && npm -v
   ```
2. **MongoDB Community Server & MongoDB Compass:** Install the database server and visual GUI client from [mongodb.com](https://www.mongodb.com).
3. **Angular CLI:** Install globally via npm:
   ```bash
   npm install -g @angular/cli
   ng version
   ```
4. **IDE & API Testing:** Configure **VS Code** (with *Angular Language Service*, *ESLint*, and *Prettier*) alongside **Postman** or **Thunder Client**.

---

## Unit 2: MongoDB (20%)

### 2.1 Introduction to NoSQL Databases
| Feature | Relational Databases (SQL) | Non-Relational Databases (NoSQL) |
| :--- | :--- | :--- |
| **Data Structure** | Rigid tables, rows, and columns | Flexible JSON/BSON documents, key-value, graph, or wide-column |
| **Schema** | Fixed schema defined upfront | Dynamic schema (schema-less or Mongoose-enforced) |
| **Consistency Model** | `ACID` (Atomicity, Consistency, Isolation, Durability) | `BASE` (Basically Available, Soft state, Eventual consistency) |
| **Scaling Strategy** | Vertical scaling (upgrading server hardware) | Horizontal scaling (sharding across distributed nodes) |

* **BSON Format:** MongoDB stores documents internally as Binary JSON, supporting rich data types such as `ObjectId`, `Date`, `Decimal128`, and nested arrays/sub-documents.

### 2.2 Installation and Configuration of MongoDB
* Start the `mongod` service and connect via the interactive MongoDB Shell (`mongosh`):
  ```bash
  mongosh "mongodb://localhost:27017"
  ```
* **Storage Hierarchy:** `Database` $\rightarrow$ `Collection` *(analogous to a table)* $\rightarrow$ `Document` *(analogous to a row)*.

### 2.3 CRUD Operations in MongoDB
<details open>
<summary><b>Click to expand MongoDB Shell CRUD Reference</b></summary>

```javascript
// Switch or create database
use mean_course_db

// 1. CREATE
db.students.insertOne({
  name: "Aarav Sharma",
  enrollmentNo: "230303105001",
  branch: "CSE",
  skills: ["MongoDB", "Express", "Angular", "Node.js"],
  cgpa: 8.7
})

db.students.insertMany([
  { name: "Priya Patel", branch: "IT", cgpa: 9.1 },
  { name: "Rohan Verma", branch: "CSE", cgpa: 7.9 }
])

// 2. READ
db.students.find()                                      // Fetch all documents
db.students.find({ branch: "CSE", cgpa: { $gte: 8.5 } }) // Filtered query
db.students.findOne({ enrollmentNo: "230303105001" })    // Fetch single document

// 3. UPDATE
db.students.updateOne(
  { name: "Rohan Verma" },
  { $set: { cgpa: 8.2 }, $push: { skills: "TypeScript" } }
)

// 4. DELETE
db.students.deleteOne({ name: "Rohan Verma" })
```
</details>

### 2.4 Indexing and Querying in MongoDB
* **Essential Query Operators:**
  * **Comparison:** `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin`
  * **Logical:** `$and`, `$or`, `$not`, `$nor`
  * **Element & Array:** `$exists`, `$type`, `$all`, `$elemMatch`, `$size`
* **Aggregation Pipeline:** Transforms documents through sequential stages (`$match` $\rightarrow$ `$group` $\rightarrow$ `$sort` $\rightarrow$ `$project` $\rightarrow$ `$lookup`):
  ```javascript
  db.students.aggregate([
    { $match: { cgpa: { $gte: 8.0 } } },
    { $group: { _id: "$branch", avgCgpa: { $avg: "$cgpa" }, totalStudents: { $sum: 1 } } },
    { $sort: { avgCgpa: -1 } }
  ])
  ```
* **Indexing:** Eliminates expensive full collection scans (`COLLSCAN` $\rightarrow$ `IXSCAN`):
  ```javascript
  db.students.createIndex({ enrollmentNo: 1 }, { unique: true }) // Unique single-field index
  db.students.createIndex({ branch: 1, cgpa: -1 })               // Compound index
  ```

### 2.5 Schema Design and Data Modeling
* **Embedding (Denormalization):** Embeds related sub-documents directly inside the parent document. Ideal for **1:1** or **1:Few** relationships where child records are always read with the parent.
* **Referencing (Normalization):** Stores the `ObjectId` of related documents. Ideal for **1:Many** (unbounded) or **Many:Many** relationships to stay well below the **16 MB** BSON document size limit.
* **Mongoose ODM:** Provides schema validation, type casting, virtual properties, and lifecycle hooks (`pre('save')`) in Node.js.

---

## Unit 3: Node.js & Express.js (20%)

### 3.1 Introduction to Node.js and Express.js
* **Node.js Architecture:** Powered by a single-threaded **Event Loop** (`libuv`) that delegates non-blocking I/O operations to the OS kernel, handling thousands of concurrent connections efficiently.
* **Core Built-in Modules:** `fs`, `path`, `http`, `events`, `crypto`.
* **Express.js:** Adds structured routing, middleware pipelines, JSON parsing (`express.json()`), and clean response helpers (`res.status().json()`).

```javascript
const express = require('express');
const app = express();

app.use(express.json());

app.get('/api/health', (req, res) => {
  res.status(200).json({ status: 'OK', timestamp: new Date() });
});

app.listen(3000, () => console.log('Server running on port 3000'));
```

### 3.2 Middleware and Routing
* **Middleware Types:** Functions with signature `(req, res, next)` executed in order:
  * **Application-level:** `app.use(...)`
  * **Router-level:** `router.use(...)`
  * **Built-in:** `express.json()`, `express.urlencoded()`, `express.static()`
  * **Third-party:** `cors`, `helmet`, `morgan`
* **Modular Routing (`express.Router`):**
  ```javascript
  // routes/taskRoutes.js
  const express = require('express');
  const router = express.Router();

  router.get('/', getAllTasks);
  router.post('/', createTask);
  router.put('/:id', updateTask);
  router.delete('/:id', deleteTask);

  module.exports = router;
  ```

### 3.3 Authentication and Security with Passport.js
1. Hash user passwords with `bcryptjs` prior to database persistence.
2. Configure **Passport.js** (`passport-local` for credential checks, `passport-jwt` for stateless bearer token verification).
3. Sign a **JWT (JSON Web Token)** at login and guard protected endpoints with `passport.authenticate('jwt', { session: false })`.

<details>
<summary><b>View Passport JWT Strategy Configuration (<code>config/passport.js</code>)</b></summary>

```javascript
const { Strategy: JwtStrategy, ExtractJwt } = require('passport-jwt');
const User = require('../models/User');

const opts = {
  jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
  secretOrKey: process.env.JWT_SECRET
};

module.exports = (passport) => {
  passport.use(new JwtStrategy(opts, async (jwt_payload, done) => {
    try {
      const user = await User.findById(jwt_payload.id).select('-password');
      return user ? done(null, user) : done(null, false);
    } catch (err) {
      return done(err, false);
    }
  }));
};
```
</details>

### 3.4 Error Handling and Logging
* **Centralized Error Middleware:** Registered last in `app.js` with 4 arguments `(err, req, res, next)`:
  ```javascript
  app.use((err, req, res, next) => {
    const statusCode = err.statusCode || 500;
    res.status(statusCode).json({
      success: false,
      message: err.message || 'Internal Server Error',
      stack: process.env.NODE_ENV === 'development' ? err.stack : undefined
    });
  });
  ```
* **Logging:** Combine **Morgan** (`app.use(morgan('dev'))`) for HTTP access logs with **Winston** for structured application error logs.

---

## Unit 4: Angular (30%)

> [!IMPORTANT]
> **Highest Syllabus Weightage (30% | 13 Hours):** Master Standalone Components, Signals, Reactive Forms, Route Guards, and RxJS Observables for both exams and project evaluation.

### 4.1 Introduction to Angular & Setting Up an Application
* **Modern Architecture:** Uses TypeScript, **Standalone Components**, **Signals** for fine-grained reactivity, decorators (`@Component`, `@Injectable`), and RxJS streams.
* **CLI Scaffolding:**
  ```bash
  ng new mean-frontend --style=scss --routing=true
  cd mean-frontend && ng serve
  ```

### 4.2 Components, Modules, and Services
* **Components:** Encapsulate HTML template, scoped CSS/SCSS, and TypeScript controller logic (`ng g c components/navbar`).
* **Modules (`NgModule`):** Optional grouping construct; modern Angular imports standalone components and pipes directly via `imports: []`.
* **Services & Dependency Injection (DI):** Singleton classes (`@Injectable({ providedIn: 'root' })`) injected via `inject(ServiceName)` to share data and API calls.

### 4.3 Data Binding and Templates
| Binding Type | Syntax | Direction | Purpose |
| :--- | :--- | :---: | :--- |
| **Interpolation** | `{{ value }}` | Component $\rightarrow$ DOM | Render dynamic text in templates |
| **Property Binding** | `[disabled]="isLoading"` | Component $\rightarrow$ DOM | Bind expressions to element/directive properties |
| **Event Binding** | `(click)="onSave()"` | DOM $\rightarrow$ Component | Trigger methods on user events |
| **Two-Way Binding** | `[(ngModel)]="username"` | Component $\leftrightarrow$ DOM | Synchronize form inputs in real time |

* **Modern Control Flow & Pipes:**
  * Control flow blocks: `@if (...) { } @else { }`, `@for (item of items; track item._id) { }`, `@switch (...) { }`.
  * Pipes: `{{ createdAt | date:'mediumDate' }}`, `{{ price | currency:'INR' }}`, `{{ stream$ | async }}`.

### 4.4 Forms and Validation
* **Template-Driven Forms:** Quick setup in HTML using `ngModel` and native attributes (`required`, `email`, `minlength`).
* **Reactive Forms:** Explicit model-driven validation in TypeScript (`ReactiveFormsModule`):
  ```typescript
  loginForm = new FormGroup({
    email: new FormControl('', [Validators.required, Validators.email]),
    password: new FormControl('', [Validators.required, Validators.minLength(8)])
  });
  ```

### 4.5 Routing and Navigation
```typescript
export const routes: Routes = [
  { path: '', redirectTo: 'dashboard', pathMatch: 'full' },
  { path: 'login', component: LoginComponent },
  {
    path: 'dashboard',
    loadComponent: () => import('./dashboard/dashboard.component').then(m => m.DashboardComponent),
    canActivate: [authGuard]
  },
  { path: '**', component: NotFoundComponent }
];
```
* Render active routes inside `<router-outlet></router-outlet>` and navigate via `routerLink="/dashboard"` or `this.router.navigate(['/dashboard'])`.

### 4.6 HTTP and Observables
* Register `provideHttpClient()` in `app.config.ts` and handle async streams with RxJS operators (`map`, `catchError`, `switchMap`, `debounceTime`):
  ```typescript
  @Injectable({ providedIn: 'root' })
  export class TaskService {
    private http = inject(HttpClient);
    private apiUrl = 'http://localhost:3000/api/tasks';

    getTasks(): Observable<Task[]> {
      return this.http.get<Task[]>(this.apiUrl);
    }

    addTask(task: Partial<Task>): Observable<Task> {
      return this.http.post<Task>(this.apiUrl, task);
    }
  }
  ```

### 4.7 Building a Complete Frontend Architecture
* `core/` — Authentication services, HTTP interceptors, route guards.
* `shared/` — Reusable UI widgets (modals, spinners, toasts), custom pipes, TypeScript interfaces.
* `features/` — Domain views (Auth, Dashboard, Profile, CRUD modules).

---

## Unit 5: Integration (10%)

### 5.1 Integrating Angular with Express.js
* **CORS Configuration:** Allow requests from the Angular origin:
  ```javascript
  const cors = require('cors');
  app.use(cors({ origin: 'http://localhost:4200', credentials: true }));
  ```
* **Environment Files:** Centralize API endpoints inside `src/environments/environment.ts` and `environment.prod.ts`.

### 5.2 Authentication and User Management Integration
* **Functional HTTP Interceptor:** Injects the JWT `Bearer` token into every outgoing request header:
  ```typescript
  export const authInterceptor: HttpInterceptorFn = (req, next) => {
    const token = localStorage.getItem('access_token');
    if (token) {
      req = req.clone({ setHeaders: { Authorization: `Bearer ${token}` } });
    }
    return next(req);
  };
  ```
* **Functional Route Guard (`CanActivateFn`):** Verifies authentication state before activating protected routes.

### 5.3 Handling Real-Time Data with WebSockets
* **Backend (`socket.io`):**
  ```javascript
  const { Server } = require('socket.io');
  const io = new Server(httpServer, { cors: { origin: 'http://localhost:4200' } });

  io.on('connection', (socket) => {
    socket.on('sendMessage', (data) => io.emit('receiveMessage', data));
  });
  ```
* **Frontend (`socket.io-client`):** Expose Socket.IO event listeners as RxJS `Observables` inside a singleton `SocketService`.

### 5.4 Error Handling and Testing
* **Global Error Interceptor:** Intercepts `401 Unauthorized` (triggers automatic logout/redirect), `403 Forbidden`, and `500 Server Error` responses globally.
* **Testing Tools:** `Jest` + `Supertest` for Express API routes; `Jasmine`/`Karma` or `Jest` with Angular `TestBed` for frontend unit tests.

---

## Unit 6: Deployment and Best Practices (6%)

> [!CAUTION]
> **Security Reminder:** Never commit `.env` files containing `MONGO_URI` or `JWT_SECRET` to GitHub. Always add `.env` to `.gitignore` and provide a sanitized `.env.example` template instead.

### 6.1 Preparing for Production Deployment
```bash
ng build --configuration production
```
* Compiles Ahead-of-Time (AOT), removes dead code via tree-shaking, and generates hashed production bundles in `dist/`.

### 6.2 Hosting and Server Setup Options
* **Database:** **MongoDB Atlas** (managed cloud cluster with automated backups and network allowlisting).
* **Backend API:** Render, Railway, AWS EC2, or DigitalOcean running **PM2** (`pm2 start server.js --name mean-api`) behind an **Nginx** reverse proxy with SSL.
* **Frontend SPA:** Vercel, Netlify, Firebase Hosting, or AWS S3 + CloudFront (configured with SPA fallback rewrites to `index.html`).

### 6.3 Security Best Practices
* **Security Headers:** `app.use(helmet())`
* **Rate Limiting:** `express-rate-limit` on authentication and public routes
* **Input Sanitization:** `express-validator` / `Joi` for schema validation + `express-mongo-sanitize` to block NoSQL injection (`$gt`, `$ne`)
* **XSS Defense:** Rely on Angular's built-in `DomSanitizer`

### 6.4 Performance Optimization
* **Database:** Use `.lean()` on read-only Mongoose queries, index filter/sort keys, and paginate responses.
* **Backend:** Enable `compression` (`gzip`/`brotli`) and cache hot endpoints with Redis.
* **Frontend:** Lazy-load feature routes, use Signals / `OnPush` change detection, and optimize images with `NgOptimizedImage`.

### 6.5 Version Control & CI/CD (GitHub Actions)
<details>
<summary><b>View GitHub Actions CI Workflow (<code>.github/workflows/ci.yml</code>)</b></summary>

```yaml
name: MEAN CI Pipeline
on: [push, pull_request]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '26'
      - name: Install & Test Backend
        working-directory: ./backend
        run: npm ci && npm test
      - name: Install & Build Frontend
        working-directory: ./frontend
        run: npm ci && npm run build -- --configuration production
```
</details>

---

## Unit 7: Final Project (10%)

> [!TIP]
> Organizing your capstone project as a clean monorepo (`backend/` + `frontend/` + `.github/`) makes your GitHub portfolio immediately readable for technical interviewers and faculty evaluators.

### Recommended Monorepo Structure
```text
mean-stack-project/
├── backend/
│   ├── config/          # MongoDB connection & Passport JWT strategy
│   ├── controllers/     # Business logic handlers
│   ├── middleware/      # Auth, error handler, rate limiter
│   ├── models/          # Mongoose data models
│   ├── routes/          # Express RESTful API routes
│   ├── tests/           # Supertest integration tests
│   ├── .env.example
│   └── server.js
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── core/        # AuthService, Guards, Interceptors
│   │   │   ├── features/    # Feature modules (CRUD, Realtime, Dashboard)
│   │   │   └── shared/      # Reusable UI components, models, pipes
│   │   └── environments/
│   └── angular.json
├── .github/workflows/   # Automated CI pipeline
├── .gitignore
└── README.md
```

### Final Project Evaluation Checklist
- [ ] **Authentication & RBAC:** User registration, `bcryptjs` hashing, Passport JWT login, and role-based access (`Admin` vs. `User`).
- [ ] **Relational MongoDB CRUD:** At least two connected collections with search, filtering, pagination, and compound indexes.
- [ ] **Reactive Forms & Validation:** Strongly typed Angular forms with real-time validation feedback.
- [ ] **Real-Time WebSockets:** Live notifications or live data updates powered by Socket.IO.
- [ ] **Live Cloud Deployment:** Deployed frontend, backend API, and MongoDB Atlas cluster linked at the top of `README.md`.