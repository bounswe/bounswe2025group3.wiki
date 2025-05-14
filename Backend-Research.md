# **API FRAMEWORKS RESEARCH** ([see the related issue](https://github.com/bounswe/bounswe2025group3/issues/76))
### **1. Django REST**
**Key Features:**
- Built-in authentication (OAuth2, JWT) and permission handling.
- Built-in API browsing
- Integrates tightly with Django ORM
- Automatic API documentation generation tools

**Pros:**
- Quick set up and fast development cycles
- Ease of use for CRUD-heavy operations
- Simplified database design due to ORM

**Cons:**
- Tightly coupled to Django.

**Sample Code:**
```python
from rest_framework.views import APIView
from rest_framework.response import Response

class HelloWorld(APIView):
    def get(self, request):
        return Response({"message": "Hello, world!"})
```

### **2. Spring Boot**
**Key Features:**
- Auto-configuration: Attemps to automatically configure the application based on dependencies.
- Excellent dependency management
- Built-in metrics, and health checks.

**Pros:**
- Highly scalable for large enterprise applications
- Strong type safety (due to Java)
- Excellent tooling support (IDEs) 

**Cons:**
- Verbose compared to Python
- More boilerplate and  configuration.

**Sample Code:**
```java
@RestController
public class HelloController {
    @GetMapping("/hello")
    public String hello() {
        return "Hello, world!";
    }
}
```

### Final Decision on API Framework
We have used Django due to its simplicity and lightweight setup. It also have great support for PostgreSQL, offering seamless integration through its ORM.

# DATABASE RESEARCH ([see the related issue](https://github.com/bounswe/bounswe2025group3/issues/76))

### The report on MySQL vs PostgreSQL

- Both MySQL and PostgreSQL are implementations of SQL. Syntactically, they are almost identical. Despite this, many consider PostgreSQL to be a more advanced database than MySQL — while MySQL is easier, has a lower barrier to entry, and greater levels of adoption. ( GPT does not agree with this, here is its answer when I ask him about the ease of these platforms: _'Not really. Both are about equally easy (or hard) to learn at the beginner level. The real difference comes later, as your app grows and you need more from your database.'_ )

-  PostgreSQL is an object-based relational database rather than just a relational database, and many of its advanced features relate to this. However, many developers and analysts will never need these advanced features. 

- MySQL is a purely relational database. PostgreSQL, on the other hand, is an object-relational database. This means that in PostgreSQL, you can store data as objects with properties. Objects are a common data type in many programming languages like Java and .NET. Objects support paradigms like parent-child relationships and inheritance. 
( I believe this could be crucial for us.)

- MySQL is more suitable for beginners and has a shorter learning curve. It takes less time to build a new database project from scratch. It’s simple to set up MySQL as a standalone product or bundle it with other web development technologies like the LAMP stack.

- Since you're learning, planning for growth, and might deal with some evolving data structures (e.g., tracking challenges and logs), PostgreSQL gives you more flexibility and room to grow without complexity.

### Resources
[Udemy Blog](https://blog.udemy.com/mysql-vs-postgresql/?utm_source=adwords&utm_medium=udemyads&utm_campaign=Search_DSA_GammaCatchall_NonP_la.EN_cc.ROW-English&campaigntype=Search&portfolio=ROW-English&language=EN&product=Course&test=&audience=DSA&topic=&priority=Gamma&utm_content=deal4584&utm_term=_._ag_169801645584_._ad_700876640602_._kw__._de_c_._dm__._pl__._ti_dsa-1456167871416_._li_1012782_._pd__._&matchtype=&gad_source=1&gad_campaignid=21341313808&gbraid=0AAAAADROdO2qBuuq1cTdjv5TJScwkXmON&gclid=CjwKCAjwn6LABhBSEiwAsNJrjm8K7l3GK_0-ppgeoWmvmLcHNHSee1ITxwizVbAsNbgct2BM7vRhThoC0DQQAvD_BwE)

[Amazon Blog](https://aws.amazon.com/compare/the-difference-between-mysql-vs-postgresql/?nc1=h_ls)

ChatGPT

### Final Decision on Database
We have decided to go with PostgreSQL due to its integration with other frameworks and its OOP properties.

# TESTING TOOLS RESEARCH ([see the related issue](https://github.com/bounswe/bounswe2025group3/issues/95))

This project uses a modern and robust testing stack to ensure the quality and reliability of the Django REST API. Below is a summary of the testing tools integrated or recommended for use.

---

## 🔹 Core Testing Tools

### [`pytest`](https://docs.pytest.org/en/stable/)
A powerful, expressive, and widely adopted test runner for Python. Offers clean syntax, powerful fixtures, and a rich plugin ecosystem.

### [`pytest-django`](https://pytest-django.readthedocs.io/en/latest/)
Enables smooth integration of `pytest` with Django projects. Handles test databases, Django settings, and ORM access seamlessly.

### [`Django REST Framework test tools`](https://www.django-rest-framework.org/api-guide/testing/)
Includes:
- `APITestCase`: Extends Django's `TestCase` with API-specific assertions.
- `APIClient`: A client that simulates HTTP requests to DRF views, including full routing, authentication, and middleware support.

### [`pytest-drf`](https://pytest-drf.readthedocs.io/en/latest/) *(optional)*
Provides test layering and structural organization for DRF views, serializers, and endpoints in `pytest` style. Useful for large codebases.

---

## 🔹 Test Data Factories

### [`factory_boy`](https://factoryboy.readthedocs.io/en/latest/)
A fixtures replacement tool that generates valid model instances using factory patterns. Works with Django ORM and Faker.

### [`pytest-factoryboy`](https://pytest-factoryboy.readthedocs.io/en/latest/)
Integrates `factory_boy` with `pytest`, turning factories into fixtures (`user`, `post`, etc.) for clean and reusable test data.

---

## 🔹 Mocking & Stubbing Tools

### [`responses`](https://github.com/getsentry/responses)
Mocks out calls made via the `requests` library, enabling you to test API integrations without hitting real external services.

### [`unittest.mock`](https://docs.python.org/3/library/unittest.mock.html)
Built-in Python library for patching and mocking objects, functions, or methods. Useful for isolating logic and mocking internal dependencies.

---

## 🔹 Code Coverage

### [`pytest-cov`](https://pytest-cov.readthedocs.io/en/latest/)
Provides test coverage reports when running `pytest`. Supports terminal, HTML, XML, and fail-under thresholds.

```bash
pytest --cov=your_app --cov-report=term-missing
```
### Final Decision on Test Tool
We have decided to use pytest.
