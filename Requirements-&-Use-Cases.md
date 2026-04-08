**Use Case Diagram**

# Old diagram

<img width="974" height="646" alt="image" src="https://github.com/user-attachments/assets/b3be4601-48c4-4a92-af0b-39d83de4f8af" />

# New Diagram

<img width="872" height="528" alt="image" src="https://github.com/user-attachments/assets/0c9f060b-9be5-4fe2-a39b-790c7e780bb3" />
The system includes a relationship between Visualize Budget and Analyze Spending Patterns because the visual dashboard cannot give accurate spending data until the analytical backend performs a comparative analysis.

**Actors**

1. Student (Primary): Manages goals, inputs data, and reviews visualizations.

2. Banking API (Secondary): Feeds transaction data into the Input Engine.

3. Financial Advisor (Secondary): Provides custom tips through the Goal Optimizer.

**Use Case Descriptions**

* Set Savings Goal: The Student defines a specific target (like a car or rent) and a deadline.

* Track Expenses: The system records money spent via manual entry or the Banking API.

* Visualize Budget: The dashboard translates numbers into charts for the Student to view.

* Receive Actionable Tips: The system analyzes spending "leakage" to suggest specific savings targets.

* Predict Investment Return: The Student inputs potential investments to see projected growth.

**Relationship Refinement**

* Relationship: Visualize Budget "includes" Analyze Spending Patterns.

* Rationale: The Visual Dashboard cannot generate charts until the Analytical Backend performs the analysis. This ensures the visuals accurately represent the processed data.