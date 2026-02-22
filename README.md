# ✿ Simplex Algorithm Tool

An interactive, step-by-step visualiser for the **Simplex Method** - supporting canonical form conversion, pivot operations, slack/surplus/artificial variables, and mixed constraint types (≤, ≥, =).

## Themes

The tool comes with two themes, switchable via the toggle in the top-right corner.

### 🌸 I'm Just a Girl (Pink Mode)

A soft blush and rose aesthetic with floral accents.

![Pink Theme - Input Panel](pinkthm1.png)
![Pink Theme - Steps Output](pinkthm2.png)

### 🪻 Dark Mode

A sleek dark interface with green and blue accents.

![Dark Theme - Input Panel](darkthm1.png)
![Dark Theme - Steps Output](darkthm2.png)

---

## How to Use

### 1. Open the file

Open `simplex.html` in any modern web browser (Chrome, Firefox, Safari, Edge). No installation or internet connection required.

---

### 2. Set up your problem

**Objective type** - choose **Maximize** or **Minimize** from the dropdown.

**Number of variables (n)** - how many decision variables your problem has (e.g. x₁, x₂, x₃).

**Number of constraints (m)** - how many constraint rows your problem has.

Click **↻ Rebuild Inputs** after changing n or m to regenerate the input grid.

---

### 3. Enter your coefficients

**Objective row** - enter the coefficient for each variable in the objective function.

> Example: for `max 5x₁ + 4x₂`, enter `5` and `4`.

**Constraint rows** - for each constraint, enter:
- The coefficient for each variable (the A matrix)
- The **inequality sign** (≤, ≥, or =) using the dropdown in each row
- The **right-hand side** value (b) in the blue-tinted box on the right

> Example: for `6x₁ + 4x₂ ≤ 24`, enter `6`, `4`, choose `≤`, and enter `24`.

---

### 4. Use an example (optional)

Click one of the **example buttons** to auto-populate a pre-built problem:

| Button | Problem |
|---|---|
| `3var/2con` | 3 variables, 2 constraints - good starter |
| `2var/3con` | Classic 2-variable LP with optimal z = 21 |
| `doc example` | Matches the two-phase lecture example |

---

### 5. Run the algorithm

Click the **▶ Run Simplex** button.

The right panel will display every step of the algorithm, including:

- The full **tableau** at each iteration, colour-coded by type
- The current **basis** (B = {x₁, s₂, ...})
- Which variable **enters** and which **leaves** at each pivot
- The current **BFS** (basic feasible solution) and objective value z

---

### 6. Read the results

The final step will show one of the following status badges:

| Badge | Meaning |
|---|---|
| ● Optimal | A solution was found. The optimal value and variable assignments are shown in the result box below the tableau. |
| ∞ Unbounded | The objective can grow without bound - the problem has no finite optimum. |
| ✗ Infeasible | No feasible solution exists (artificials remain in basis). |

---

## Variable naming

| Symbol | Meaning |
|---|---|
| x₁, x₂, ... | Original decision variables |
| s₁, s₂, ... | Slack or surplus variables (added automatically) |
| a₁, a₂, ... | Artificial variables (added for ≥ and = constraints, shown in orange) |

---

## Constraint types

| Sign | What gets added | Used for |
|---|---|---|
| ≤ | Slack variable (+1) | Standard resource constraints |
| ≥ | Surplus variable (−1) + Artificial variable | Minimum requirement constraints |
| = | Artificial variable only | Exact equality constraints |

Artificial variables are handled via the **Big-M method** - they receive a large penalty in the objective to ensure they leave the basis if a feasible solution exists.

---

## Tips

- If your RHS value (b) is negative, the row is automatically flipped and the inequality sign is reversed before solving.
- The **pivot element** is highlighted in red-orange in the tableau so you can follow the algebra by hand.
- Positive entries are shown in green, negative in red/pink, making the ratio test easy to trace visually.
- You can run multiple problems in one session - just update the inputs and click Run again.
