# Full-Stack Web Development with the MEAN Stack

Comprehensive study notes, code snippets, and architecture guides covering the complete MEAN Stack curriculum.

## Syllabus Overview

| Sr. | Unit / Topic | Weightage (%) | Teaching Hours |
| :--- | :--- | :---: | :---: |
| **1** | Introduction to Web Development and the MEAN Stack | 4% | 2 |
| **2** | MongoDB | 20% | 10 |
| **3** | Node.js & Express.js | 20% | 10 |
| **4** | Angular | 30% | 13 |
| **5** | Integration | 10% | 3 |
| **6** | Deployment and Best Practices | 6% | 3 |
| **7** | Final Project | 10% | 4 |
| **Total** | | **100%** | **45** |

---

## Unit 1: Introduction to Web Development and the MEAN Stack (4%)

### 1.1 Overview of Web Development
* **Client-Server Architecture:** The client (browser) sends HTTP/HTTPS requests to a web server, which processes business logic, interacts with a database, and returns responses (HTML, JSON, or assets).
* **Frontend vs. Backend:**
  * **Frontend (Client-Side):** Handles UI/UX, state management, and user interaction using HTML5, CSS3, and TypeScript/JavaScript.
  * **Backend (Server-Side):** Handles authentication, authorization, API routing, business logic, and database persistence.
* **SPA (Single Page Application):** Loads a single HTML shell once and dynamically updates content via JavaScript without full page reloads, providing desktop-like responsiveness.

### 1.2 Introduction to the MEAN Stack
MEAN is an end-to-end JavaScript/TypeScript full-stack framework enabling a unified language across all tiers:
* **M — MongoDB:** Document-oriented NoSQL database storing data in BSON (Binary JSON) format.
* **E — Express.js:** Minimalist, unopinionated web application framework running on Node.js for building RESTful APIs.
* **A — Angular:** TypeScript-based frontend framework for building scalable Single Page Applications.
* **N — Node.js:** Asynchronous, event-driven JavaScript runtime built on Chrome's V8 engine.

```text
[ Angular Frontend ]  <-- HTTP / JSON -->  [ Express.js + Node.js API ]  <-- Mongoose / Driver -->  [ MongoDB ]
```

