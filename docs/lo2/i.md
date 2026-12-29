# Inference

## Inference in Propositional

**Propositional logic** deals with whole, indivisible declarative statements (propositions) that are either true or false, linked together by operators like **AND** **(\(\land \))**, **OR (\(\lor \))**, **NOT (\(\neg \))**, and **Implication (→)**.

**How it works**: Inference in propositional logic applies standard rules of derivation to move from premises to a valid conclusion without breaking truth values.

**Scope**: It has a local/atomic scope; it cannot look inside a statement to examine individual objects, properties, or internal relationships.

<br/>

- **Modus Ponens**: If P → Q is true and P is true, then Q is true.
	- **Example**: If it rains, the grass gets wet (P → Q). It is raining (P). Therefore, the grass is wet (Q).
- **Modus Tollens**: If P → Q is true and \(\neg Q\) is true, then \(\neg P\) is true.
- **Hypothetical Syllogism**: From P → Q and Q → R, you can infer P → R.
- **Disjunctive Syllogism**: From \(P \vee Q\) and \(\neg P\), you can infer Q.

<br/>

## Inference in First Order Logics

**First-Order Logic (also called predicate logic)** extends propositional logic by adding **objects**, **properties**, **relations, predicates**, and **quantifiers (Universal ∀ and Existential ∃)**.

**How it works**: Inference in FOL incorporates all propositional rules plus specialized rules to handle variables, constants, and quantifiers.

**Scope**: It has a global scope allowing complex reasoning about structured objects and how they interact in a domain.

<br/>

- **Universal Instantiation**: If a statement holds for all objects (∀ x P(x)), you can infer it for a specific object (P(c)).
	- **Example**: From "All humans are mortal" (∀ x: Human(x) → Mortal(x)), you can infer "Socrates is mortal" given Human(Socrates).
- **Universal Generalization**: If you prove a property for an arbitrary element c, you can generalize it to all elements (∀ x P(x)).
- **Existential Instantiation & Introduction**: Rules that allow you to substitute or introduce witnesses for "there exists" (∃) statements.
- **Unification and Substitution**: Core algorithmic steps where variables are matched and replaced with constants or other terms to make different expressions look identical.

<br/>

## Key Differences

<br/>

| Feature | Propositional Logic Inference | First-Order Logic (FOL) Inference |
| :--- | :--- | :--- |
| **Basic Unit** | Whole propositions (P, Q) | Predicates, terms, and variables (P(x), Cat(y)) |
| **Quantifiers** | None | Uses ∀ (for all) and ∃ (there exists) |
| **Expressiveness** | Limited to flat truth values | High; can model objects, relations, and rules |
| **Core Mechanisms** | Truth tables, Modus Ponens, Resolution | Unification, substitution, and instantiation |

<br/>

## How works in Real World Examples

Let's use one small real-world scenario: A Smart Office Access Control System.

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
