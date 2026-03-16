**Use Case Diagram**
<img width="798" height="526" alt="image" src="https://github.com/user-attachments/assets/8074298e-c425-465d-b576-0e8140bd5109" />

The system includes a relationship between 'Visualize Budget' and 'Analyze Spending Patterns' because the visual dashboard cannot render accurate spending data until the analytical backend performs a comparative analysis.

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