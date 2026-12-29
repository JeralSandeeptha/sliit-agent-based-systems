# Smart Library Access System

A library wants to build a system that determines whether a person can borrow a book.

Business rules:
1. A person must be a registered library member.
2. A person must have no overdue books.
3. If both conditions are satisfied, the person can borrow a book.

Available facts:
- John is a registered member.
- John has no overdue books.
- Sarah is a registered member.
- Sarah has overdue books.
- David is not a registered member.
- David has no overdue books.

<br/>

#### Proposistional Logic

Define:
- P = Person is a registered library member.
- Q = Person has no overdue books.
- R = Person can borrow a book.
Logical rule:
\[
\boxed{(P \land Q) \rightarrow R}
\]

Meaning: If a person is a registered member AND has no overdue books, THEN the person can borrow a book.

<br/>

#### FOL

Define predicates:
- RegisteredMember(X) – X is a registered library member.
- NoOverdueBooks(X) – X has no overdue books.
- CanBorrow(X) – X can borrow a book.
FOL rule:
\[
\boxed{\forall x,\ (RegisteredMember(x) \land NoOverdueBooks(x)) \rightarrow CanBorrow(x)}
\]

Facts:
\[
RegisteredMember(John)
\]

\[
NoOverdueBooks(John)
\]

\[
RegisteredMember(Sarah)
\]

\[
\neg NoOverdueBooks(Sarah)
\]

\[
\neg RegisteredMember(David)
\]

\[
NoOverdueBooks(David)
\]

<br>

#### 

```python

from pyDatalog import pyDatalog

# 1. Define predicates
pyDatalog.create_terms(
    'registered_member, has_overdue_books, can_borrow, X'
)

# 2. Define facts

# John
+ registered_member('John')
+ ~has_overdue_books('John')

# Sarah
+ registered_member('Sarah')
+ has_overdue_books('Sarah')

# David
+ ~registered_member('David')
+ ~has_overdue_books('David')

# 3. Define inference rule
can_borrow(X) <= registered_member(X) & ~has_overdue_books(X)

# 4. Query the inference engine
print("People who can borrow books:")
print(can_borrow(X))
```
