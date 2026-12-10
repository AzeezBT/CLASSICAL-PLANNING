# ExpNo:10 Implementation of Classical Planning Algorithm


<h3>Name: Shaik Azeez Ahamad                     </h3>
<h3>Register Number: 212223110046               </h3>
<h3>Date: 10 December 2026               </h3>

<H3>Aim:</H3>
<p>
    To Implement Classical Planning Algorithm
</p>

# Algorithm or Steps Involved:
<ol>
  <li>Define the initial state</li>
  <li>Define the goal state</li>
  <li>Define the actions</li>
  <li>Find a <b>plan</b> to reach the goal state</li>
  <li>Print the plan</li>
</ol>

# Program
```

def find_plan(initial, goal, actions):
    queue = [(initial, [])]
    visited = []

    while queue:
        state, plan = queue.pop(0)

        if all(state.get(k) == v for k, v in goal.items()):
            return plan

        key = tuple(sorted(state.items()))

        if key not in visited:
            visited.append(key)

            for name, action in actions.items():
                if all(state.get(k) == v for k, v in action['precondition'].items()):
                    new_state = state.copy()
                    new_state.update(action['effect'])
                    queue.append((new_state, plan + [name]))

    return None


# Example 1
initial = {'A':'Table', 'B':'Table'}
goal = {'A':'B', 'B':'Table'}

actions = {
    'move_A_to_B': {
        'precondition': {'A':'Table', 'B':'Table'},
        'effect': {'A':'B'}
    }
}

print("Example 1:", find_plan(initial, goal, actions))


# Example 2
initial = {'A':'Table', 'B':'Table', 'C':'Table'}
goal = {'A':'B', 'B':'C', 'C':'Table'}

actions = {
    'move_A_to_B': {
        'precondition': {'A':'Table', 'B':'Table'},
        'effect': {'A':'B'}
    },
    'move_B_to_C': {
        'precondition': {'A':'B', 'B':'Table', 'C':'Table'},
        'effect': {'B':'C'}
    }
}

print("Example 2:", find_plan(initial, goal, actions))


# Example 3
initial = {'A':'Table', 'B':'Table'}
goal = {'A':'Table', 'B':'Table'}

print("Example 3:", find_plan(initial, goal, {}))

```
# Output:


<img width="627" height="377" alt="image" src="https://github.com/user-attachments/assets/ef0653aa-5764-40d9-9e86-02de5c30ad9c" />


# Result:
Hence, Implementation of Classical Planning Algorithm has been executed successfully
