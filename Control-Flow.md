# SystemVerilog Control Flow
---

## 1. Overview
Control flow constructs are the "decision-makers" of a SystemVerilog design. They determine which blocks of code execute based on logical conditions. In hardware, these constructs map to combinatorial logic elements like Multiplexers and Priority Encoders, while in verification, they guide the stimulus and checking paths.

## Table of Contents
*   [Chapter 1: Basic Conditional Logic](#chapter-1)
    *   [1.1 The if Statement](#ch1-if)
    *   [1.2 The if-else Construct](#ch1-else)
    *   [1.3 The if-else Ladder](#ch1-ladder)
*   [Chapter 2: Advanced Procedural Controls](#chapter-2)
    *   [2.1 unique if](#ch2-unique)
    *   [2.2 unique0 if](#ch2-unique0)
    *   [2.3 priority if](#ch2-priority)
*   [Chapter 3: Best Practices & Pitfalls](#chapter-3)
    *   [3.1 Latch Prevention](#ch3-latches)
    *   [3.2 Synthesis vs Simulation Mismatches](#ch3-mismatch)
*   [Chapter 4: Interview Preparation](#chapter-4)
    *   [4.1 Fundamental Questions](#ch4-fund)
    *   [4.2 Advanced Scenarios](#ch4-adv)

---

## <a name="chapter-1"></a>Chapter 1: Basic Conditional Logic

### <a name="ch1-if"></a>1.1 The if Statement

> **Definition:**  
> The `if` statement is the most fundamental conditional construct in SystemVerilog. It evaluates a single boolean expression and executes the associated procedural block ONLY if the result is true (non-zero). If the expression results in `0`, `X`, or `Z`, the block is skipped.

#### Detailed Explanation

**Logic Propagation and "X" Behavior**

In simulation, `if` statements are "pessimistic" regarding unknown states. If the condition evaluates to `X` (unknown) or `Z` (high impedance), SystemVerilog treats it as **False**. This is a major difference from the ternary operator (`? :`), which performs a bit-wise merge. Designers must be cautious: if a control signal is uninitialized (`X`), an `if` block will not execute, potentially hiding an initialization bug.

**Hardware Synthesis: The Latch Risk**

One of the most dangerous pitfalls for beginners is the "Incomplete Specification" problem. If you use an `if` statement inside an `always_comb` block without an accompanying `else` or a default assignment, the synthesis tool must "remember" the previous value when the condition is false. This results in the creation of an **Unintentional Latch**. Latches are generally discouraged in synchronous FPGA/ASIC designs as they make timing analysis extremely difficult and can lead to race conditions.

**Verification Context: Coverage and Assertions**

From a verification perspective, every `if` statement represents a **branch**. To achieve 100% functional coverage, testbenches must ensure that both the "True" and "False" paths are exercised. Verification engineers often use `covergroup` constructs with `cross` coverage to ensure that the condition logic is tested against a variety of data patterns. If an `if` condition is complex, it is best practice to move the expression into a `let` or `wire` for better visibility in waveform viewers.

#### Visual: The Decision Flow (Vibrant Scheme)

```mermaid
graph TD
    IN["Evaluate Condition"]
    RES{"Condition is True?"}
    EXEC["Execute Block"]
    SKIP["Skip Block / Continue"]
    
    IN --> RES
    RES -- Yes (1) --> EXEC
    RES -- No (0, X, Z) --> SKIP
    
    style EXEC fill:#81C784,stroke:#2E7D32,stroke-width:3px,color:#000
    style RES fill:#FFD54F,stroke:#F57F17,stroke-width:3px,color:#000
    style SKIP fill:#E57373,stroke:#C62828,stroke-width:3px,color:#000
    style IN fill:#64B5F6,stroke:#1565C0,stroke-width:2px,color:#000
```

#### Example: Basic If Logic

```systemverilog
module if_demo;
    logic enable = 1;
    logic [3:0] data = 4'hA;
    
    always_comb begin
        if (enable) 
            $display("Enable is HIGH, data is: %h", data);
    end
    
    initial begin
        // Case 1: True
        enable = 1;
        #1;
        
        // Case 2: Unknown (skips)
        enable = 1'bx;
        #1;
    end
endmodule
```

---

### <a name="ch1-else"></a>1.2 The if-else Construct

> **Definition:**  
> The `if-else` construct provides an alternative execution path. If the condition is true, the first block executes; otherwise, the second (`else`) block executes. This ensures that the procedural assignment is always defined for any logical outcome.

#### Detailed Explanation

**The 2:1 Multiplexer Mapping**

The `if-else` construct is the software-level description of a physical **2-to-1 Multiplexer**. The condition serves as the "Select" line, while the two blocks provide the data inputs for `1` and `0`. Because every possible state of the select line is handled (either the `if` or the `else` must win), this construct is the primary way to write **latch-free** combinatorial logic in RTL.

**Design Pattern: Data Selection vs. Operation**

In high-speed designs, `if-else` should be used primarily for **Data Selection**. Using it for complex operations (like putting a large multiplier inside an `if` and another inside an `else`) can result in massive hardware area and slow timing. A better pattern is to perform the operations first and then use the `if-else` to select the result. This keeps the combinatorial path shorter and more predictable.

**Gate-Level Representation**

When synthesized, an `if-else` is converted into SOP (Sum of Products) logic. For a single bit, the logic is typically `(SEL & A) | (~SEL & B)`. Understanding this low-level boolean representation helps designers visualize why deep nesting of `if-else` statements leads to an exponential increase in gate count and wire congestion.

#### Visual: Hardware MUX Mapping (Vibrant Scheme)

```mermaid
graph LR
    subgraph "Hardware Realization"
    A["'if' Path Data"] -- "sel=1" --> MUX["( ) 2:1 MUX"]
    B["'else' Path Data"] -- "sel=0" --> MUX
    SEL["Condition Bit"] -- "Select" --> MUX
    MUX --> OUT["Output Pin"]
    end
    
    style MUX fill:#BA68C8,stroke:#6A1B9A,stroke-width:4px,color:#fff
    style OUT fill:#81C784,stroke:#2E7D32,stroke-width:3px,color:#000
    style SEL fill:#FFD54F,stroke:#F57F17,stroke-width:2px,color:#000
    style A fill:#B3E5FC,stroke:#0288D1,color:#000
    style B fill:#B3E5FC,stroke:#0288D1,color:#000
```

#### Example: MUX using if-else

```systemverilog
module mux_demo;
    logic sel, a, b, out;
    
    always_comb begin
        if (sel)
            out = a;
        else
            out = b; // Guaranteed definition prevents latches
    end
endmodule
```

---

### <a name="ch1-ladder"></a>1.3 The if-else Ladder

> **Definition:**  
> An `if-else` ladder (or "chain") is a sequence of multiple `else if` conditions followed by an optional final `else`. Each condition is evaluated sequentially until one is found to be true.

**The Priority Constraint: Timing Bottlenecks**

The priority encoded logic generated by an `if-else` ladder is inherently slow. The first condition's logic output becomes an enable for the second, the second for the third, and so on. This creates a "long combinational path." In modern multi-GHz designs, these paths are the most common source of **Setup Time violations**. To hit timing closure, designers often replace shallow ladders with parallel logic or use pipeline registers to break the path.

#### Visual: The Priority Chain (Vibrant Scheme)

```mermaid
graph TD
    C1{"Cond 1?"}
    C2{"Cond 2?"}
    C3{"Cond 3?"}
    B1["Block 1 (Highest Priority)"]
    B2["Block 2"]
    B3["Block 3"]
    DF["Default Else"]
    
    C1 -- Yes --> B1
    C1 -- No --> C2
    C2 -- Yes --> B2
    C2 -- No --> C3
    C3 -- Yes --> B3
    C3 -- No --> DF
    
    style B1 fill:#81C784,stroke:#2E7D32,stroke-width:3px,color:#000
    style B2 fill:#C8E6C9,stroke:#388E3C,color:#000
    style B3 fill:#E8F5E9,stroke:#66BB6A,color:#000
    style DF fill:#B3E5FC,stroke:#0288D1,stroke-width:2px,color:#000
    style C1 fill:#FFD54F,stroke:#F57F17,color:#000
    style C2 fill:#FFD54F,stroke:#F57F17,color:#000
    style C3 fill:#FFD54F,stroke:#F57F17,color:#000
```

#### Example: Priority Interrupt Controller

```systemverilog
module priority_demo;
    logic int_0, int_1, int_2; // Interrupt signals
    logic [1:0] active_id;
    
    always_comb begin
        if (int_0)      active_id = 2'd0; // Highest Priority
        else if (int_1) active_id = 2'd1;
        else if (int_2) active_id = 2'd2;
        else            active_id = 2'd3; // Default (None)
    end
endmodule
```
---

## <a name="chapter-2"></a>Chapter 2: Advanced Procedural Controls

### <a name="ch2-unique"></a>2.1 unique if

> **Definition:**  
> The `unique if` construct is a simulator and synthesizer directive that enforces two rules: 
> 1. Only one condition must be true at any given time (**uniqueness**).
> 2. At least one condition must be true (**exhaustiveness**).
> If either rule is violated, the simulator issues a run-time warning.

#### Detailed Explanation

**Optimization: Parallel Hardware**

In hardware synthesis, `unique if` is a powerful optimization hint. It tells the synthesis tool that all conditions are mutually exclusive (overlapping conditions are impossible). This allows the synthesizer to generate **Parallel Logic** (like a decoder) rather than a serial priority ladder. Parallel logic is faster and has a smaller propagation delay, making it ideal for high-speed multiplexing where the designer knows the conditions are orthogonal.

**Violation Reporting**

The "unique" modifier is not just for synthesis; it is a debugging tool. If two conditions become true simultaneously during simulation, the simulator will immediately flag a warning. This helps catch logical errors in complex control paths where the designer assumed conditions were mutually exclusive but failed to account for a corner case. 

**The Latch Trap: Exhaustiveness**

Because `unique if` implies that one condition *must* be true, it also warns if *no* condition is true. If you have an `if...else if...` chain without a final `else`, and none of the conditions are met, a violation is reported. This forces the designer to be explicit about all possible outcomes, which is a best practice for avoiding unintentional latches in combinatorial logic and for making the intent clear to peer reviewers and formal verification tools.

**Verification Value: Formal Compatibility**

`unique` and `priority` are and "SystemVerilog Assertions" (SVA) lite. Many formal verification tools (like JasperGold or Questa Formal) treat these keywords as baked-in assumptions. Using them correctly can reduce the number of reachability properties you need to write manually. If a formal tool proves that two branches of a `unique if` *can* actually be true at the same time, it will flag a counter-example, saving you from a silicon-bug.

#### Visual: Parallel Logic Optimization (Vibrant Scheme)

```mermaid
graph LR
    subgraph "Standard Ladder (Serial)"
    C1_S{"C1"} -- N --> C2_S{"C2"} -- N --> C3_S{"C3"}
    end
    
    subgraph "Unique If (Vibrant Parallel)"
    DEC["Parallel Decoder Tree"]
    C1_P["C1"] --> DEC
    C2_P["C2"] --> DEC
    C3_P["C3"] --> DEC
    DEC --> OUT["Vibrant Output"]
    end
    
    style DEC fill:#81C784,stroke:#2E7D32,stroke-width:4px,color:#000
    style C1_S fill:#FF8A65,stroke:#D84315,color:#000
    style C2_S fill:#FF8A65,stroke:#D84315,color:#000
    style C3_S fill:#FF8A65,stroke:#D84315,color:#000
    style C1_P fill:#4FC3F7,stroke:#0277BD,color:#000
    style C2_P fill:#4FC3F7,stroke:#0277BD,color:#000
    style C3_P fill:#4FC3F7,stroke:#0277BD,color:#000
    style OUT fill:#AED581,stroke:#558B2F,stroke-width:3px,color:#000
```

#### Example: Unique Decoder Logic

```systemverilog
module unique_demo (input [1:0] sel, output logic [3:0] out);
    always_comb begin
        unique if (sel == 2'b00) out = 4'h1;
        else if   (sel == 2'b01) out = 4'h2;
        else if   (sel == 2'b10) out = 4'h4;
        else if   (sel == 2'b11) out = 4'h8;
        // No final else needed if sel is exhaustive
        // Violation reported if sel contains X/Z
    end
endmodule
```

---

### <a name="ch2-unique0"></a>2.1 unique0 if

> **Definition:**  
> `unique0 if` is a variant of `unique if`. It enforces the **uniqueness** rule (only one condition can be true) but removes the **exhaustiveness** requirement. It is perfectly legal for *zero* conditions to be true.

#### Detailed Explanation

**When to use unique0?**

Use `unique0` when you are designing a system where multiple events *cannot* happen at once, but it is valid for *nothing* to happen. For example, in a request-grant arbiter, several clients may request the bus, but they are physically prevented from doing so at the same time. However, there will be many cycles where no client is requesting the bus. `unique0` allows this "idle" state without triggering a simulation warning.

**Synthesis Behavior**

Like `unique`, synthesis tools treat `unique0` as a hint that conditions do not overlap, enabling parallel hardware generation. However, because it is not exhaustive, the synthesizer will usually treat the "nothing true" case as a "don't care" or preserve the previous state (leading to a latch if not careful). It is generally safer to use `unique0` in clocked logic where a latch is not a concern, or to provide a default value outside the `if` block.

#### Checklist: unique vs unique0

| Feature | `unique` | `unique0` |
|:---|:---:|:---:|
| Multiple conditions true? | **Warning** | **Warning** |
| Zero conditions true? | **Warning** | **No Warning** |
| Target Hardware | Parallel Decoder | Parallel Decoder |

---

### <a name="ch2-priority"></a>2.3 priority if

> **Definition:**  
> The `priority if` construct enforces evaluates conditions in order and requires that **at least one** condition must be true. It acknowledges priority while providing a safety check for exhaustiveness.

#### Detailed Explanation

**Enforced Synthesis Order**

While `unique` encourages parallel logic, `priority` tells the synthesis tool that the **order matters**. However, it also tells the tool that the conditions are exhaustive. This is typically used to implement priority encoders where the designer wants to be absolutely sure that the "no condition met" case is treated as an error (simulation warning).

**Difference from Standard if-else**

A standard `if-else if` ladder also implies priority, but it doesn't give the synthesizer any specific optimization hints, nor does it provide run-time checking. Adding the `priority` keyword adds a layer of formal verification to your procedural code: if you reach the end of the chain and nothing was true, your assumption about the logic was wrong, and the tool alerts you.

**Best Practice for Latches**

Like `unique`, `priority if` is an excellent tool for "Latch Prevention." It forces the designer to account for all possible combinations of input signals. By using `priority if`, you are effectively stating: "One of these *must* happen, and if not, my design is in an invalid state." This level of strictness is highly valued in safety-critical domains (Automotive, Aerospace) where unhandled logic states can lead to catastrophic hardware failure.

#### Visual: The Priority Constraint (Vibrant Scheme)

```mermaid
graph TD
    IN["Evaluate Conditions (In Order)"]
    FOUND{"Any True?"}
    WARN["Run-time Violation Alert"]
    EXEC["Execute Highest Priority True"]
    
    IN --> FOUND
    FOUND -- No --> WARN
    FOUND -- Yes --> EXEC
    
    style WARN fill:#EF5350,stroke:#B71C1C,stroke-width:4px,color:#fff
    style EXEC fill:#66BB6A,stroke:#1B5E20,stroke-width:3px,color:#000
    style IN fill:#4FC3F7,stroke:#01579B,stroke-width:2px,color:#000
    style FOUND fill:#FFCA28,stroke:#FF8F00,stroke-width:3px,color:#000
```

#### Example: Priority Encoder with Check

```systemverilog
module priority_if_demo (input [2:0] req, output logic [1:0] grant);
    always_comb begin
        priority if (req[0]) grant = 2'd0;
        else if     (req[1]) grant = 2'd1;
        else if     (req[2]) grant = 2'd2;
        // Warning if req == 3'b000
    end
endmodule
```

---

## <a name="chapter-3"></a>Chapter 3: Best Practices & Pitfalls

### <a name="ch3-latches"></a>3.1 Latch Prevention

> **Key Rule:** Combinatorial logic must have a defined output for **every** possible input combination.

**How Latches Occur**
In SystemVerilog, a latch is inferred whenever the procedural code fails to assign a value to a signal in at least one execution path of a combinatorial block (`always_comb`). If the path is missing, the hardware must "hold" the state, necessitating a level-sensitive latch.

**The Solution: Default Assignments**
The most robust way to prevent latches is to use a **Default Assignment** at the very beginning of the `always_comb` block. By setting the signal to a safe value (like 0) before any `if` statements, you ensure that even if no condition is met, the signal has a known state.

```systemverilog
always_comb begin
    data_out = 0; // Default assignment prevents latches
    if (enable) 
        data_out = data_in;
end
```

### <a name="ch3-mismatch"></a>3.2 Synthesis vs Simulation Mismatches

**The "Else" Trap**
In simulation, an `if` statement evaluates `X` as false. If you have an `if-else`, the `else` block will execute. If your synthesis tool treats the `X` condition as a "don't care" (to save gates), the actual hardware might behave differently than your simulation results. 

**Guideline: Assertion-Based Guarding**
Use assertions (`assert`) to ensure that control signals like `enable` or `select` never reach an `X` or `Z` state during simulation. This keeps your verification model aligned with the physical reality of the silicon where signals are always 0 or 1.

**Performance Consideration: Combinatorial Loops**
Avoid feedback paths within your `if` statements (e.g., `if (a) b = b + 1` in an `always_comb`). This creates a **Combinatorial Loop**, which will cause your simulator to hang in an infinite loop and makes the design physically impossible to synthesize correctly. Always use a clock (`always_ff`) for any logic that requires state updates.

---

## <a name="chapter-4"></a>Chapter 4: Interview Preparation

### <a name="ch4-fund"></a>4.1 Fundamental Questions

**Q1: What is the primary difference between `if` and `if-else` in combinatorial logic?**
**A:** A lone `if` without a default assignment will infer a latch because the output is undefined when the condition is false. An `if-else` ensures the output is always defined, resulting in combinatorial logic (a MUX).

**Q2: How does SystemVerilog treat the 'X' state in an `if` condition?**
**A:** It treats it as **False**. The block inside the `if` is skipped.

**Q3: What is the hardware mapping of an `if-else` ladder?**
**A:** It maps to a **Priority Encoder** or a serial chain of multiplexers.

**Q4: When should you use a `case` statement instead of an `if-else` ladder?**
**A:** When you have many mutually exclusive conditions. A `case` statement is more readable and often allows the synthesis tool to create more efficient, parallel logic.

**Q5: What does the `unique` keyword do to an `if` statement?**
**A:** It tells the tool that only one condition can be true and at least one must be true. It enables parallel hardware optimization and provides run-time warnings for violations.

**Q6: What is the difference between `unique` and `unique0`?**
**A:** Both check for uniqueness (only one true), but `unique0` allows for the case where *no* condition is true without issuing a warning.

**Q7: Can you use `unique if` in sequential (`always_ff`) logic?**
**A:** Yes. While the synthesis optimization (parallel logic) is less critical for registered paths, the simulation-time uniqueness checking is still very valuable for catching logic bugs.

**Q8: What is "Incomplete Specification" in the context of Control Flow?**
**A:** It refers to failing to define an output for all possible input states, which leads to unwanted latch inference in synthesis.

**Q9: Does an `if` statement support multi-bit conditions?**
**A:** Yes. Any non-zero value is treated as True. `if (bus)` is equivalent to `if (bus != 0)`.

**Q10: Explain why the order of conditions in an `if-else` ladder matters.**
**A:** Because the ladder is evaluated sequentially. The first condition that is True "wins," even if later conditions are also True.

### <a name="ch4-adv"></a>4.2 Advanced Scenarios

**Q11: How do you implement a priority encoder using `if-else`?**
**A:** Place the highest priority signal in the first `if` statement and the subsequent priorities in the `else if` branches.

**Q12: Is `unique if` synthesizable?**
**A:** Yes. It is treated as an optimization hint to the synthesizer to generate non-priority (parallel) logic.

**Q13: What happens if two conditions are true in a `priority if` block?**
**A:** The first condition in the code order is executed, and **no warning** is issued (unlike `unique if`), because `priority` only checks for exhaustiveness, not uniqueness.

**Q14: Why is a "balanced tree" of logic preferred over a serial chain?**
**A:** A balanced tree has a propagation delay proportional to `log2(N)`, whereas a serial chain is proportional to `N`. Trees are much faster for large numbers of inputs.

**Q15: How can a synthesis tool tell if an `if` statement should be a latch or a MUX?**
**A:** It checks for "full sensitivity" and "complete assignment." If every possible execution path through the block assigns a value to the signal, it's a MUX. If any path is "missing," it's a latch.

**Q16: Can an `if` condition contain a function call?**
**A:** Yes, provided the function is non-void and returns a value that can be evaluated as a boolean.

**Q17: Describe a scenario where `unique0 if` is better than `unique if`.**
**A:** A request-grant system where it's valid for no request to be active (idle cycle), but it's physically impossible for two requests to be active at once.

**Q18: How does "Short-circuit evaluation" affect `if` conditions?**
**A:** In a condition like `if (A && B())`, if `A` is false, the function `B()` is never called.

**Q19: What is the benefit of `priority if` in verification?**
**A:** It catches cases where the designer assumed at least one signal would always be active, flagging a warning if the "idle" state is reached unexpectedly.

**Q20: Does SystemVerilog allow `begin...end` blocks inside an `if`?**
**A:** Yes, they are required if the `if` or `else` branch contains more than one procedural statement.

### <a name="ch4-code"></a>4.3 Coding Challenges

**Challenge 1: The "X-Merge" Puzzle**
Given the following code, what is the value of `out` when `sel = 1'bx`, `a = 4'b1100`, and `b = 4'b1010`?
```systemverilog
assign out = sel ? a : b;
```
**Answer:** `4'b1xx0`. Bits 3 and 0 match in both inputs (1 and 0 respectively), so they are preserved. Bits 1 and 2 differ, so they result in `X`.

**Challenge 2: The Priority Trap**
What is the value of `y` in the following combinatorial block when `a=1` and `b=1`?
```systemverilog
always_comb begin
    y = 0;
    if (a) y = 1;
    if (b) y = 2;
end
```
**Answer:** `y = 2`. Since these are separate `if` statements (not `if-else`), the second `if` overrides the first. This is a common beginner mistake when trying to implement priority logic.
