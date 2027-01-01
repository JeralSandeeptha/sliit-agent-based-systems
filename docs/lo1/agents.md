# Intelligent Agents

## What is an Agent?

An AI Agent is `an autonomous software system that can perceive its environment, make plans, and execute multi-step actions to achieve a specific goal`

Unlike a standard chatbot that only replies with text, an AI agent takes real-world actions like running code, calling software application programming interfaces (APIs), or browsing the web. [1] (https://www.youtube.com/shorts/EtfauX_axA4), [2] (https://www.youtube.com/watch?v=ZvDkJsKE80k&t=13)

<br/>

![Image](../../images/a-01.png)
![Image](../../images/a-02.png)

<br/>

## Agent Types

#### Simple Reflex Agent

![Image](../../images/a-03.png)
![Image](../../images/i-06.png)
```python
class SimpleReflexAgent:
    def __init__(self, name):
        self.name = name

    def percept(self, environment):
        # Get the current state of the environment
        return environment.get_state()

    def act(self, percept):
        # Define the agent's behavior based on the percept
        if percept == "dirty":
            return "clean"
        elif percept == "clean":
            return "move"
        else:
            return "idle"

# Test agent
agent = SimpleReflexAgent("Simple Agent")
print(agent)
print(agent.name)
agent.act(agent.percept("dirty"))  # Output: clean
```

<br/>

#### Modal Based Agent

![Image](../../images/a-04.png)
![Image](../../images/i-07.png)
```python
class ModelBasedAgent:
    def __init__(self):
        self.state = {
            'cleaned_areas': [],
            'current_location': (0, 0),
            'stuck_count': 0
        }

    def act(self, percept):
        if percept == 'wall' and self.state['stuck_count'] > 3:
            return 'backtrack'
        elif percept == 'dirt':
            return 'clean'
        else:
            return 'move_forward'

# Agent usage example
ma = ModelBasedAgent()
print(ma.act('dirt'))  # Output: clean
print(ma.act('wall'))  # Output: move_forward
```

<br/>

#### Goal Based Agent

![Image](../../images/a-05.png)
![Image](../../images/i-08.png)
```python
class GoalBasedAgent:
    def __init__(self, goal):
        self.goal = goal

    def heuristic(self, current, goal):
        return abs(current[0] - goal[0]) + abs(current[1] - goal[1])

    def a_star_search(self, start, goal):
        open_list = [(start, 0)]
        closed_list = []

        while open_list:
            current = min(open_list, key=lambda x: x[1])

            if current[0] == goal:
                return "Path found!"
```

<br/>

#### Utility Based Agent

![Image](../../images/a-06.png)
![Image](../../images/i-09.png)

```python
class UtilityBasedAgent:
    def utility_function(self, expected_return, risk):
        # Higher return = better, Higher risk = worse
        return expected_return - (0.5 * risk)

    def decide(self, options):
        utilities = []
        for option in options:
            utility = self.utility_function(
                option['return'],
                option['risk']
            )
            utilities.append((option, utility))

        return max(utilities, key=lambda x: x[1])[0]
```

<br/>

![Image](../../images/a-07.png)

<br/>

#### Learning Based Agent

![Image](../../images/a-08.png)
![Image](../../images/a-09.png)
![Image](../../images/a-10.png)
![Image](../../images/a-11.png)
![Image](../../images/a-11.png)

![Image](../../images/i-09.png)

```python
class QLearningAgent:
    def __init__(self, learning_rate=0.1, discount=0.9):
        self.q_table = {}
        self.lr = learning_rate
        self.gamma = discount

    def update(self, state, action, reward, next_state):
        old_q = self.q_table.get((state, action), 0)
        next_max = max([self.q_table.get((next_state, a), 0)
                    for a in self.actions])

        # Q-Learning formula
        new_q = old_q + self.lr * (reward + self.gamma * next_max - old_q)
        self.q_table[(state, action)] = new_q
```

<br/>

## Exploration & Exploitation

![Image](../../images/a-12.png)
![Image](../../images/a-13.png)
![Image](../../images/a-14.png)

<br/>

## Agent Representation

![Image](../../images/a-15.png)
![Image](../../images/a-16.png)
![Image](../../images/a-17.png)

<br/>

![Image](../../images/a-18.png)

<br/>

![Image](../../images/a-19.png)

<br/>

## Logical Agents

[View Logical Agent Doc](./logical-agents.md)
