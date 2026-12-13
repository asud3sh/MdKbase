# **Frameworks and Development Tools**

GENERAL TECHNOLOGY REFERENCE · SOFTWARE DEVELOPMENT · WEB ENGINEERING

## **1.Scope**

| Technology            | Category             | Primary purpose                       |
| --------------------- | -------------------- | ------------------------------------- |
| Django                | Python web framework | Full-stack web applications           |
| Django REST Framework | REST framework       | Building REST APIs with Django        |
| Flask                 | Python web framework | Lightweight web applications and APIs |
| Node.js               | JavaScript runtime   | Server-side JavaScript and TypeScript |
| Angular               | Frontend framework   | Structured single-page applications   |
| OpenAPI               | API specification    | Machine-readable API contracts        |
| Swagger               | API tooling          | API documentation, design and testing |
| Bash                  | Shell and scripting  | Linux automation and administration   |

# **11.2 Django**

High-level Python web framework with an integrated application architecture.

[Official website](https://www.djangoproject.com/) · [Documentation](https://docs.djangoproject.com/)

## **11.2.1 What is Django?**

Django is a high-level Python web framework designed to help developers build maintainable, secure, database-driven web applications.

It provides an integrated collection of components:

- URL routing.
- Request and response handling.
- Object-relational mapping (ORM).
- Database migrations.
- Authentication and authorization.
- Session management.
- Form handling and validation.
- Template rendering.
- Administrative interface.
- Middleware.
- Security protections.

Django follows a pattern commonly described as **Model–Template–View (MTV)**.

Its architecture is conceptually similar to MVC, although Django's terminology and responsibilities differ.

## **11.2.2 Django architecture**

**Client**

Browser · Mobile app · API consumer

**Web server / application server**

Nginx · Gunicorn · Uvicorn · ASGI server

**Django request processing**

Middleware → URL resolver → View → Response

**Models / ORM**

Database operations

**Templates**

HTML rendering

**PostgreSQL / Redis / external services**

A simplified request lifecycle:

1. A client sends an HTTP request.
2. Django creates an `HttpRequest`.
3. Middleware processes the request.
4. URL routing identifies the appropriate view.
5. The view executes business logic.
6. The ORM interacts with the database if necessary.
7. The view returns an HTTP response.
8. Response middleware processes it.
9. Django sends the response to the client.

## **11.2.3 Project structure**

A typical Django project:

```
myproject/
│
├── manage.py
│
├── config/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── accounts/
│   ├── migrations/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── admin.py
│   ├── apps.py
│   └── tests.py
│
├── payments/
│   ├── migrations/
│   ├── models.py
│   ├── views.py
│   ├── services.py
│   ├── selectors.py
│   ├── urls.py
│   └── tests/
│
├── requirements.txt
└── pyproject.toml
```

Important distinction:

- A **project** contains the overall Django configuration.
- An **application** represents a modular component of the project.

A project can contain multiple applications.

## **11.2.4 Creating a Django project**

```
python -m venv .venv
source .venv/bin/activate

python -m pip install django

django-admin startproject config .
python manage.py startapp payments

python manage.py runserver
```

Common management commands:

```
python manage.py check
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py collectstatic
python manage.py shell
python manage.py test
```

`runserver` is intended for development, not production deployment.

## **11.2.5 Models and ORM**

Django models represent application data and map Python classes to database tables.

Example:

```python
from django.db import models

class Merchant(models.Model):    merchant_id = models.CharField(        max_length=32,        unique=True    )    name = models.CharField(max_length=150)    active = models.BooleanField(default=True)    created_at = models.DateTimeField(auto_now_add=True)    def __str__(self):        return self.name
```

Django ORM operations:

```python
# Createmerchant = Merchant.objects.create(    merchant_id="MID001",    name="Example Merchant")# Readmerchant = Merchant.objects.get(merchant_id="MID001")# Filteractive_merchants = Merchant.objects.filter(active=True)# Updatemerchant.name = "Updated Merchant"merchant.save()# Deletemerchant.delete()
```

More advanced ORM capabilities:

```python
from django.db.models import Count, SumMerchant.objects.annotate(    payment_count=Count("payments"))Merchant.objects.aggregate(    total=Sum("payments__amount"))
```

### **ORM engineering considerations**

- Understand generated SQL.
- Use `select_related()` for appropriate foreign-key relationships.
- Use `prefetch_related()` for appropriate reverse and many-to-many relationships.
- Avoid N+1 queries.
- Add indexes based on query patterns.
- Use database constraints for integrity.
- Use transactions for related changes.
- Inspect query plans for expensive operations.

Example:

```python
merchants = Merchant.objects.select_related(    "account").filter(active=True)
```

## **11.2.6 Database transactions**

Django provides transaction management through `transaction.atomic()`.

```python
from django.db import transaction@transaction.atomicdef transfer_funds(source, destination, amount):    source.balance -= amount    source.save()    destination.balance += amount    destination.save()
```

This example illustrates atomicity, but a real financial transfer also needs:

- Positive amount validation.
- Currency consistency.
- Account ownership and authorization.
- Concurrent update protection.
- Sufficient-funds checks.
- Idempotency.
- Immutable transaction records.
- Database constraints.
- Reconciliation and auditability.

For concurrent balance changes, investigate row-level locking:

```python
from django.db import transactionwith transaction.atomic():    account = Account.objects.select_for_update().get(        id=account_id    )    # Validate and update while holding the row lock.
```

Do not assume that ordinary read-modify-write operations are safe under concurrency.

## **11.2.7 Django middleware**

Middleware is a processing layer that can inspect or modify requests and responses.

Typical use cases:

- Authentication.
- Security headers.
- Request correlation IDs.
- Logging.
- Session management.
- CORS integration.
- Request timing.

Conceptual example:

```python
import timeclass RequestTimingMiddleware:    def __init__(self, get_response):        self.get_response = get_response    def __call__(self, request):        start = time.perf_counter()        response = self.get_response(request)        elapsed = time.perf_counter() - start        response["X-Request-Time"] = str(elapsed)        return response
```

Avoid putting substantial business logic in middleware.

## **11.2.8 Django authentication and authorization**

Django includes:

- User model.
- Password hashing.
- Authentication backends.
- Groups.
- Permissions.
- Sessions.
- Password-reset mechanisms.

Typical permission design:

```
User
 ├── Groups
 │    ├── Administrator
 │    ├── Operations
 │    └── Merchant Support
 │
 └── Permissions
      ├── view_transaction
      ├── create_merchant
      ├── manage_terminal
      └── approve_refund
```

For fintech applications, distinguish authentication from authorization:

- Authentication: Who is the user?
- Authorization: What is that user permitted to do?

Never rely solely on frontend controls to enforce authorization.

## **11.2.9 Django security**

Important protections and configuration areas:

| Feature                  | Purpose                                    |
| ------------------------ | ------------------------------------------ |
| CSRF protection          | Helps prevent cross-site request forgery   |
| XSS protection practices | Safe template escaping and output handling |
| SQL injection protection | Parameterized ORM queries                  |
| Clickjacking protection  | Frame-related response protections         |
| Password hashing         | Secure password storage                    |
| Host validation          | Restrict valid HTTP host headers           |
| Secure cookies           | Protect session and CSRF cookies           |
| HTTPS settings           | Enforce secure transport behavior          |
| Security middleware      | Apply common security protections          |

Production configuration should explicitly address:

```python
DEBUG = FalseALLOWED_HOSTS = [    "api.example.com",]SESSION_COOKIE_SECURE = TrueCSRF_COOKIE_SECURE = TrueSECURE_SSL_REDIRECT = True
```

These are examples, not a complete production security configuration. Proxy headers, trusted origins, TLS termination, HSTS, and deployment architecture must also be considered.

## **11.2.10 Django strengths and limitations**

| Strengths                                          | Limitations                                                   |
| -------------------------------------------------- | ------------------------------------------------------------- |
| Comprehensive integrated framework                 | Can be excessive for very small services                      |
| Mature ORM and migrations                          | ORM abstraction can obscure SQL costs                         |
| Built-in authentication and admin                  | Customization requires framework knowledge                    |
| Strong security defaults when configured correctly | Incorrect settings can still create vulnerabilities           |
| Large ecosystem                                    | Framework conventions require learning                        |
| Suitable for business applications                 | High-performance async workloads require careful architecture |

**Best suited for:** merchant management systems, administrative portals, internal business platforms, reporting systems, and database-driven applications.

# **11.3 Django REST Framework (DRF)**

**Django REST Framework**

A toolkit for building RESTful APIs using Django.

[Official documentation](https://www.django-rest-framework.org/)

## **11.3.1 What is DRF?**

DRF extends Django with specialized components for HTTP APIs.

It provides:

- Serializers.
- API views.
- ViewSets.
- Routers.
- Authentication.
- Permissions.
- Pagination.
- Filtering.
- Throttling.
- Content negotiation.
- Browsable API interface.

Django is the underlying web framework. DRF is an API-oriented toolkit built on top of it.

## **11.3.2 DRF architecture**

**HTTP API request**

**Authentication and permissions**

**APIView / ViewSet**

**Serializer**

Validation and representation

**Service layer**

Business operations

**Django ORM / PostgreSQL**

## **11.3.3 Serializers**

Serializers convert complex data types into representations suitable for transmission and validate incoming data.

Example:

```python
from rest_framework import serializersclass MerchantSerializer(serializers.ModelSerializer):    class Meta:        model = Merchant        fields = [            "id",            "merchant_id",            "name",            "active",            "created_at",        ]        read_only_fields = [            "id",            "created_at",        ]
```

Validation example:

```python
class PaymentSerializer(serializers.Serializer):    amount = serializers.DecimalField(        max_digits=18,        decimal_places=2,        min_value=0.01    )    currency = serializers.CharField(max_length=3)    def validate_currency(self, value):        value = value.upper()        if value not in {"NPR", "USD"}:            raise serializers.ValidationError(                "Unsupported currency."            )        return value
```

The supported currencies in a real application should come from the actual business and regulatory requirements.

## **11.3.4 API views**

Function-based API view:

```python
from rest_framework.decorators import api_viewfrom rest_framework.response import Response@api_view(["GET"])def health_check(request):    return Response({        "status": "ok"    })
```

Class-based API view:

```python
from rest_framework.views import APIViewfrom rest_framework.response import Responseclass MerchantListView(APIView):    def get(self, request):        merchants = Merchant.objects.filter(active=True)        serializer = MerchantSerializer(            merchants,            many=True        )        return Response(serializer.data)
```

## **11.3.5 ViewSets and routers**

ViewSets group related CRUD operations.

```python
from rest_framework.viewsets import ModelViewSetclass MerchantViewSet(ModelViewSet):    queryset = Merchant.objects.all()    serializer_class = MerchantSerializer
```

Router:

```python
from rest_framework.routers import DefaultRouterrouter = DefaultRouter()router.register(    "merchants",    MerchantViewSet,    basename="merchant")
```

A router generates standard routes based on the registered ViewSet.

Use ViewSets when resource-oriented CRUD behavior fits the API. Use explicit API views when operations require specialized workflows or business semantics.

## **11.3.6 Authentication and permissions**

DRF supports multiple authentication approaches:

- Session authentication.
- Basic authentication.
- Token authentication.
- Custom authentication classes.
- JWT integrations through third-party packages.
- OAuth integrations through appropriate packages.

Permission examples:

```python
from rest_framework.permissions import IsAuthenticatedclass MerchantViewSet(ModelViewSet):    permission_classes = [IsAuthenticated]    queryset = Merchant.objects.all()    serializer_class = MerchantSerializer
```

Authentication alone does not guarantee resource-level authorization. A merchant user should not automatically be able to access another merchant's data.

Implement queryset scoping and object-level permission checks.

## **11.3.7 API design essentials**

A well-designed REST API should address:

| Concern         | Recommended practice                            |
| --------------- | ----------------------------------------------- |
| Resource naming | Use consistent nouns                            |
| HTTP methods    | Apply appropriate semantics                     |
| Status codes    | Return meaningful HTTP status codes             |
| Validation      | Validate at the API boundary                    |
| Pagination      | Limit large collection responses                |
| Filtering       | Expose controlled query parameters              |
| Versioning      | Establish a compatibility strategy              |
| Errors          | Return consistent error structures              |
| Authentication  | Select mechanisms appropriate to the client     |
| Authorization   | Enforce access at resource and operation levels |
| Idempotency     | Support safe retries for appropriate operations |
| Rate limiting   | Protect against excessive requests              |

Example API design:

```
GET    /api/v1/merchants/
POST   /api/v1/merchants/
GET    /api/v1/merchants/{id}/
PATCH  /api/v1/merchants/{id}/
DELETE /api/v1/merchants/{id}/

GET    /api/v1/transactions/
GET    /api/v1/transactions/{id}/
POST   /api/v1/transactions/{id}/refund/
```

A refund is a business operation, not simply an ordinary update to a transaction record.

## **11.3.8 DRF best practices**

- Keep serializers focused on validation and representation.
- Avoid placing complex business workflows inside serializers.
- Keep views thin.
- Put business operations in service functions or domain-oriented modules.
- Use database transactions where required.
- Use `select_related()` and `prefetch_related()`.
- Enforce object-level authorization.
- Validate pagination and filtering.
- Apply request throttling appropriately.
- Test authentication, permissions, validation and error handling.
- Document API contracts.
- Avoid exposing internal model fields unintentionally.

**Best suited for:** merchant APIs, payment management APIs, terminal management APIs, internal service APIs, and backend systems that benefit from Django's integrated ORM and administration features.

# **11.4 Flask**

**Flask**

Lightweight and extensible Python web framework.

[Official documentation](https://flask.palletsprojects.com/)

## **11.4.1 What is Flask?**

Flask is a lightweight Python web framework built around the Werkzeug WSGI toolkit and Jinja templating.

Unlike Django, Flask intentionally provides a smaller core.

Its core capabilities include:

- Routing.
- Request handling.
- Response handling.
- Application and request contexts.
- Error handling.
- Jinja templates.
- Static file serving.

Additional functionality is generally introduced through extensions or application code.

## **11.4.2 Flask architecture**

**HTTP request**

**WSGI server**

Gunicorn · uWSGI

**Flask application**

Routing · Views · Blueprints · Extensions

**Application services and data layer**

SQLAlchemy · PostgreSQL · Redis · External APIs

## **11.4.3 Basic application**

```python
from flask import Flask, jsonifyapp = Flask(__name__)@app.get("/health")def health():    return jsonify({        "status": "ok"    })@app.get("/api/v1/merchants/<merchant_id>")def get_merchant(merchant_id):    return jsonify({        "merchant_id": merchant_id,        "name": "Example Merchant"    })
```

Development server:

```
flask --app app run --debug
```

Do not expose Flask's development server or debugger as a production application server.

## **11.4.4 Application factory pattern**

For larger applications, use an application factory.

```python
from flask import Flaskdef create_app(config_object=None):    app = Flask(__name__)    if config_object:        app.config.from_object(config_object)    register_blueprints(app)    return app
```

Benefits:

- Easier testing.
- Better configuration separation.
- Multiple application instances.
- Cleaner initialization.
- Reduced global state.

## **11.4.5 Blueprints**

Blueprints provide modular organization.

```python
from flask import Blueprint, jsonifypayments_bp = Blueprint(    "payments",    __name__,    url_prefix="/api/v1/payments")@payments_bp.get("/")def list_payments():    return jsonify([])
```

Register:

```python
app.register_blueprint(payments_bp)
```

A larger Flask application might be organized as:

```
app/
├── __init__.py
├── config.py
├── extensions.py
├── api/
│   ├── merchants.py
│   └── payments.py
├── services/
│   ├── payment_service.py
│   └── merchant_service.py
├── repositories/
│   └── payment_repository.py
├── models/
├── schemas/
└── tests/
```

## **11.4.6 Flask extensions**

Common extensions include:

| Extension          | Purpose                        |
| ------------------ | ------------------------------ |
| Flask-SQLAlchemy   | SQLAlchemy integration         |
| Flask-Migrate      | Database migration integration |
| Flask-Login        | User session management        |
| Flask-WTF          | Form handling and CSRF support |
| Flask-Caching      | Caching integration            |
| Flask-Limiter      | Rate limiting                  |
| Flask-CORS         | CORS configuration             |
| Flask-JWT-Extended | JWT-related functionality      |

Always evaluate the maintenance status, compatibility, security posture, and suitability of third-party extensions before adopting them.

## **11.4.7 Flask versus Django**

| Aspect              | Django                             | Flask                                        |
| ------------------- | ---------------------------------- | -------------------------------------------- |
| Design              | Integrated framework               | Minimal core                                 |
| ORM                 | Built-in                           | External integration                         |
| Authentication      | Built-in                           | Extension or custom implementation           |
| Admin interface     | Built-in                           | External or custom                           |
| Project structure   | Convention-oriented                | Flexible                                     |
| Initial development | Fast for conventional applications | Fast for small custom applications           |
| Customization       | Framework conventions              | Greater architectural freedom                |
| Best fit            | Large database-driven applications | Lightweight services and custom applications |

**Best suited for:** small APIs, lightweight microservices, internal tools, model-serving endpoints, prototypes, and applications requiring a minimal framework.

# **11.5 Node.js**

**Node.js**

JavaScript runtime built on the V8 JavaScript engine.

[Official website](https://nodejs.org/) · [API documentation](https://nodejs.org/docs/latest/api/)

## **11.5.1 What is Node.js?**

Node.js allows JavaScript to execute outside a web browser.

It is commonly used for:

- Backend APIs.
- Real-time applications.
- WebSocket servers.
- Event-driven services.
- Command-line tools.
- Build tooling.
- Developer automation.

Node.js uses the V8 engine and provides an event-driven runtime with asynchronous I/O.

### **Important distinction**

JavaScript is the programming language.

Node.js is the runtime environment.

npm is a package manager and package ecosystem commonly used with Node.js.

TypeScript is a statically typed language that is generally transformed into JavaScript before execution.

## **11.5.2 Node.js architecture**

**Node.js application**

**JavaScript execution**

V8 engine · Main JavaScript thread

**Event loop**

Coordinates callbacks and asynchronous work

**libuv**

I/O and worker-pool facilities

**Operating system**

Sockets · Filesystem · Processes · Threads

## **11.5.3 Event loop**

The event loop enables Node.js to coordinate asynchronous operations without blocking the main JavaScript execution thread while waiting for many types of I/O.

Simplified example:

```js
console.log("Start");

setTimeout(() => {
    console.log("Timer");
}, 0);

console.log("End");
```

Typical output:

```
Start
End
Timer
```

The exact event-loop behavior involves multiple queues and phases. It is important to understand:

- Synchronous execution.
- Timers.
- Promise microtasks.
- I/O callbacks.
- Event-loop phases.
- Event-loop blocking.

### **Why this matters**

A Node.js application can serve many concurrent I/O-bound requests efficiently, but a long-running CPU-intensive task on the main thread can delay unrelated requests.

For CPU-intensive work, consider:

- Worker threads.
- Child processes.
- Dedicated compute services.
- Native extensions.
- Job queues.

## **11.5.4 Basic HTTP server**

```js
const http = require("node:http");

const server = http.createServer((req, res) => {
    res.writeHead(200, {
        "Content-Type": "application/json"
    });

    res.end(JSON.stringify({
        status: "ok"
    }));
});

server.listen(3000, "127.0.0.1");
```

Run:

```
node server.js
```

## **11.5.5 Express and other Node.js frameworks**

Although Node.js itself is a runtime, developers commonly combine it with a web framework.

**Express.js**

Minimalist web framework with middleware-based request handling and routing.

[Documentation](https://expressjs.com/)

**NestJS**

Structured TypeScript framework with modules, dependency injection, decorators and support for multiple transport patterns.

[Documentation](https://docs.nestjs.com/)

**Fastify**

Performance-oriented Node.js web framework with schema-based validation and serialization support.

[Documentation](https://fastify.dev/)

These are useful ecosystem references even if Express, NestJS, and Fastify are not currently core parts of your declared stack.

## **11.5.6 npm and package management**

Initialize a project:

```
npm init -y
```

Install a dependency:

```
npm install express
```

Install a development dependency:

```
npm install --save-dev typescript
```

Run scripts:

```
npm run build
npm test
```

Important project files:

| File                | Purpose                                      |
| ------------------- | -------------------------------------------- |
| `package.json`      | Project metadata and dependency declarations |
| `package-lock.json` | Locked dependency resolution                 |
| `node_modules/`     | Installed packages                           |
| `tsconfig.json`     | TypeScript compiler configuration            |
| `.npmrc`            | npm configuration                            |

Use lockfiles in application repositories and prefer `npm ci` in reproducible CI environments.

## **11.5.7 TypeScript with Node.js**

Example:

```js
interface PaymentRequest {
    transactionId: string;
    amount: number;
    currency: string;
}

function validatePayment(
    payment: PaymentRequest
): boolean {
    return (
        payment.amount > 0 &&
        payment.transactionId.length > 0
    );
}
```

Important: TypeScript types are removed during compilation. They do not validate untrusted HTTP input at runtime.

Use runtime validation libraries or explicit validation logic at API boundaries.

## **11.5.8 Node.js best practices**

- Use a supported runtime release.
- Prefer TypeScript for larger codebases where its benefits justify the tooling.
- Avoid blocking the event loop.
- Validate all external input.
- Handle rejected promises.
- Implement graceful shutdown.
- Set request and dependency timeouts.
- Use structured logging.
- Store secrets outside source code.
- Lock and audit dependencies.
- Avoid unbounded in-memory queues.
- Apply rate limits and request-size limits.

**Best suited for:** real-time services, WebSocket applications, API gateways, asynchronous integrations, frontend build tooling, and JavaScript/TypeScript backend services.

# **11.6 Angular**

**Angular**

A structured TypeScript-based web application framework.

[Official documentation](https://angular.dev/)

## **11.6.1 What is Angular?**

Angular is a frontend framework for building client-side web applications.

It provides:

- Components.
- Templates.
- Dependency injection.
- Routing.
- Forms.
- HTTP communication.
- Reactive programming integration.
- Change detection.
- Application build tooling.
- Testing support.

Angular is particularly useful for large, structured frontend applications.

## **11.6.2 Angular architecture**

**Angular application**

**Components**

UI and interaction

**Templates**

Declarative HTML

**Services**

Reusable application logic

**Router**

Navigation

**HTTP client / API services**

**Backend APIs**

Django REST Framework · Flask · Node.js · Rust services

## **11.6.3 Components**

Angular applications are built from components.

A component generally contains:

- TypeScript class.
- HTML template.
- CSS styles.
- Metadata.

Example:

```js
import { Component } from '@angular/core';

@Component({
    selector: 'app-merchant',
    standalone: true,
    template: `
        <h2>{{ merchantName }}</h2>
        <button (click)="refresh()">
            Refresh
        </button>
    `
})
export class MerchantComponent {
    merchantName = 'Example Merchant';

    refresh(): void {
        console.log('Refreshing merchant');
    }
}
```

## **11.6.4 Services and dependency injection**

Services provide reusable logic and shared functionality.

```js
import { Injectable } from '@angular/core';

@Injectable({
    providedIn: 'root'
})
export class MerchantService {

    getMerchantName(): string {
        return 'Example Merchant';
    }
}
```

Inject the service:

```js
import { Component, inject } from '@angular/core';
import { MerchantService } from './merchant.service';

@Component({
    selector: 'app-merchant',
    template: `<p>{{ name }}</p>`
})
export class MerchantComponent {

    private merchantService = inject(MerchantService);

    name = this.merchantService.getMerchantName();
}
```

Dependency injection helps decouple components from implementation details and improves testability.

## **11.6.5 Routing**

Angular Router supports client-side navigation.

Conceptual route configuration:

```js
import { Routes } from '@angular/router';

export const routes: Routes = [
    {
        path: 'dashboard',
        loadComponent: () =>
            import('./dashboard.component')
                .then(m => m.DashboardComponent)
    },
    {
        path: 'merchants',
        loadComponent: () =>
            import('./merchants.component')
                .then(m => m.MerchantsComponent)
    }
];
```

Lazy loading helps defer code until the relevant route is accessed.

## **11.6.6 HTTP client**

Angular's HTTP client supports API communication.

```js
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';

@Injectable({
    providedIn: 'root'
})
export class MerchantApiService {

    private http = inject(HttpClient);

    getMerchants() {
        return this.http.get(
            '/api/v1/merchants/'
        );
    }
}
```

Configure authentication and error handling through appropriate interceptors and service layers.

Never embed confidential API keys or privileged credentials in browser-delivered frontend code.

## **11.6.7 RxJS and reactive programming**

Angular integrates with RxJS, which provides observables and operators.

Important concepts:

- Observable.
- Observer.
- Subscription.
- Subject.
- BehaviorSubject.
- Operators.
- Unsubscription.
- Error handling.
- Stream composition.

Example:

```js
import { debounceTime, distinctUntilChanged } from 'rxjs';

searchTerms.pipe(
    debounceTime(300),
    distinctUntilChanged()
).subscribe(term => {
    console.log(term);
});
```

Understand subscription lifecycle management to avoid unnecessary retained subscriptions and memory leaks.

## **11.6.8 Angular application structure**

```
src/
├── app/
│   ├── core/
│   │   ├── auth/
│   │   ├── interceptors/
│   │   └── services/
│   │
│   ├── shared/
│   │   ├── components/
│   │   ├── directives/
│   │   └── pipes/
│   │
│   ├── features/
│   │   ├── dashboard/
│   │   ├── merchants/
│   │   ├── terminals/
│   │   └── transactions/
│   │
│   ├── app.config.ts
│   └── app.routes.ts
│
├── assets/
├── styles/
└── index.html
```

## **11.6.9 Angular best practices**

- Use feature-oriented organization.
- Keep components focused.
- Use services for reusable application logic.
- Apply lazy loading where appropriate.
- Use reactive forms for complex forms.
- Use strict TypeScript settings.
- Validate data at the backend.
- Apply route guards as navigation controls, not as a replacement for backend authorization.
- Avoid unnecessary subscriptions.
- Implement accessible interfaces.
- Test components, services and critical workflows.
- Optimize production bundles.

**Best suited for:** merchant dashboards, payment operations portals, terminal management systems, analytics dashboards, and enterprise administrative applications.

# **11.7 OpenAPI**

**OpenAPI Specification (OAS)**

A language-agnostic specification for describing HTTP APIs.

[Specification](https://spec.openapis.org/oas/latest.html)

## **11.7.1 What is OpenAPI?**

OpenAPI is a machine-readable contract that describes an HTTP API.

It defines information such as:

- API metadata.
- Servers.
- Paths.
- HTTP methods.
- Parameters.
- Request bodies.
- Responses.
- Data schemas.
- Authentication schemes.
- Reusable components.

OpenAPI is not a web framework and does not implement the API itself.

It describes how an API is expected to behave.

## **11.7.2 Why OpenAPI matters**

Consider a bank integrating with your payment notification API.

Without a clear contract, the bank and API provider may disagree about:

- Field names.
- Data types.
- Required fields.
- Authentication.
- Error handling.
- HTTP status codes.
- Idempotency.
- Retry behavior.

OpenAPI makes the technical contract explicit and machine-readable.

## **11.7.3 OpenAPI document structure**

OpenAPI documents are commonly written in YAML or JSON.

Example:

```yaml
openapi: 3.1.0

info:
  title: Payment API
  version: 1.0.0
  description: Payment management API

servers:
  - url: https://api.example.com

paths:
  /api/v1/health:
    get:
      summary: Health check
      operationId: healthCheck

      responses:
        "200":
          description: Service is healthy
          content:
            application/json:
              schema:
                type: object
                properties:
                  status:
                    type: string
                    example: ok
```

## **11.7.4 Components and reusable schemas**

Reusable schemas reduce duplication.

```yaml
components:
  schemas:

    Payment:
      type: object
      required:
        - transactionId
        - amount
        - currency

      properties:
        transactionId:
          type: string

        amount:
          type: number
          minimum: 0

        currency:
          type: string
          minLength: 3
          maxLength: 3
```

A schema describes the structure and constraints of data.

For financial systems, carefully consider decimal precision, currency representation, rounding, and serialization.

For example, binary floating-point values are generally unsuitable for representing exact monetary amounts. A decimal representation or integer minor-unit representation is usually preferable.

## **11.7.5 Authentication definitions**

Example API-key scheme:

```yaml
components:
  securitySchemes:
    ApiKeyAuth:
      type: apiKey
      in: header
      name: X-API-Key

security:
  - ApiKeyAuth: []
```

OpenAPI can describe authentication requirements, but it does not implement authentication or enforce authorization.

## **11.7.6 API contract lifecycle**

A robust API lifecycle:

1. Define the API requirements.
2. Design the OpenAPI document.
3. Review the contract with stakeholders.
4. Validate the specification.
5. Generate documentation.
6. Generate client or server scaffolding if appropriate.
7. Implement the API.
8. Test implementation against the contract.
9. Manage versioning and compatibility.
10. Publish and maintain the contract.

OpenAPI is especially valuable when different teams develop the frontend, backend, bank integration, and external services independently.

# **11.8 Swagger**

**Swagger**

A family of tools for designing, documenting and working with OpenAPI-described APIs.

[Official website](https://swagger.io/)

## **11.8.1 OpenAPI versus Swagger**

This distinction is important.

| OpenAPI                      | Swagger                                 |
| ---------------------------- | --------------------------------------- |
| Specification                | Tooling ecosystem                       |
| Defines API contracts        | Helps work with API contracts           |
| Machine-readable description | Documentation, design and testing tools |
| Language-agnostic            | Tool-specific implementations           |

Common Swagger tools:

- Swagger Editor.
- Swagger UI.
- Swagger Codegen.


## **11.8.2 Swagger UI**

Swagger UI renders an OpenAPI document into interactive API documentation.

Typical features:

- Browse API endpoints.
- View request and response schemas.
- Inspect parameters.
- Execute API requests.
- View response codes and payloads.
- Inspect authentication requirements.

It is particularly useful during API development and integration testing.

## **11.8.3 Swagger Editor**

Swagger Editor provides an environment for creating and validating OpenAPI specifications.

It helps identify:

- Invalid YAML.
- Incorrect schema structure.
- Missing references.
- Invalid OpenAPI definitions.
- Inconsistent operation definitions.

## **11.8.4 Swagger Codegen**

Code-generation tools can generate client SDKs or server scaffolding from an API specification.

This can accelerate integration, but generated code must still be reviewed and tested.

Do not assume generated code automatically provides:

- Secure authentication.
- Correct business logic.
- Proper error handling.
- Transaction safety.
- Authorization.
- Production readiness.

# **11.9 Bash — Shell scripting and automation**

**Bash**

Command interpreter and scripting language commonly used on Linux systems.

[Official website](https://www.gnu.org/software/bash/) · [Reference manual](https://www.gnu.org/software/bash/manual/)

Bash was introduced in the Linux chapter as part of system administration. Here, the focus is on Bash as a software engineering and automation tool.

## **11.9.1 Bash use cases**

- Build automation.
- Deployment scripts.
- CI/CD pipelines.
- Environment configuration.
- Log processing.
- Backup automation.
- Service administration.
- Development tooling.
- Test orchestration.
- Release management.

## **11.9.2 Variables and expansion**

```bash
APP_NAME="payment-api"
ENVIRONMENT="production"

echo "$APP_NAME"
echo "${APP_NAME}-${ENVIRONMENT}"
```

Prefer braces when combining variables with adjacent characters.

## **11.9.3 Conditional statements**

```bash
if [[ -f "./config.yaml" ]]; then
    echo "Configuration found"
else
    echo "Configuration missing"
fi
```

## **11.9.4 Loops**

```bash
for service in api worker scheduler; do
    echo "Checking $service"
done
```

```bash
while IFS= read -r line; do
    printf '%s\n' "$line"
done < input.txt
```

## **11.9.5 Functions**

```bash
log_info() {
    printf '[INFO] %s\n' "$*"
}

log_error() {
    printf '[ERROR] %s\n' "$*" >&2
}

log_info "Deployment started"
```

## **11.9.6 Error handling**

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

cleanup() {
    echo "Cleanup"
}

trap cleanup EXIT

if ! command -v cargo >/dev/null 2>&1; then
    echo "Cargo is not installed" >&2
    exit 1
fi

cargo build --release
```

`set -e` has exceptions and can behave unexpectedly in certain conditionals, functions, and pipelines. It is useful, but not a substitute for explicit error handling.

## **11.9.7 Safe argument handling**

Avoid:

```bash
rm -rf $TARGET
```

Prefer:

```bash
rm -rf -- "$TARGET"
```

But quoting alone is not sufficient. Validate that the target is nonempty and is within the intended directory before destructive operations.

## **11.9.8 Bash in CI/CD**

Example:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

echo "Running tests"

cargo fmt --check
cargo clippy -- -D warnings
cargo test

echo "Build verification completed"
```

For larger automation workflows, use the appropriate pipeline engine rather than making one enormous shell script responsible for every deployment decision.

## **11.9.9 Bash best practices**

- Use `#!/usr/bin/env bash`.
- Quote variable expansions.
- Use arrays instead of constructing command strings.
- Prefer `[[ ... ]]` for Bash conditionals.
- Handle failures explicitly.
- Use `trap` for cleanup.
- Validate paths and arguments.
- Avoid parsing `ls` output.
- Use `printf` for predictable formatting.
- Make scripts idempotent where practical.
- Separate configuration from executable logic.
- Never hardcode passwords or private keys.

# **11.10 Framework selection and comparison**

Choosing a framework should be based on architectural requirements, team capabilities, performance characteristics, maintainability, and operational needs.

## **11.10.1 Backend framework comparison**

| Technology | Language   | Primary strength                    | Typical application              |
| ---------- | ---------- | ----------------------------------- | -------------------------------- |
| Django     | Python     | Integrated application platform     | Business applications            |
| DRF        | Python     | REST API development                | Enterprise APIs                  |
| Flask      | Python     | Minimal and flexible                | Lightweight APIs                 |
| Node.js    | JavaScript | Event-driven runtime                | Real-time and I/O-heavy services |
| Express    | JavaScript | Minimal HTTP framework              | Node.js APIs                     |
| NestJS     | TypeScript | Structured architecture             | Larger TypeScript backends       |
| Fastify    | JavaScript | Performance-oriented HTTP framework | API services                     |

## **11.10.2 Frontend and backend responsibilities**

| Concern            | Angular                 | Django / DRF              | Flask                    | Node.js                        |
| ------------------ | ----------------------- | ------------------------- | ------------------------ | ------------------------------ |
| User interface     | Yes                     | Templates or API backend  | Templates or API backend | Usually API backend            |
| API consumption    | Yes                     | Yes                       | Yes                      | Yes                            |
| API implementation | Not its primary role    | Yes                       | Yes                      | Yes                            |
| Database ORM       | No built-in server ORM  | Django ORM                | External integration     | External integration           |
| Authentication     | Client-side integration | Built-in Django ecosystem | Extension/custom         | Framework or library dependent |
| Routing            | Client-side routing     | Server-side URL routing   | Server-side routing      | Framework dependent            |

## **11.10.3 Choosing based on your application**

| Application                                   | Reasonable technology choice             |
| --------------------------------------------- | ---------------------------------------- |
| Merchant management dashboard                 | Angular + Django REST Framework          |
| Internal administrative portal                | Django                                   |
| Small integration API                         | Flask                                    |
| High-concurrency WebSocket service            | Node.js                                  |
| Payment API with established Django ecosystem | Django REST Framework                    |
| Data science model-serving API                | Flask or Django, depending on complexity |
| Large structured TypeScript backend           | Node.js with NestJS                      |
| API documentation and integration contract    | OpenAPI + Swagger UI                     |

These are starting points, not rigid rules. A single organization may reasonably use multiple frameworks when each has a clear responsibility and operational ownership.

# **11.11 Integrating the technologies**

The technologies in this chapter become more useful when understood as parts of one application architecture.

## **Example: Merchant management platform**

**Angular frontend**

Merchant dashboard · Terminal management · Reporting

HTTPS / JSON

**Django REST Framework**

Authentication · Authorization · Validation · API operations

**PostgreSQL**

Persistent business data

**Redis**

Cache and temporary state

**Linux deployment environment**

Nginx · Application server · systemd · Monitoring

### **Responsibilities**

| Component  | Responsibility                                |
| ---------- | --------------------------------------------- |
| Angular    | User interaction and frontend state           |
| Django     | Application framework and backend integration |
| DRF        | HTTP API endpoints and serialization          |
| PostgreSQL | Durable relational data                       |
| Redis      | Cache and selected ephemeral workloads        |
| OpenAPI    | API contract                                  |
| Swagger UI | API documentation                             |
| Bash       | Build, deployment and operational automation  |
| Linux      | Runtime operating environment                 |

## **11.11.1 API contract-first workflow**

A useful development workflow is:

1. Define requirements with business analysts.
2. Design the API contract using OpenAPI.
3. Review the contract with frontend and backend developers.
4. Generate or publish API documentation using Swagger tooling.
5. Implement the backend in DRF, Flask, or Node.js.
6. Implement the Angular frontend against the agreed contract.
7. Validate request and response behavior.
8. Run integration and security tests.
9. Deploy through CI/CD.
10. Monitor production behavior.

This approach reduces frontend/backend coordination problems and helps prevent undocumented API changes.

# **11.12 Testing strategy**

Testing should exist at multiple levels.

| Test type           | What it verifies                           | Example                            |
| ------------------- | ------------------------------------------ | ---------------------------------- |
| Unit testing        | Individual functions and classes           | Payment validation                 |
| Component testing   | Framework components                       | Angular component behavior         |
| API testing         | HTTP endpoint behavior                     | DRF merchant endpoint              |
| Integration testing | Multiple components working together       | API + PostgreSQL                   |
| Contract testing    | API conforms to its specification          | OpenAPI validation                 |
| End-to-end testing  | Complete user workflow                     | Merchant onboarding                |
| Security testing    | Common vulnerabilities and access controls | Authorization and input validation |
| Performance testing | Response times and capacity                | Concurrent API requests            |

### **Useful testing tools**

| Ecosystem     | Tools                                                       |
| ------------- | ----------------------------------------------------------- |
| Python        | pytest, unittest                                            |
| Django        | Django TestCase                                             |
| DRF           | APIClient, APITestCase                                      |
| Flask         | pytest, Flask test client                                   |
| Node.js       | Node.js test runner, Jest, Vitest                           |
| Angular       | Angular testing utilities, Vitest or configured test runner |
| API contracts | OpenAPI validators and schema-based test tools              |

Do not confuse successful endpoint testing with complete business correctness. Payment operations require explicit tests for concurrency, duplicate requests, retries, reversals, and failure recovery.

# **11.13 Security considerations across frameworks**

Framework security features are useful, but application-level security remains the developer's responsibility.

| Security concern | Engineering approach                                    |
| ---------------- | ------------------------------------------------------- |
| Authentication   | Use established, appropriately configured mechanisms    |
| Authorization    | Enforce permissions on backend operations and resources |
| Input validation | Validate all untrusted input                            |
| SQL injection    | Parameterized database access                           |
| XSS              | Context-aware output encoding                           |
| CSRF             | Apply protections to browser-based session workflows    |
| CORS             | Restrict permitted origins where appropriate            |
| Secrets          | Use controlled secret management                        |
| Dependencies     | Scan, update and pin dependencies                       |
| TLS              | Use secure transport                                    |
| Logging          | Exclude secrets and sensitive payment data              |
| API abuse        | Rate limiting, quotas and request limits                |
| Session security | Secure cookies and session lifecycle controls           |

For payment-related systems, apply data minimization, access control, audit logging, cryptographic protection, and the applicable PCI DSS requirements to the complete system—not only the web framework.

# **11.14 Practical projects**

**Project 01 — Merchant Management Dashboard**

Angular + Django REST Framework + PostgreSQL.

Build merchant registration, profiles, terminal assignment, user roles, and operational reporting.

Recommended starting project

[MonoPi — Complete API Monitoring & Management Platform by Nurul Amin for Zendeeps on Dribbble](https://images.openai.com/static-rsc-4/b8BZn3s5CLDnMH-TfG9nGR84tmHRky6dezqGOxwiPgoErmyhdqBTtvoRn5hjYLBm92TEJEpZdGBkxVGkUC3Yns1On2cKwpEZVo2gkjnRD5ZmWVGS-osI7i1hR4r0rdWcDoGRz3QKqTyy3dTDJYMoM6DLhnonEl_5kEa81Ip3PvQ?purpose=inline)

**Project 02 — API Contract and Documentation Platform**

OpenAPI + Swagger UI + Django REST Framework.

Design, publish, validate, and test a versioned API contract.

[sujith.dev | Backend Engineer Portfolio](https://images.openai.com/static-rsc-4/odIlR-sm2tBt19rhCgIK_FruW02_cLjzukfONtrNbtOsJnTcqp2Qt3UCoiejvPt-4kKKScTr7u86gr6Oy1TZWLXk9HNf8a-1apzY-i1WCEE11QyWRdoskoHeK9W_TwSZZxdlTnEHw9LTboz_MoXYLpMRLFyjNFNZTmAdkaa-_Y0?purpose=inline)

**Project 03 — Real-Time Transaction Notification Service**

Node.js + WebSockets + Redis.

Deliver authenticated transaction notifications to connected dashboard clients.

[Build an observability solution using managed AWS services and the OpenTelemetry standard | AWS Cloud Operations Blog](https://images.openai.com/static-rsc-4/ngnDiKUXO3uKsjMPtPjglyLpVKpNEAdL-08dJ31v0NbL9pSse7RvNfPCmGl4vTWZq3zXSlLVLr7uQj5mw5uN3BMvd1TlGCcMwVi8g0Qi6pyVGZTJ1PZpiDXt_SxjgtuVU1zdewJ7ZYXaQ_9k-HMMk7-FFQ3vj96Hu7Qcqtr6fvY?purpose=inline)

**Project 04 — Lightweight Service Integration**

Flask + PostgreSQL + Bash.

Build an integration API with health checks, structured logging, database access and deployment automation.

[What Makes a Good Software Architecture Diagram? A Guide](https://images.openai.com/static-rsc-4/6jrYovKZafbY9P7iyqwb62lO7cNaStJ2iZw9SWf7_C5LA6sFFll73fgK92hD-sqjMziqQgx92VFGMivXEjQ2DW-K1bUT5hIKIk39yNkGFF9g_NW2bGiNIrdHhEzPRnCEiq8gjwV3ufi8CzeWyJyK6IDJq0znD_rF2zZtEyqE_P0?purpose=inline)

**Project 05 — Multi-Framework Backend Integration**

Angular + Django + Node.js + OpenAPI.

Use separate services for merchant management and asynchronous notification processing, with documented API contracts.

# **11.15 Knowledge assessment**

1. Explain the difference between Django and Django REST Framework.
2. What is the difference between Django's MTV pattern and MVC?
3. How does Django ORM translate model operations into database queries?
4. What is the N+1 query problem?
5. When would you use `select_for_update()`?
6. What is the purpose of Django middleware?
7. Explain serializers in DRF.
8. What is the difference between an APIView and a ViewSet?
9. Why should business logic generally not be placed entirely inside serializers?
10. How does Flask differ architecturally from Django?
11. What is the application factory pattern?
12. What is the difference between Node.js and JavaScript?
13. Explain the Node.js event loop.
14. Why can CPU-intensive operations affect Node.js performance?
15. What is the purpose of npm lockfiles?
16. Explain Angular components, services and dependency injection.
17. What is an observable in RxJS?
18. What is the difference between client-side and server-side routing?
19. What is OpenAPI, and why is it language-independent?
20. Explain the difference between OpenAPI and Swagger.
21. How would you implement contract-first API development?
22. What are the risks of exposing frontend credentials?
23. What is the role of Bash in CI/CD?
24. Why should TypeScript applications still perform runtime validation?
25. How would you design a secure merchant-management application using these technologies?

# **11.16 Quick reference**

| Technology | Learn deeply | Important concepts                                                     |
| ---------- | ------------ | ---------------------------------------------------------------------- |
| Django     | Medium–High  | ORM, models, views, middleware, authentication, migrations             |
| DRF        | High         | Serializers, APIViews, ViewSets, permissions, pagination               |
| Flask      | Medium       | Routing, application factories, blueprints, extensions                 |
| Node.js    | High         | V8, event loop, asynchronous I/O, npm, streams                         |
| Angular    | Medium–High  | Components, services, DI, routing, RxJS, forms                         |
| OpenAPI    | High         | Paths, operations, schemas, responses, security                        |
| Swagger    | Medium       | Swagger UI, Editor, Codegen                                            |
| Bash       | High         | Variables, arrays, control flow, functions, error handling, automation |

## **11.17 Recommended references**

| Resource                                                                                               | Focus                                           |
| ------------------------------------------------------------------------------------------------------ | ----------------------------------------------- |
| [Django Documentation](https://docs.djangoproject.com/)                         | Django architecture and application development |
| [DRF Documentation](https://www.django-rest-framework.org/)                     | REST APIs and serializers                       |
| [Flask Documentation](https://flask.palletsprojects.com/)                       | Lightweight Python web applications             |
| [Node.js API Documentation](https://nodejs.org/docs/latest/api/)                | Runtime internals and APIs                      |
| [MDN JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript) | JavaScript language and web development         |
| [Angular Documentation](https://angular.dev/)                                   | Frontend architecture                           |
| [RxJS Documentation](https://rxjs.dev/)                                         | Reactive programming                            |
| [OpenAPI Specification](https://spec.openapis.org/)                             | API contracts                                   |
| [Swagger Documentation](https://swagger.io/docs/)                               | API tooling                                     |
| [Bash Reference Manual](https://www.gnu.org/software/bash/manual/)              | Shell scripting                                 |

## **Part 11 completion checklist**

**1. Python web frameworks**

Understand Django architecture and MTV

Understand Django models and ORM

Understand migrations and transactions

Understand authentication and authorization

Understand Django middleware

Understand DRF serializers and validation

Understand APIViews, ViewSets and routers

Understand Flask application factories and blueprints

**2. JavaScript and frontend frameworks**

Understand Node.js runtime architecture

Understand event loop and asynchronous I/O

Understand npm and dependency management

Understand Angular components and templates

Understand services and dependency injection

Understand Angular routing and HTTP client

Understand RxJS observables and subscriptions

**3. API standards and tooling**

Understand OpenAPI document structure

Define paths, schemas and responses

Describe authentication schemes

Use Swagger UI and Swagger Editor

Understand contract-first development

**4. Automation and engineering**

Write safe Bash scripts

Use shell scripts in CI/CD

Understand framework testing strategies

Apply security practices across application layers

Understand multi-framework integration

