# Basic Design Principles
- SOLID Principles  
  The SOLID principles are five fundamental design principles that help developers 
  create more maintainable, flexible, and scalable software. Let's explore each one:
  - Single Responsibility Principle (SRP)  
    This principle states that a class should have only one reason to change, meaning it should have only one responsibility or job. When a class handles 
    multiple responsibilities, it becomes coupled in multiple ways, making it more fragile and difficult to maintain.  
    Example:  
    Instead of having a `User` class that handles user authentication, profile management, and notification sending, break it into separate classes:  
    - `UserAuthentication` for login/logout functionality
    - `UserProfileManager` for profile updates
    - `UserNotifier` for sending notifications

    This separation makes each class simpler, more focused, and easier to modify without 
    affecting other parts of the system.

  - Open/Closed Principle (OCP)  
    Software entities (classes, modules, functions) should be open for extension but 
    closed for modification. This means you should be able to add new functionality 
    without changing existing code.  
    Example:  
    Instead of having a PaymentProcessor class with if-else statements for different 
    payment methods that requires modification each time a new payment method is added:  
    ```python
     class PaymentProcessor:
       def process_payment(self, payment_type):
          if payment_type == "CreditCard":
            self.process_credit_card()
          elif payment_type == "PayPal":
            self.process_paypal()  # Adding a new method requires modifying this class
    ```  
    Better Approach (OCP Applied):  
    ```python
    from abc import ABC, abstractmethod

    class PaymentMethod(ABC):
       @abstractmethod
       def process(self):
           pass

    class CreditCardPayment(PaymentMethod):
       def process(self):
           pass

    class PayPalPayment(PaymentMethod):
       def process(self):
           pass
    ```  
  - Liskov Substitution Principle (LSP)  
   Subtypes must be substitutable for their base types without altering the correctness 
   of the program. In other words, if `S` is a subtype of `T`, objects of type `T` may be 
   replaced with objects of type `S` without breaking the program.    
   Example (Violation):  
    ```python
    class Bird:
       def fly(self):
           pass

    class Ostrich(Bird):
       def fly(self):  # Ostriches cannot fly, breaking the expectation
           raise NotImplementedError
    ```   
    Better Approach (LSP Applied):  
    ```python
    class Bird:
      pass

    class FlyingBird(Bird):
      def fly(self):
        pass

    class Ostrich(Bird):  # No need to implement fly()
      pass
    ```

   - Interface Segregation Principle (ISP)  
     No client should be forced to depend on methods it does not use. This principle 
     suggests creating fine-grained interfaces that are client-specific rather than 
     having one large, general-purpose interface.  

     Example (Violation):  
     ```python
     class Worker:
       def work(self):
          pass

       def eat(self):  # Not all workers eat (e.g., robots)
         pass
     ```  
     Better Approach (ISP Applied):    
     ```python
     class Workable:
       def work(self):
         pass

     class Eatable:
       def eat(self):
         pass

     class HumanWorker(Workable, Eatable):
        pass

     class RobotWorker(Workable):  # Does not need to implement eat()
       pass

   - Dependency Inversion Principle (DIP)   
    High-level modules should not depend on low-level modules. Both should depend on 
    abstractions. Abstractions should not depend on details; details should depend on 
    abstractions.
    This Reduces coupling, making the system flexible.  
    Example (Violation):  
     ```python
     class MySQLDatabase:
       def connect(self):
         pass

     class DataManager:
       def __init__(self):
         self.db = MySQLDatabase()  # Tightly coupled to MySQL
     ```  
     Better Approach (DIP Applied):  
     ```python
     from abc import ABC, abstractmethod

     class Database(ABC):
       @abstractmethod
       def connect(self):
         pass

     class MySQLDatabase(Database):
       def connect(self):
         pass

     class PostgreSQLDatabase(Database):
       def connect(self):
         pass

     class DataManager:
       def __init__(self, db: Database):
         self.db = db  # Now any database can be used
     ```  

- DRY (Don't Repeat Yourself)  
  The DRY principle states that "every piece of knowledge must have a single, 
  unambiguous, authoritative representation within a system." In simpler terms, avoid 
  duplicating code, logic, or data.  
  Benefits:
  - Reduces maintenance overhead
  - Decreases the chances of bugs
  - Makes the codebase more concise and easier to understand
  - Facilitates changes that need to be applied consistently  
 
  Example (Violation):  
  ```python
  def get_employee_salary(emp_id):
    # SQL query to get salary
    pass

  def get_manager_salary(emp_id):
    # Almost same SQL query but duplicated logic
    pass
  ```  
  Better Approach (DRY Applied):  
  ```python
  def get_salary(emp_id, role):
    # SQL query handling both employee and manager
    pass
  ```  

- KISS (Keep It Simple, Stupid)  
  The KISS principle advocates for simplicity in design and implementation. It suggests 
  that most systems work best when they are kept simple rather than made complex.  
  Guidelines:
  - Avoid over-engineering
  - Start with the simplest solution that could possibly work
  - Add complexity only when necessary
  - Prefer readable, straightforward code over clever, complex solutions

  Example (Violation):  
  ```python
  class UserManager:
    def __init__(self, user_repo, email_service, logger, cache, metrics, 
    backup_service):
        pass  # Too many dependencies
  ```  
  Better Approach (KISS Applied):  
  ```python
  class UserManager:
    def __init__(self, user_repo):
        self.user_repo = user_repo
  ```  

- YAGNI (You Aren’t Gonna Need It)  
  YAGNI is a principle from Extreme Programming that states you should not add 
  functionality until it is necessary. It's about avoiding speculative development.  
  
  Benefits:
  - Reduces code complexity
  - Minimizes wasted effort
  - Keeps the codebase focused on real, current requirements
  - Prevents feature creep

  Example:
  When building a user registration system, you might be tempted to include advanced 
  features like:

  - Social media integration
  - Multi-factor authentication
  - Different user roles and permissions
  - Password reset via SMS

  But if the current requirements don't call for these features, following YAGNI means 
  you would implement just the basic registration functionality and add these other 
  features only when they become necessary.