### 1.3 Setting Up the Development Environment
1. **Node.js & npm:** Install the active LTS release (Node.js 26.x LTS) from [nodejs.org](https://nodejs.org). Verify installation:
   ```bash
   node -v
   npm -v
   ```
2. **MongoDB Community Server & MongoDB Compass:** Install the database engine and GUI client from [mongodb.com](https://www.mongodb.com).
3. **Angular CLI:** Install globally via npm:
   ```bash
   npm install -g @angular/cli
   ng version
   ```
4. **IDE & API Testing:** Install **VS Code** (with Angular Language Service, ESLint, and Prettier extensions) and **Postman** or **Thunder Client** for testing REST endpoints.

---

## Unit 2: MongoDB (20%)

### 2.1 Introduction to NoSQL Databases
* **Relational (SQL) vs. Non-Relational (NoSQL):**
  * SQL databases use rigid tables, rows, columns, and joins (`ACID` compliance, vertical scaling).
  * NoSQL databases store unstructured or semi-structured data as documents, key-value pairs, wide-columns, or graphs (`BASE` model, horizontal scaling via sharding).
* **BSON Format:** MongoDB stores JSON-like documents internally as Binary JSON, supporting rich data types such as `ObjectId`, `Date`, `Decimal128`, and embedded arrays/sub-documents.

### 2.2 Installation and Configuration of MongoDB
* Start the MongoDB background service (`mongod`) and connect via the MongoDB Shell (`mongosh`):
  ```bash
  mongosh "mongodb://localhost:27017"
  ```
* **Core Hierarchy:** `Database` $\rightarrow$ `Collection` (analogous to a table) $\rightarrow$ `Document` (analogous to a row).

### 2.3 CRUD Operations in MongoDB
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
db.students.find()                                      // All documents
db.students.find({ branch: "CSE", cgpa: { $gte: 8.5 } }) // Filtered query
db.students.findOne({ enrollmentNo: "230303105001" })    // Single document

// 3. UPDATE
db.students.updateOne(
  { name: "Rohan Verma" },
  { $set: { cgpa: 8.2 }, $push: { skills: "TypeScript" } }
)

// 4. DELETE
db.students.deleteOne({ name: "Rohan Verma" })
```

### 2.4 Indexing and Querying in MongoDB
* **Query Operators:**
  * Comparison: `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin`
  * Logical: `$and`, `$or`, `$not`, `$nor`
  * Element/Array: `$exists`, `$type`, `$all`, `$elemMatch`, `$size`
* **Aggregation Pipeline:** Processes documents through sequential stages (`$match`, `$group`, `$sort`, `$project`, `$lookup`):
  ```javascript
  db.students.aggregate([
    { $match: { cgpa: { $gte: 8.0 } } },
    { $group: { _id: "$branch", avgCgpa: { $avg: "$cgpa" }, totalStudents: { $sum: 1 } } },
    { $sort: { avgCgpa: -1 } }
  ])
  ```
* **Indexing:** Speeds up read queries by avoiding full collection scans (`COLLSCAN` $\rightarrow$ `IXSCAN`):
  ```javascript
  db.students.createIndex({ enrollmentNo: 1 }, { unique: true }) // Single-field unique index
  db.students.createIndex({ branch: 1, cgpa: -1 })               // Compound index
  ```

### 2.5 Schema Design and Data Modeling
* **Embedding (Denormalization):** Store related data inside a single document. Best for **1:1** or **1:Few** relationships where child data is always accessed with the parent (e.g., user address or order line items).
* **Referencing (Normalization):** Store the `_id` of one document inside another. Best for **1:Many** (unbounded) or **Many:Many** relationships (e.g., students and courses) to prevent exceeding the **16 MB** BSON document size limit.
* **Mongoose ODM (Object Data Modeling):** Enforces schema validation, middleware hooks, and casting inside Node.js.

---

## Unit 3: Node.js & Express.js (20%)

### 3.1 Introduction to Node.js and Express.js
* **Node.js Architecture:** Uses a single-threaded **Event Loop** backed by `libuv` to handle non-blocking I/O operations concurrently without spawning heavy OS threads per request.
* **Core Modules:** `fs` (file system), `path`, `http`, `events`, `crypto`.
* **Express.js:** Wraps Node's `http` module to provide clean routing, middleware chaining, request parsing (`express.json()`), and response helpers (`res.status().json()`).

```javascript
const express = require('express');
const app = express();

app.use(express.json()); // Built-in JSON body parser

app.get('/api/health', (req, res) => {
  res.status(200).json({ status: 'OK', timestamp: new Date() });
});

app.listen(3000, () => console.log('Server running on port 3000'));
```

### 3.2 Middleware and Routing
* **Middleware:** Functions with access to `(req, res, next)` that execute sequentially during the request-response cycle.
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
* **Authentication Flow:**
  1. Hash passwords using `bcryptjs` before storing in MongoDB.
  2. Configure **Passport.js** strategies (`passport-local` for login credentials, `passport-jwt` for stateless API token verification).
  3. Issue a signed **JWT (JSON Web Token)** upon login and protect private routes with `passport.authenticate('jwt', { session: false })`.

```javascript
// config/passport.js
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

### 3.4 Error Handling and Logging
* **Centralized Error-Handling Middleware:** Defined with 4 parameters `(err, req, res, next)` at the bottom of `app.js`:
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
* **Logging:** Use **Morgan** for HTTP request logging (`app.use(morgan('dev'))`) and **Winston** for structured file/console application logs (`info`, `warn`, `error`).

---

## Unit 4: Angular (30%)

### 4.1 Introduction to Angular & Setting Up an Application
* **Core Architecture:** Built with TypeScript, using **Standalone Components** (default in modern Angular v21+/v22), **Signals** for reactive state, decorators (`@Component`, `@Injectable`), and RxJS for asynchronous streams.
* **Project Scaffolding:**
  ```bash
  ng new mean-frontend --style=scss --routing=true
  cd mean-frontend
  ng serve
  ```
* **Key Directory Structure:**
  * `src/app/` — Components, services, guards, interceptors, and routes (`app.routes.ts`).
  * `src/environments/` — Environment-specific variables (`apiUrl`).

### 4.2 Components, Modules, and Services
* **Components:** Control a view (template + styles + TypeScript class). Generate via `ng generate component components/navbar`.
* **Modules (`NgModule`):** Legacy/optional grouping mechanism for components and providers; modern Angular favors standalone components importing dependencies directly via the `imports: []` array.
* **Services & Dependency Injection (DI):** Singleton classes decorated with `@Injectable({ providedIn: 'root' })` used to encapsulate API calls and shared state, injected via `inject(ServiceName)` or constructor parameters.

### 4.3 Data Binding and Templates
* **4 Types of Data Binding:**
  1. **Interpolation (`{{ value }}`):** Component class $\rightarrow$ DOM text.
  2. **Property Binding (`[disabled]="isSubmitting"`):** Component class $\rightarrow$ HTML element/directive property.
  3. **Event Binding (`(click)="onSubmit()"`):** DOM event $\rightarrow$ Component method.
  4. **Two-Way Binding (`[(ngModel)]="username"`):** Synchronizes data in both directions (requires `FormsModule`).
* **Built-in Control Flow & Directives:**
  * Control flow blocks: `@if (...) { } @else { }`, `@for (item of items; track item._id) { }`, `@switch (...) { }`.
  * Attribute directives: `[ngClass]`, `[ngStyle]`.
  * Pipes: `{{ createdAt | date:'mediumDate' }}`, `{{ price | currency:'INR' }}`, `{{ data$ | async }}`.

### 4.4 Forms and Validation
* **Template-Driven Forms:** Logic resides in the HTML template using `ngModel` and HTML5 validation attributes (`required`, `minlength`, `email`). Best for simple forms.
* **Reactive Forms:** Model-driven forms defined explicitly in TypeScript using `FormGroup`, `FormControl`, and `Validators` (`ReactiveFormsModule`). Best for complex validation, dynamic fields, and unit testing:
  ```typescript
  loginForm = new FormGroup({
    email: new FormControl('', [Validators.required, Validators.email]),
    password: new FormControl('', [Validators.required, Validators.minLength(8)])
  });
  ```

### 4.5 Routing and Navigation
* Configure client-side routes in `app.routes.ts` with lazy loading and route guards:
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
* Use `<router-outlet></router-outlet>` as the viewport placeholder, `routerLink="/dashboard"` for declarative navigation, and `Router.navigate(['/dashboard'])` for programmatic navigation.

### 4.6 HTTP and Observables
* Configure `provideHttpClient()` in `app.config.ts` and inject `HttpClient` in services.
* `HttpClient` returns **RxJS Observables**, allowing stream transformation using operators (`map`, `catchError`, `switchMap`, `debounceTime`):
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

### 4.7 Building a Complete Frontend for the MEAN Stack Application
* Organize the frontend into feature folders:
  * `core/` — Auth service, HTTP interceptors, route guards.
  * `shared/` — Reusable UI components (modals, loaders, alerts), custom pipes, TypeScript interfaces.
  * `features/` — Domain modules/components (e.g., Auth, Dashboard, Profile, CRUD views).

---

## Unit 5: Integration (10%)

### 5.1 Integrating the Angular Frontend with the Express.js API
* **CORS (Cross-Origin Resource Sharing):** Enable Angular (`localhost:4200`) to communicate with Express (`localhost:3000`):
  ```javascript
  const cors = require('cors');
  app.use(cors({ origin: 'http://localhost:4200', credentials: true }));
  ```
* **Environment Configuration:** Store API base URLs in Angular's `environment.ts` and `environment.prod.ts` rather than hardcoding endpoints inside services.

### 5.2 Authentication and User Management Integration
* **HTTP Interceptor:** Automatically attaches the stored JWT token to the `Authorization` header of every outgoing API request:
  ```typescript
  export const authInterceptor: HttpInterceptorFn = (req, next) => {
    const token = localStorage.getItem('access_token');
    if (token) {
      req = req.clone({
        setHeaders: { Authorization: `Bearer ${token}` }
      });
    }
    return next(req);
  };
  ```
* **Functional Route Guard (`CanActivateFn`):** Blocks unauthenticated users from accessing protected routes and redirects them to `/login`.

### 5.3 Handling Real-Time Data with WebSockets
* Use **Socket.IO** for bidirectional, event-driven real-time communication (e.g., live chat, notifications, live dashboards):
  * **Backend (Node/Express):**
```javascript
const { Server } = require('socket.io');
const io = new Server(httpServer, { cors: { origin: 'http://localhost:4200' } });

io.on('connection', (socket) => {
  socket.on('sendMessage', (data) => {
    io.emit('receiveMessage', data); // Broadcast to connected clients
  });
});
```
  * **Frontend (Angular):** Wrap `socket.io-client` listeners inside an RxJS `Observable` inside a dedicated `SocketService`.

### 5.4 Error Handling and Testing
* **Global HTTP Error Interceptor:** Catches `401 Unauthorized` (logs out user and redirects to login), `403 Forbidden`, and `500 Server Error` responses globally to display toast notifications.
* **Testing Stack:**
  * **Backend:** `Jest` or `Mocha` + `Supertest` for API endpoint integration testing.
  * **Frontend:** `Jasmine` + `Karma` (or `Jest`) with Angular `TestBed` for component and service unit tests.

---

## Unit 6: Deployment and Best Practices (6%)

### 6.1 Preparing the Application for Deployment
* **Angular Production Build:** Compiles Ahead-of-Time (AOT), tree-shakes unused code, and minifies bundles into `dist/`:
  ```bash
  ng build --configuration production
  ```
* **Environment Variables:** Externalize secrets (`MONGO_URI`, `JWT_SECRET`, `PORT`) using `.env` files (never commit `.env` to Git; commit `.env.example` instead).

### 6.2 Hosting and Server Setup Options
* **Database:** **MongoDB Atlas** (managed cloud cluster with automated backups and IP allowlisting).
* **Backend Hosting:** Render, Railway, AWS EC2, or DigitalOcean Droplets using **PM2** process manager (`pm2 start server.js --name mean-api`) and **Nginx** as a reverse proxy with SSL (Let's Encrypt).
* **Frontend Hosting:** Vercel, Netlify, Firebase Hosting, or AWS S3 + CloudFront (configured with fallback routing to `index.html` for Angular SPA routes).

### 6.3 Security Best Practices
* **HTTP Security Headers:** Use `helmet` in Express (`app.use(helmet())`).
* **Rate Limiting:** Prevent brute-force and DDoS attacks using `express-rate-limit`.
* **Input Sanitization & Validation:** Validate payloads with `express-validator` or `Joi`, and sanitize queries with `express-mongo-sanitize` to prevent **NoSQL Injection** (e.g., blocking `$gt` payloads in login fields).
* **XSS Protection:** Rely on Angular's built-in DOM sanitization (`DomSanitizer`) and avoid `bypassSecurityTrustHtml` on untrusted input.

### 6.4 Performance Optimization and Testing
* **Database:** Use `.lean()` on read-only Mongoose queries, create compound indexes on frequently queried fields, and paginate large result sets (`skip` / `limit` or cursor-based pagination).
* **Backend:** Enable `compression` middleware (`gzip`/`brotli`) and cache frequent responses with Redis.
* **Frontend:** Implement lazy-loaded routes, `OnPush` change detection / Signals, `NgOptimizedImage`, and bundle analysis (`source-map-explorer`).

### 6.5 Version Control and Continuous Integration
* **Git Workflow:** Maintain `main` (production), `develop` (integration), and `feature/*` branches with clear commit conventions (`feat:`, `fix:`, `docs:`).
* **CI/CD Pipeline (GitHub Actions):** Automate linting, unit tests, and production builds on every push/pull request:
  ```yaml
  # .github/workflows/ci.yml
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

---

## Unit 7: Final Project (10%)

### Recommended Capstone Architecture & Repository Structure
To showcase full mastery of the syllabus on GitHub, structure your final project as a clean monorepo:

```text
mean-stack-project/
├── backend/
│   ├── config/          # DB connection & Passport JWT strategy
│   ├── controllers/     # Route business logic
│   ├── middleware/      # Auth, error handler, rate limiter
│   ├── models/          # Mongoose schemas
│   ├── routes/          # Express REST endpoints
│   ├── tests/           # Supertest API tests
│   ├── .env.example
│   └── server.js
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── core/        # AuthService, Guards, Interceptors
│   │   │   ├── features/    # Feature components (CRUD, Realtime, Dashboard)
│   │   │   └── shared/      # Reusable components, models, pipes
│   │   └── environments/
│   └── angular.json
├── .github/workflows/   # CI pipeline
├── .gitignore
└── README.md
```

### Final Project Checklist
- [ ] **Auth & RBAC:** User registration, bcrypt password hashing, Passport JWT login, and role-based access (`Admin` vs. `User`).
- [ ] **Full CRUD + Search/Filter:** At least two related MongoDB collections (e.g., Users + Projects/Tasks/Orders) with pagination, filtering, and indexing.
- [ ] **Reactive Forms:** Client-side and server-side validation with clear error feedback.
- [ ] **Real-Time Feature:** Live notifications or live status updates powered by Socket.IO.
- [ ] **Production Deployment:** Live frontend URL, live backend API URL, and cloud MongoDB Atlas database documented in `README.md`.