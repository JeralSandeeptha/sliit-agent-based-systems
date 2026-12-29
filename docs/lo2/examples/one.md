# Smart Office Access Control System

Imagine a company wants to control who can enter its office.

The rules are:
1. An employee can enter the office.
2. An employee must have an active access card.
3. If both conditions are satisfied, allow entry.

We will represent the exact same scenario using Propositional Logic, First-Order Logic (FOL), and PyDatalog.

<br/>

#### Propositional Logic
Propositional logic works with statements that are either True or False.

Define the propositions:
Symbol	Meaning
P	Person is an employee
Q	Person has an active access card
R	Allow office entry
Create the rule:
\[
(P \land Q) \rightarrow R
\]

Meaning:

If the person is an employee AND has an active access card, allow entry.

Evaluate it:

Let's say John arrives at the office.
- P = True (John is an employee)
- Q = True (John has an active card)
Therefore:
\[
(True \land True) \rightarrow R
\]

\[
R = True
\]

<br/>

#### First-Order Logic (FOL)

Now let's make the same system smarter.

In propositional logic, we created individual statements about John.

But what if 1,000 employees need to use the system?

FOL allows us to represent general rules about objects and relationships.

Define predicates:
- Employee(x) – x is an employee.
- HasActiveCard(x) – x has an active card.
- CanEnter(x) – x can enter the office.
Create the rule:
\[
\forall x,\ (Employee(x) \land HasActiveCard(x))
\rightarrow CanEnter(x)
\]

Here:
- \(\forall\) means FOR ALL.
- \(x\) represents any person.
Define facts:
\[
Employee(John)
\]

\[
HasActiveCard(John)
\]

Inference:

From the general rule and John's facts, we can conclude:
\[
CanEnter(John)
\]

John can enter
Now suppose Sarah is also an employee but doesn't have an active card.
\[
Employee(Sarah)
\]

\[
\neg HasActiveCard(Sarah)
\]

The rule cannot conclude that Sarah can enter.

Real-world application: Knowledge representation, expert systems, semantic reasoning and automated theorem proving.

<br/>

#### PyDatalog

Now let's implement the same reasoning using Python.

PyDatalog lets us define facts and logical rules, then query the knowledge base to derive conclusions.

```bash
pip install pyDatalog
```

<br/>

```python

from pyDatalog import pyDatalog

# Define logical predicates
pyDatalog.create_terms(
    'employee, active_card, can_enter, X'
)

# Facts
+ employee('John')
+ employee('Sarah')

+ active_card('John')

# Rule
can_enter(X) <= employee(X) & active_card(X)

# Query
print(can_enter(X))
```

```bash
X
---
John
```
