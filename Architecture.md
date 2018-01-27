**Architecture:**

1. **Goal:** Keep the UI separate from core game logic
    * **Reason:** Making changes or implementation of UI should not affect core game logic

2. **Goal:** Make app easy to unit test
    * **Reason:** Unit testing allows the code flexibility to change and gives us confidence the app still works

3. **Goal:** Follow rules of S.O.L.I.D.
    1. **S:** Single Responsibility Principle
    2. **O:** Open-closed Principle
    3. **L:** Liskov's Substitution Principle
    4. **I:** Interface Segregation Principle
    5. **D:** Dependency Inversion Principle
    * **Reason:** To keep software flexible and easy to understand
