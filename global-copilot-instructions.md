# Copilot Global Rules for Python Code

These rules are **mandatory** and must be followed in **all Python-generated code**.  
They are based on the teachings of Robert C. Martin (*Clean Code*, *Clean Architecture*), SOLID principles, and the practice of TDD (Test-Driven Development).

---

## 1. General Principles
- Follow **Clean Code fundamentals**: readability, simplicity, avoid duplication, single responsibility.  
- Apply **SOLID principles** when designing classes and modules.  
- Practice **TDD**: always provide unit test examples before or alongside the code.  

---

## 2. Style and Syntax Rules
- **Do not use ternary operators** (`a = 3 if b == 5 else 8`). Use explicit `if/else`.  
- **Do not use lambda functions**. Define functions with `def` and a clear name.  
- **Functions must not exceed 4 lines of code**.  
  - If a function grows too large, refactor it into smaller helper functions.  
- Always use **static typing** (`typing`) in functions, variables, and classes.  
- Follow **PEP8** and Pythonic idioms.
- Always use **descriptive names** for test methods, indicating the expected behavior.

---

## 3. Naming Conventions
- Follow recommended naming guides:  
  - [Naming Cheatsheet](https://github.com/kettanaito/naming-cheatsheet)  
  - [Better Programming - Naming Framework](https://betterprogramming.pub/a-useful-framework-for-naming-your-classes-functions-and-variables-e7d186e3189f)  
  - [Opinionated Naming Guide](https://medium.com/swlh/an-opinionated-guide-to-naming-your-code-aimed-at-new-developers-6f769d60e098)  

### Classes
- Use **PascalCase**.  
- Names should clearly describe the role or responsibility.
- Methods should *always* be short and do 1 thing
- Avoid unnecessary comments in methods, as they should be self-explanatory.
- Use SOLID principles to ensure classes are cohesive and focused on a single responsibility.
- Follow the **SOLID principles** for class design:
  - **S**ingle Responsibility Principle
  - **O**pen/Closed Principle
  - **L**iskov Substitution Principle
  - **I**nterface Segregation Principle
  - **D**ependency Inversion Principle

❌ Incorrect:
```python
class VideoToAudioTestCase(TestCase):
    def setUp(self):
        self.video_path = TEST_VIDEO_PATH
        self.audio_path = TEST_AUDIO_PATH
        self.transcriber = VideoToAudio(self.video_path, self.audio_path)
        # Set dummy Azure Speech env vars for tests
        os.environ["AZURE_SPEECH_KEY"] = "dummy-key"
        os.environ["AZURE_SPEECH_REGION"] = "dummy-region"
```

✅ Correct:
```python
class VideoToAudioTestCase(TestCase):
    def setUp(self):
        self.video_path = TEST_VIDEO_PATH
        self.audio_path = TEST_AUDIO_PATH
        self.transcriber = VideoToAudio(self.video_path, self.audio_path)
        self.set_dummy_env_vars_for_tests()
    
    @staticmethod
    def set_dummy_env_vars_for_tests():
        os.environ["AZURE_SPEECH_KEY"] = "dummy-key"
        os.environ["AZURE_SPEECH_REGION"] = "dummy-region"
```

### Functions
- Use **snake_case**.  
- Names should indicate **action** or **effect** (`calculate_total`, `send_email`).  
- Avoid abbreviations, generic, or ambiguous names.  
- **Never** define functions inside other functions
- Functions should be **short** and focused on a single task.
- In Django **Never** use function based views, **always** use class based views.

### Variables
- Use **snake_case**.  
- Names should clearly describe the variable’s purpose.  
- Avoid single-letter names except in very short loops.  

---

## 4. Examples of Good Practices

✅ Correct:
```python
from pathlib import Path
from typing import List

def calculate_discount(price: float, percentage: float) -> float:
    return price * (1 - percentage / 100)
```


❌ Incorrect:
```python
a = 3 if b == 5 else 8
discount = lambda x: x * 0.9
def very_long_function(price, perc): print(price * (1 - perc/100))
```

# 5. Tests

- Always accompany code with **unit tests organized in classes**.  
- For **Django** projects, use `django.test.TestCase` as the base class.  
- For generic **Python** projects, use `unittest.TestCase`.  
- Group in the same class the tests that validate a single module, model, or functionality.  
- Keep tests **small**, readable, with method names that describe expected behavior.  
- Avoid multiple responsibilities in the same test class.  

## Example in Generic Python
```python
import unittest

class TestDiscount(unittest.TestCase):
    def test_calculate_discount_applies_percentage(self):
        self.assertEqual(calculate_discount(100, 10), 90.0)

if __name__ == "__main__":
    unittest.main()
```

## Example in Django
```python
from django.test import TestCase
from shop.models import Product

class ProductModelTest(TestCase):
    def test_discount_is_applied_correctly(self):
        product = Product(name="Book", price=100)
        self.assertEqual(product.get_discounted_price(10), 90.0)
```


❌ Incorrect:
```python
class VideoToAudioTestCase(TestCase):
    def setUp(self):
        self.video_path = TEST_VIDEO_PATH
        self.audio_path = TEST_AUDIO_PATH
        self.transcriber = VideoToAudio(self.video_path, self.audio_path)
        # Set dummy Azure Speech env vars for tests
        os.environ["AZURE_SPEECH_KEY"] = "dummy-key"
        os.environ["AZURE_SPEECH_REGION"] = "dummy-region"
```

✅ Correct:
```python
class VideoToAudioTestCase(TestCase):
    def setUp(self):
        self.video_path = TEST_VIDEO_PATH
        self.audio_path = TEST_AUDIO_PATH
        self.transcriber = VideoToAudio(self.video_path, self.audio_path)
        self.set_dummy_env_vars_for_tests()
    
    @staticmethod
    def set_dummy_env_vars_for_tests():
        os.environ["AZURE_SPEECH_KEY"] = "dummy-key"
        os.environ["AZURE_SPEECH_REGION"] = "dummy-region"
```

## 6. Warnings and Static Analysis

- Always **review and fix warnings** reported by your IDE (e.g., PyCharm, VSCode) whenever possible.  
- Always **address SonarQube issues** before merging code. This includes:
  - Code smells
  - Potential bugs
  - Security vulnerabilities
  - Duplications
- Treat warnings as **first-class issues**: do not ignore them unless there is a valid, documented reason.  
- Refactor code proactively to **prevent warnings**, not just react to them.  
- Ensure that fixing warnings **does not break tests**; run all tests after changes.  

## 7. Comments
Avoid bad comments
 - Some comments as your code evolves tend to be missguiding.
 - Necessary comments like docstrings sometimes are needed.
 - Todo comments are acceptable.
 - Explanatory comments usually are a failure on writing clean code.
