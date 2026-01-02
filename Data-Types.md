# SystemVerilog Data Types
---

## Introduction

### Overview

SystemVerilog represents a paradigm shift in hardware description and verification, extending Verilog with powerful object-oriented programming features and sophisticated data types. At the heart of this evolution lies a rich type system that enables engineers to write more expressive, maintainable, and efficient code for both RTL design and verification environments.

This comprehensive reference manual explores the complete spectrum of SystemVerilog data types, from fundamental 2-state and 4-state types to advanced constructs like associative arrays, queues, structures, and user-defined types. Understanding these data types is crucial for modern VLSI engineers, as they form the foundation for writing synthesizable RTL, building robust testbenches, and creating reusable verification components.

### What You Will Learn

This guide provides in-depth coverage of:

**Fundamental Types:**
- **2-State vs 4-State Types** - Understanding when to use `bit` vs `logic`, performance implications, and X/Z propagation
- **Signed vs Unsigned** - Type conversions, arithmetic behavior, and common pitfalls

**Array Types:**
- **Packed Arrays** - Contiguous bit vectors for hardware modeling
- **Unpacked Arrays** - Discrete element collections for memories and data structures
- **Dynamic Arrays** - Runtime-sized arrays for flexible verification
- **Associative Arrays** - Sparse memory modeling with key-value pairs
- **Queues** - Efficient FIFO/LIFO implementations with automatic memory management

**Advanced Constructs:**
- **Strings** - Dynamic text processing with built-in methods
- **Structures** - Composite types for organizing related data
- **Unions** - Memory-efficient type reinterpretation
- **Enumerations** - Type-safe symbolic constants for FSMs and protocols
- **Typedefs** - Creating reusable type aliases for code abstraction

**Practical Applications:**
- Real-world code examples with simulation outputs
- Best practices for RTL design and verification
- Interview preparation with 20+ comprehensive Q&A
- Coding challenges for hands-on practice

### Who Should Use This Guide

This manual is designed for:

- **RTL Design Engineers** seeking to leverage SystemVerilog's type system for cleaner, more synthesizable code
- **Verification Engineers** building UVM testbenches and requiring deep understanding of data structures
- **Students and Freshers** preparing for VLSI job interviews and technical assessments
- **Verilog Developers** transitioning to SystemVerilog and learning modern language features
- **Technical Leads** establishing coding standards and best practices for their teams

### Key Features

**Comprehensive Coverage:** Every data type is explained with formal definitions, syntax, characteristics, use cases, and limitations.

**Visual Learning:** Professional Mermaid diagrams illustrate memory layouts, data flows, and type relationships with color-coded clarity.

**Hands-On Examples:** Each concept includes runnable SystemVerilog code with expected simulation outputs, enabling immediate practical understanding.

**Interview Ready:** Dedicated chapter with 20 interview questions covering fundamental to advanced topics, plus coding challenges.

**Best Practices:** Industry-standard recommendations for when and how to use each data type effectively.

**Common Pitfalls:** Real-world mistakes and how to avoid them, saving debugging time.

### Document Structure

The guide is organized into eight comprehensive chapters, each building upon previous concepts:

1. **Logic Fundamentals** - Foundation of 2-state and 4-state types
2. **Arrays** - Five array types with complete method references
3. **Strings** - Text processing and manipulation
4. **Structures & Unions** - Composite and variant types
5. **Enumerations** - Symbolic constants and FSM design
6. **User-Defined Types** - Typedef and type abstraction
7. **Advanced Topics** - Type casting, memory management, performance
8. **Interview Preparation** - Questions, answers, and coding challenges

Two appendices provide quick reference tables and common pitfall solutions.

### Prerequisites

Readers should have:
- Basic understanding of digital logic and hardware design
- Familiarity with Verilog syntax (helpful but not required)
- Access to a SystemVerilog simulator (QuestaSim, VCS, Xcelium, or Icarus Verilog)

---

## Table of Contents

*   [Chapter 1: Logic Fundamentals - 2-State vs 4-State](#chapter-1)
    *   [1.1 Introduction to Logic States](#ch1-intro)
    *   [1.2 4-State Data Types](#ch1-4state)
    *   [1.3 2-State Data Types](#ch1-2state)
    *   [1.4 Comparison and Best Practices](#ch1-comparison)
    *   [1.5 Code Examples](#ch1-examples)
*   [Chapter 2: Arrays - The Foundation of Data Storage](#chapter-2)
    *   [2.1 Packed Arrays](#ch2-packed)
    *   [2.2 Unpacked Arrays](#ch2-unpacked)
    *   [2.3 Dynamic Arrays](#ch2-dynamic)
    *   [2.4 Associative Arrays](#ch2-assoc)
    *   [2.5 Queues](#ch2-queues)
    *   [2.6 Array Methods and Operations](#ch2-methods)
*   [Chapter 3: Strings - Text Processing](#chapter-3)
    *   [3.1 String Basics](#ch3-basics)
    *   [3.2 String Methods](#ch3-methods)
    *   [3.3 String Operations](#ch3-ops)
*   [Chapter 4: Structures and Unions](#chapter-4)
    *   [4.1 Structure Fundamentals](#ch4-struct)
    *   [4.2 Packed vs Unpacked Structures](#ch4-packed)
    *   [4.3 Unions](#ch4-union)
    *   [4.4 Nested Structures](#ch4-nested)
*   [Chapter 5: Enumerations](#chapter-5)
    *   [5.1 Enumeration Basics](#ch5-basics)
    *   [5.2 Enumeration Methods](#ch5-methods)
    *   [5.3 FSM Design with Enums](#ch5-fsm)
*   [Chapter 6: User-Defined Types](#chapter-6)
    *   [6.1 Typedef Fundamentals](#ch6-typedef)
    *   [6.2 Complex Type Definitions](#ch6-complex)
*   [Chapter 7: Advanced Topics](#chapter-7)
    *   [7.1 Type Casting](#ch7-casting)
    *   [7.2 Memory Management](#ch7-memory)
    *   [7.3 Performance Considerations](#ch7-perf)
*   [Chapter 8: Interview Preparation](#chapter-8)
    *   [8.1 Fundamental Questions](#ch8-fund)
    *   [8.2 Advanced Questions](#ch8-adv)
    *   [8.3 Coding Challenges](#ch8-code)
*   [Appendix A: Quick Reference](#appendix-a)
*   [Appendix B: Common Pitfalls](#appendix-b)

---

<div style="page-break-after: always;"></div>

## <a name="chapter-1"></a>Chapter 1: Logic Fundamentals - 2-State vs 4-State

### <a name="ch1-intro"></a>1.1 Introduction to Logic States

In digital design, we model signals that can take different values. SystemVerilog provides two fundamental categories of data types based on the number of states they can represent.

> **Core Concept:**  
> The choice between 2-state and 4-state types is one of the most important decisions in SystemVerilog design. It affects simulation performance, bug detection capability, and memory usage.

### <a name="ch1-4state"></a>1.2 Four-State Data Types

Four-state types model the physical reality of digital circuits:

| State | Symbol | Meaning | Example Scenario |
|:------|:-------|:--------|:-----------------|
| **0** | `0` | Logic Low (GND) | Signal driven to ground |
| **1** | `1` | Logic High (VDD) | Signal driven to power |
| **X** | `x` or `X` | Unknown/Uninitialized | Uninitialized flip-flop, bus contention |
| **Z** | `z` or `Z` | High Impedance | Tri-state buffer disabled |

#### Primary 4-State Types

```systemverilog
// 1. logic - The universal 4-state type
logic single_bit;           // 1-bit logic
logic [7:0] byte_val;       // 8-bit logic vector
logic [31:0] word;          // 32-bit logic vector

// 2. reg - Legacy Verilog type (still supported)
reg legacy_signal;

// 3. integer - 32-bit signed 4-state
integer counter;

// 4. time - 64-bit unsigned 4-state
time simulation_time;
```

### Visual: 4-State Logic Representation

```mermaid
graph TD
    subgraph "4-State Logic Domain"
    L[logic Variable]
    L --> V0[Value: 0<br/>Meaning: Low]
    L --> V1[Value: 1<br/>Meaning: High]
    L --> VX[Value: X<br/>Meaning: Unknown]
    L --> VZ[Value: Z<br/>Meaning: Hi-Z]
    end

    subgraph "Hardware Scenarios"
    V0 -.-> S1[Driven to GND]
    V1 -.-> S2[Driven to VDD]
    VX -.-> S3[Uninitialized<br/>Bus Contention]
    VZ -.-> S4[Tri-state Disabled<br/>Floating]
    end

    style L fill:#4FC3F7,stroke:#0277BD,stroke-width:4px,color:#000
    style V0 fill:#81C784,stroke:#388E3C,stroke-width:3px,color:#000
    style V1 fill:#81C784,stroke:#388E3C,stroke-width:3px,color:#000
    style VX fill:#E57373,stroke:#C62828,stroke-width:3px,color:#000
    style VZ fill:#FFD54F,stroke:#F57C00,stroke-width:3px,color:#000
    style S1 fill:#E8F5E9,stroke:#4CAF50,color:#000
    style S2 fill:#E8F5E9,stroke:#4CAF50,color:#000
    style S3 fill:#FFEBEE,stroke:#F44336,color:#000
    style S4 fill:#FFF9C4,stroke:#FBC02D,color:#000
```

### <a name="ch1-2state"></a>1.3 Two-State Data Types

Two-state types optimize simulation performance by eliminating X and Z states:

| Type | Size | Signed | Default Value |
|:-----|:-----|:-------|:--------------|
| **`bit`** | 1-bit (or user-defined) | Unsigned | `0` |
| **`byte`** | 8-bit | Signed | `0` |
| **`shortint`** | 16-bit | Signed | `0` |
| **`int`** | 32-bit | Signed | `0` |
| **`longint`** | 64-bit | Signed | `0` |

```systemverilog
// 2-State type declarations
bit flag;                   // Single bit
bit [15:0] address;         // 16-bit vector
byte char_data;             // 8-bit signed (-128 to 127)
int loop_counter;           // 32-bit signed
longint timestamp;          // 64-bit signed
```

### Visual: 2-State vs 4-State Comparison

```mermaid
graph LR
    subgraph "2-State Domain (Testbench)"
    B[bit/int Types]
    B --> B0[0: False/Low]
    B --> B1[1: True/High]
    end

    subgraph "4-State Domain (RTL)"
    L[logic Types]
    L --> L0[0: Low]
    L --> L1[1: High]
    L --> LX[X: Unknown]
    L --> LZ[Z: Hi-Z]
    end

    subgraph "Conversion"
    LX -.->|Becomes| B0
    LZ -.->|Becomes| B0
    end

    style B fill:#66BB6A,stroke:#2E7D32,stroke-width:4px,color:#FFF
    style L fill:#42A5F5,stroke:#1565C0,stroke-width:4px,color:#FFF
    style B0 fill:#C8E6C9,stroke:#388E3C,stroke-width:2px,color:#000
    style B1 fill:#C8E6C9,stroke:#388E3C,stroke-width:2px,color:#000
    style L0 fill:#BBDEFB,stroke:#1976D2,stroke-width:2px,color:#000
    style L1 fill:#BBDEFB,stroke:#1976D2,stroke-width:2px,color:#000
    style LX fill:#EF5350,stroke:#C62828,stroke-width:3px,color:#FFF
    style LZ fill:#FFCA28,stroke:#F57C00,stroke-width:3px,color:#000
```

### <a name="ch1-comparison"></a>1.4 Comparison and Best Practices

#### When to Use 4-State Types (`logic`)

**RTL Design**
```systemverilog
module counter(
    input logic clk,
    input logic reset_n,  // Active-low reset
    output logic [7:0] count
);
    always_ff @(posedge clk or negedge reset_n) begin
        if (!reset_n)
            count <= 8'h00;
        else
            count <= count + 1;
    end
endmodule
```

**Interface Signals** - Detect unconnected wires
**Debugging** - Catch uninitialized variables
**Tri-state Buses** - Model high-impedance

#### When to Use 2-State Types (`bit`, `int`)

**Testbench Variables**
```systemverilog
class packet;
    rand bit [7:0] data[];  // Payload
    rand int length;        // Packet length
    bit parity;             // Calculated parity
endclass
```

**Loop Counters**
**Scoreboard/Coverage** - Performance critical
**Mathematical Operations** - No X propagation needed

### <a name="ch1-examples"></a>1.5 Code Examples

#### Example 1: Default Values

```systemverilog
module default_values;
    // 4-State defaults to X
    logic [3:0] val_4state;
    
    // 2-State defaults to 0
    bit [3:0] val_2state;
    int my_int;
    
    initial begin
        $display("=== Default Value Comparison ===");
        $display("4-State logic [3:0]: %b", val_4state);  // xxxx
        $display("2-State bit [3:0]:   %b", val_2state);  // 0000
        $display("2-State int:         %0d", my_int);     // 0
    end
endmodule
```

**Output:**
```text
=== Default Value Comparison ===
4-State logic [3:0]: xxxx
2-State bit [3:0]:   0000
2-State int:         0
```

#### Example 2: X/Z Conversion

```systemverilog
module xz_conversion;
    logic [7:0] source_4state;
    bit [7:0] dest_2state;
    
    initial begin
        $display("=== X/Z to 2-State Conversion ===");
        
        // Test 1: X conversion
        source_4state = 8'b1010_xxxx;
        dest_2state = source_4state;
        $display("Source (4-state): %b", source_4state);
        $display("Dest (2-state):   %b", dest_2state);
        $display("");
        
        // Test 2: Z conversion
        source_4state = 8'b1111_zzzz;
        dest_2state = source_4state;
        $display("Source (4-state): %b", source_4state);
        $display("Dest (2-state):   %b", dest_2state);
    end
endmodule
```

**Output:**
```text
=== X/Z to 2-State Conversion ===
Source (4-state): 1010xxxx
Dest (2-state):   10100000

Source (4-state): 1111zzzz
Dest (2-state):   11110000
```

#### Example 3: Signed vs Unsigned

```systemverilog
module signed_unsigned;
    byte signed_byte;      // 8-bit signed (-128 to 127)
    bit [7:0] unsigned_byte; // 8-bit unsigned (0 to 255)
    
    initial begin
        $display("=== Signed vs Unsigned ===");
        
        // Both assigned same bit pattern
        signed_byte = 8'hFF;
        unsigned_byte = 8'hFF;
        
        $display("Bit pattern: 0xFF");
        $display("Signed byte:   %0d", signed_byte);     // -1
        $display("Unsigned byte: %0d", unsigned_byte);   // 255
        $display("");
        
        // Casting
        $display("Unsigned cast of signed: %0d", unsigned'(signed_byte));
    end
endmodule
```

**Output:**
```text
=== Signed vs Unsigned ===
Bit pattern: 0xFF
Signed byte:   -1
Unsigned byte: 255

Unsigned cast of signed: 255
```

---

<div style="page-break-after: always;"></div>

## <a name="chapter-2"></a>Chapter 2: Arrays - The Foundation of Data Storage

Arrays are fundamental to storing and manipulating collections of data. SystemVerilog provides five distinct array types, each optimized for specific use cases.

### <a name="ch2-packed"></a>2.1 Packed Arrays

> **Definition:**  
> A packed array is a contiguous collection of bits stored as a single vector in memory, allowing the entire array to be treated as one unified entity. The key characteristic is that dimensions are declared **before** the variable name (e.g., `bit [7:0] data`). Packed arrays enable efficient bit-level operations, arithmetic computations, and can be assigned as a whole unit. They are particularly useful for modeling hardware registers, buses, and protocol headers where bit-slicing and vector operations are common. The contiguous storage makes them memory-efficient and fast for synthesis in RTL design.

#### Detailed Explanation

**What Makes Packed Arrays Special?**

Packed arrays are fundamentally different from traditional software arrays because they represent actual hardware structures. When you declare a packed array, the simulator allocates a single, continuous block of memory where all bits are stored adjacently. This mirrors how hardware registers and buses are implemented in silicon, making packed arrays the natural choice for RTL modeling.

The "packed" terminology refers to how the bits are packed together without any gaps or padding. For example, a `bit [3:0][7:0]` declaration creates a 32-bit vector (4 bytes × 8 bits) stored as one contiguous unit. This is fundamentally different from an unpacked array where each element would be stored separately, potentially with padding between elements.

**Memory Efficiency and Performance**

One of the key advantages of packed arrays is memory efficiency. Since all bits are stored contiguously, there's no overhead for pointers or metadata. A 32-bit packed array uses exactly 32 bits of storage, whereas an unpacked array of 32 bits might use significantly more memory due to alignment and padding requirements.

From a performance perspective, packed arrays allow for extremely fast operations. You can perform arithmetic on the entire vector in a single operation, extract bit slices with simple indexing, and assign the entire array with one statement. These operations map directly to hardware operations, making packed arrays synthesizable and efficient in both simulation and silicon.

**Bit Ordering and Indexing**

Understanding bit ordering in packed arrays is crucial. SystemVerilog uses **big-endian** ordering for packed arrays by default, meaning the leftmost index is the most significant. In `bit [7:0] data`, bit 7 is the MSB and bit 0 is the LSB. For multi-dimensional packed arrays like `bit [3:0][7:0]`, the leftmost dimension `[3:0]` is the most significant, creating a 32-bit vector where `[3]` contains bits [31:24].

This ordering is important when interfacing with protocols, performing arithmetic, or converting between packed arrays and integers. Misunderstanding bit ordering is a common source of bugs, especially when porting code between different HDLs or interfacing with software.

**When to Use Packed Arrays**

Packed arrays are ideal for:
- **Hardware registers**: Modeling configuration registers, status registers, and control registers
- **Bus interfaces**: AXI, AHB, APB data buses where you need both vector and bit-level access
- **Protocol headers**: Ethernet frames, IP packets, USB descriptors where fields need bit-slicing
- **Arithmetic operations**: When you need to perform math on the entire vector
- **Bit manipulation**: When you frequently need to extract or modify specific bit ranges

#### Syntax

```systemverilog
data_type [msb:lsb] variable_name;

// Examples:
bit [7:0] byte_data;              // 8-bit packed array (1 byte)
logic [31:0] word_data;           // 32-bit packed array (1 word)
bit [3:0][7:0] packet_header;     // 32-bit packed array (4 bytes)
logic [15:0][31:0] memory_block;  // 512-bit packed array (16 words)
```

#### Characteristics

*   **Contiguous Storage**: All bits stored in a single memory block without gaps
*   **Arithmetic Operations**: Can be used in +, -, *, /, % operations as a single value
*   **Bit Slicing**: Supports range selection like `data[7:4]` or `data[15:8]`
*   **Whole Assignment**: Entire array can be assigned with one statement
*   **Compile-Time Fixed**: Dimensions must be constant expressions known at compile time
*   **Synthesizable**: Maps directly to hardware registers and wires
*   **Endianness**: Follows big-endian bit ordering (MSB on left)

### Visual: Packed Array Memory Layout

```mermaid
graph TB
    subgraph "Declaration: bit [3:0][7:0] packet_header"
    direction TB
    DECL[32-bit Contiguous Memory Block]
    end
    
    subgraph "Memory Allocation"
    direction LR
    DECL --> MEM[Single 32-bit Register]
    end
    
    subgraph "Bit Layout in Memory"
    direction LR
    MEM --> B31_24["packet_header[3]<br/>Bits [31:24]<br/>MSB Byte"]
    MEM --> B23_16["packet_header[2]<br/>Bits [23:16]"]
    MEM --> B15_8["packet_header[1]<br/>Bits [15:8]"]
    MEM --> B7_0["packet_header[0]<br/>Bits [7:0]<br/>LSB Byte"]
    end
    
    subgraph "Access Methods"
    direction TB
    A1["Whole: packet_header = 32'hDEADBEEF"]
    A2["Byte: packet_header[2] = 8'hAA"]
    A3["Bit Slice: packet_header[15:8]"]
    A4["Single Bit: packet_header[0][7]"]
    end
    
    style DECL fill:#FF9800,stroke:#E65100,stroke-width:4px,color:#FFF
    style MEM fill:#FFB74D,stroke:#F57C00,stroke-width:3px,color:#000
    style B31_24 fill:#FFE0B2,stroke:#F57C00,stroke-width:2px,color:#000
    style B23_16 fill:#FFE0B2,stroke:#F57C00,stroke-width:2px,color:#000
    style B15_8 fill:#FFE0B2,stroke:#F57C00,stroke-width:2px,color:#000
    style B7_0 fill:#FFE0B2,stroke:#F57C00,stroke-width:2px,color:#000
    style A1 fill:#C8E6C9,stroke:#388E3C,stroke-width:2px,color:#000
    style A2 fill:#C8E6C9,stroke:#388E3C,stroke-width:2px,color:#000
    style A3 fill:#C8E6C9,stroke:#388E3C,stroke-width:2px,color:#000
    style A4 fill:#C8E6C9,stroke:#388E3C,stroke-width:2px,color:#000
```

### Visual: Memory Space Comparison

```mermaid
graph LR
    subgraph "Packed Array Memory"
    direction TB
    P1["bit [3:0][7:0] data"]
    P2["Memory Used: 32 bits"]
    P3["Storage: Contiguous"]
    P4["Overhead: 0 bits"]
    P1 --> P2 --> P3 --> P4
    end
    
    subgraph "Equivalent Unpacked Array"
    direction TB
    U1["bit [7:0] data [4]"]
    U2["Memory Used: 32+ bits"]
    U3["Storage: Separate"]
    U4["Overhead: Padding + Pointers"]
    U1 --> U2 --> U3 --> U4
    end
    
    style P1 fill:#FF9800,stroke:#E65100,stroke-width:3px,color:#FFF
    style P2 fill:#FFE0B2,stroke:#F57C00,color:#000
    style P3 fill:#FFE0B2,stroke:#F57C00,color:#000
    style P4 fill:#A5D6A7,stroke:#388E3C,color:#000
    style U1 fill:#42A5F5,stroke:#1565C0,stroke-width:3px,color:#FFF
    style U2 fill:#BBDEFB,stroke:#1976D2,color:#000
    style U3 fill:#BBDEFB,stroke:#1976D2,color:#000
    style U4 fill:#FFCDD2,stroke:#C62828,color:#000
```

#### Example: Packed Array Operations

```systemverilog
module packed_arrays;
    // Declaration
    bit [3:0][7:0] packet_header;  // 4 bytes packed together
    
    initial begin
        $display("=== Packed Array Operations ===");
        
        // 1. Assign as a whole (32-bit value)
        packet_header = 32'hDEAD_BEEF;
        $display("Full value: %h", packet_header);
        
        // 2. Access individual bytes
        $display("Byte[3] (MSB): %h", packet_header[3]);
        $display("Byte[0] (LSB): %h", packet_header[0]);
        
        // 3. Bit slicing
        $display("Bits [15:8]: %h", packet_header[15:8]);
        
        // 4. Modify individual byte
        packet_header[2] = 8'hAA;
        $display("After modifying byte[2]: %h", packet_header);
    end
endmodule
```

**Output:**
```text
=== Packed Array Operations ===
Full value: deadbeef
Byte[3] (MSB): de
Byte[0] (LSB): ef
Bits [15:8]: be
After modifying byte[2]: deaabeef
```

### <a name="ch2-unpacked"></a>2.2 Unpacked Arrays

> **Definition:**  
> An unpacked array is a collection of independent elements where each element occupies its own separate memory location, similar to arrays in software programming languages. The defining syntax feature is that dimensions are declared **after** the variable name (e.g., `int data [8]`). Unlike packed arrays, unpacked arrays cannot be treated as a single vector or used in bitwise operations directly. They are ideal for modeling memories (RAM/ROM), lookup tables, and storing collections of complex data types. Each element is accessed individually by index, making them suitable for scenarios requiring random access to discrete data items.

#### Detailed Explanation

**Understanding Unpacked Array Architecture**

Unpacked arrays represent a fundamentally different memory model compared to packed arrays. While packed arrays store all bits contiguously as a single vector, unpacked arrays allocate separate, independent memory locations for each element. This is analogous to how arrays work in C, C++, or Java, where each array element is a distinct object in memory.

When you declare `int memory [256]`, the simulator creates 256 separate integer storage locations. Each location can be accessed independently, modified individually, and may even have padding or alignment requirements imposed by the simulator. This separation provides flexibility but comes with memory overhead that doesn't exist in packed arrays.

The term "unpacked" reflects this disaggregated storage model. Elements are not packed together into a single bit vector; instead, they remain unpacked as discrete entities. This makes unpacked arrays unsuitable for operations that require treating the entire array as a single value (like arithmetic or bitwise operations), but perfect for scenarios where you need to store and manipulate collections of independent data items.

**Memory Organization and Overhead**

One critical difference between packed and unpacked arrays is memory overhead. A packed array `bit [255:0]` uses exactly 256 bits of storage. An unpacked array `bit memory [256]` might use significantly more memory due to:

1. **Alignment**: Simulators may align each element to word boundaries (e.g., 32-bit or 64-bit) for performance
2. **Padding**: Extra bits may be added between elements to maintain alignment
3. **Metadata**: Some implementations store array metadata (size, bounds checking info)
4. **Pointer structures**: Internal data structures to manage array elements

For example, an unpacked array of 256 single bits might actually consume 256 × 32 = 8192 bits (1KB) if each bit is aligned to a 32-bit word. This overhead is the trade-off for the flexibility and ease of use that unpacked arrays provide.

**Indexing and Access Patterns**

Unpacked arrays support only integer indexing with square brackets after the variable name. You cannot perform bit-slicing operations like you can with packed arrays. For instance, `memory[0]` accesses the first element, but `memory[7:0]` is illegal for unpacked arrays.

The indexing can be:
- **Zero-based**: `int arr [8]` creates indices 0-7
- **Custom range**: `int arr [10:20]` creates indices 10-20
- **Negative indices**: `int arr [-5:5]` creates indices -5 to 5

This flexibility in index ranges is particularly useful for modeling hardware structures like register files where register numbers might not start at zero, or for creating lookup tables with meaningful index values.

**When to Use Unpacked Arrays**

Unpacked arrays are the right choice when you need:

- **Memory modeling**: RAM, ROM, register files, cache arrays
- **Lookup tables**: Translation tables, configuration arrays, test vectors
- **Collections of complex types**: Arrays of structures, classes, or other unpacked arrays
- **Independent element access**: When elements are logically separate entities
- **Multidimensional data**: Matrices, images, 3D data structures
- **Testbench data storage**: Storing expected results, golden vectors, test patterns

The key indicator is whether you need to treat elements as independent entities (use unpacked) or as parts of a single bit vector (use packed).

#### Syntax

```systemverilog
data_type variable_name [size];
data_type variable_name [lower_bound:upper_bound];

// Examples:
int memory [256];                    // 256 integers, indices 0-255
logic [7:0] register_file [32];      // 32 bytes, indices 0-31
bit [31:0] instruction_mem [0:1023]; // 1024 words, indices 0-1023
string test_names [100];             // 100 strings
real coefficients [-10:10];          // 21 real numbers, indices -10 to 10
```

#### Characteristics

*   **Separate Storage**: Each element stored in its own memory location
*   **Individual Access**: Elements accessed one at a time via index
*   **No Vector Operations**: Cannot use arithmetic or bitwise ops on entire array
*   **Flexible Indexing**: Supports custom index ranges (not just 0-based)
*   **Complex Types**: Can store structures, classes, other arrays
*   **Memory Overhead**: May have padding and alignment overhead
*   **Multidimensional**: Supports multiple unpacked dimensions
*   **Runtime Bounds**: Some simulators support dynamic bounds checking

### Visual: Unpacked Array Memory Layout

```mermaid
graph TB
    subgraph "Declaration: int memory [4]"
    direction TB
    DECL["Array Declaration<br/>4 separate integer locations"]
    end
    
    subgraph "Memory Allocation"
    direction TB
    DECL --> M0["memory[0]<br/>Address: 0x1000<br/>Separate Location"]
    DECL --> M1["memory[1]<br/>Address: 0x1004<br/>Separate Location"]
    DECL --> M2["memory[2]<br/>Address: 0x1008<br/>Separate Location"]
    DECL --> M3["memory[3]<br/>Address: 0x100C<br/>Separate Location"]
    end
    
    subgraph "Access Pattern"
    direction TB
    A1["Individual: memory[0] = 100"]
    A2["Individual: memory[1] = 200"]
    A3["Loop: foreach(memory[i])"]
    A4["❌ Illegal: memory[1:0]"]
    end
    
    style DECL fill:#42A5F5,stroke:#1565C0,stroke-width:4px,color:#FFF
    style M0 fill:#64B5F6,stroke:#1976D2,stroke-width:3px,color:#FFF
    style M1 fill:#64B5F6,stroke:#1976D2,stroke-width:3px,color:#FFF
    style M2 fill:#64B5F6,stroke:#1976D2,stroke-width:3px,color:#FFF
    style M3 fill:#64B5F6,stroke:#1976D2,stroke-width:3px,color:#FFF
    style A1 fill:#C8E6C9,stroke:#388E3C,stroke-width:2px,color:#000
    style A2 fill:#C8E6C9,stroke:#388E3C,stroke-width:2px,color:#000
    style A3 fill:#C8E6C9,stroke:#388E3C,stroke-width:2px,color:#000
    style A4 fill:#FFCDD2,stroke:#C62828,stroke-width:2px,color:#000
```

### Visual: Memory Space Occupation

```mermaid
graph LR
    subgraph "Unpacked Array: int memory [4]"
    direction TB
    U1["Element [0]<br/>32 bits<br/>+ padding"]
    U2["Element [1]<br/>32 bits<br/>+ padding"]
    U3["Element [2]<br/>32 bits<br/>+ padding"]
    U4["Element [3]<br/>32 bits<br/>+ padding"]
    U1 -.->|Gap| U2
    U2 -.->|Gap| U3
    U3 -.->|Gap| U4
    end
    
    subgraph "Memory Characteristics"
    direction TB
    C1["Total Data: 128 bits"]
    C2["Overhead: Variable"]
    C3["Alignment: Word-aligned"]
    C4["Contiguous: No"]
    end
    
    style U1 fill:#64B5F6,stroke:#1976D2,stroke-width:2px,color:#FFF
    style U2 fill:#64B5F6,stroke:#1976D2,stroke-width:2px,color:#FFF
    style U3 fill:#64B5F6,stroke:#1976D2,stroke-width:2px,color:#FFF
    style U4 fill:#64B5F6,stroke:#1976D2,stroke-width:2px,color:#FFF
    style C1 fill:#BBDEFB,stroke:#1976D2,color:#000
    style C2 fill:#FFCDD2,stroke:#C62828,color:#000
    style C3 fill:#BBDEFB,stroke:#1976D2,color:#000
    style C4 fill:#FFCDD2,stroke:#C62828,color:#000
```

### Visual: Packed vs Unpacked Comparison

```mermaid
graph TB
    subgraph "Packed: bit [3:0][7:0] data"
    direction LR
    P["Single 32-bit block"]
    P --> PB["Bits [31:0]<br/>Contiguous<br/>No gaps"]
    end
    
    subgraph "Unpacked: bit [7:0] data [4]"
    direction LR
    U0["data[0]<br/>8 bits"] -.->|gap| U1["data[1]<br/>8 bits"]
    U1 -.->|gap| U2["data[2]<br/>8 bits"]
    U2 -.->|gap| U3["data[3]<br/>8 bits"]
    end
    
    subgraph "Key Differences"
    D1["Packed: Arithmetic ✓"]
    D2["Unpacked: Arithmetic ✗"]
    D3["Packed: Bit-slice ✓"]
    D4["Unpacked: Bit-slice ✗"]
    D5["Packed: Memory efficient"]
    D6["Unpacked: Memory overhead"]
    end
    
    style P fill:#FF9800,stroke:#E65100,stroke-width:3px,color:#FFF
    style PB fill:#FFE0B2,stroke:#F57C00,color:#000
    style U0 fill:#64B5F6,stroke:#1976D2,stroke-width:2px,color:#FFF
    style U1 fill:#64B5F6,stroke:#1976D2,stroke-width:2px,color:#FFF
    style U2 fill:#64B5F6,stroke:#1976D2,stroke-width:2px,color:#FFF
    style U3 fill:#64B5F6,stroke:#1976D2,stroke-width:2px,color:#FFF
    style D1 fill:#C8E6C9,stroke:#388E3C,color:#000
    style D2 fill:#FFCDD2,stroke:#C62828,color:#000
    style D3 fill:#C8E6C9,stroke:#388E3C,color:#000
    style D4 fill:#FFCDD2,stroke:#C62828,color:#000
    style D5 fill:#C8E6C9,stroke:#388E3C,color:#000
    style D6 fill:#FFF9C4,stroke:#F57C00,color:#000
```

#### Unpacked Array Methods

Unpacked arrays support several built-in methods for manipulation and querying:

| Method | Description | Return Type | Example |
|:-------|:------------|:------------|:--------|
| `size()` | Returns number of elements | int | `memory.size()` returns 256 |
| `Array literal` | Initialize with values | - | `arr = '{10, 20, 30}` |
| `Default value` | Initialize all to same value | - | `arr = '{default: 0}` |
| `Replication` | Replicate a pattern | - | `arr = '{4{5}}` creates {5,5,5,5} |

**Usage Examples:**

```systemverilog
int arr [8];

// Get size
int num_elements = arr.size();  // Returns 8

// Array literal initialization
arr = '{10, 20, 30, 40, 50, 60, 70, 80};

// Default initialization (all zeros)
arr = '{default: 0};

// Partial initialization with default
arr = '{0:100, 1:200, default:0};  // arr[0]=100, arr[1]=200, rest=0

// Replication
bit [3:0] nibbles [4];
nibbles = '{4{4'hF}};  // All elements = 4'hF
```

#### Example: Unpacked Array Operations

```systemverilog
module unpacked_arrays;
    // Declaration
    int memory [8];  // 8 separate integer locations
    
    initial begin
        $display("=== Unpacked Array Operations ===");
        
        // 1. Array literal initialization
        memory = '{10, 20, 30, 40, 50, 60, 70, 80};
        
        // 2. Access elements
        $display("memory[0] = %0d", memory[0]);
        $display("memory[7] = %0d", memory[7]);
        
        // 3. Iterate using foreach
        $display("\nAll elements:");
        foreach(memory[i]) begin
            $display("  memory[%0d] = %0d", i, memory[i]);
        end
        
        // 4. Modify element
        memory[3] = 999;
        $display("\nAfter memory[3] = 999:");
        $display("  memory[3] = %0d", memory[3]);
    end
endmodule
```

**Output:**
```text
=== Unpacked Array Operations ===
memory[0] = 10
memory[7] = 80

All elements:
  memory[0] = 10
  memory[1] = 20
  memory[2] = 30
  memory[3] = 40
  memory[4] = 50
  memory[5] = 60
  memory[6] = 70
  memory[7] = 80

After memory[3] = 999:
  memory[3] = 999
```

### <a name="ch2-dynamic"></a>2.3 Dynamic Arrays

> **Definition:**  
> A dynamic array is a flexible unpacked array whose size is not fixed at compile time but can be allocated, resized, or deallocated during simulation runtime using the `new[]` constructor. This provides memory efficiency by allocating only the required amount of space when needed. Dynamic arrays are particularly useful in verification environments where data sizes vary (e.g., variable-length packets, transaction buffers). The `new[size]` operator allocates memory, `new[new_size](old_array)` resizes while preserving data, and `.delete()` frees the memory. They bridge the gap between fixed arrays and more complex data structures like queues.

#### Detailed Explanation

**Runtime Memory Allocation Model**

Dynamic arrays introduce a powerful concept from software programming into hardware verification: runtime memory allocation. Unlike fixed unpacked arrays where size must be known at compile time, dynamic arrays allow you to determine the array size during simulation based on runtime conditions, configuration parameters, or test requirements.

When you declare `int dyn[]`, you're creating an array handle (essentially a pointer) without allocating any actual storage. The array exists as a NULL reference until you explicitly allocate memory with `dyn = new[size]`. This two-step process (declaration + allocation) gives you complete control over when and how much memory to use.

This flexibility is invaluable in verification scenarios. For example, when reading test vectors from a file, you don't know how many vectors exist until you read the file. With dynamic arrays, you can read the count first, allocate the exact amount needed, then populate the array. This eliminates waste and allows tests to scale automatically.

**Memory Lifecycle Management**

Dynamic arrays follow a clear lifecycle with four distinct phases:

1. **Declaration**: `int dyn[]` - Creates a NULL handle, no memory allocated
2. **Allocation**: `dyn = new[10]` - Allocates memory for 10 integers on the heap
3. **Resizing**: `dyn = new[20](dyn)` - Allocates new memory, copies old data, frees old memory
4. **Deallocation**: `dyn.delete()` - Frees memory, returns handle to NULL state

Understanding this lifecycle is crucial for avoiding memory leaks and null pointer errors. Always check `dyn.size()` before accessing elements, and always allocate before use. The simulator manages the actual memory allocation/deallocation, but you control when it happens.

**Resizing and Data Preservation**

One of the most powerful features of dynamic arrays is the ability to resize while preserving existing data. The syntax `new[new_size](old_array)` performs three operations atomically:

1. Allocates a new array of `new_size` elements
2. Copies data from `old_array` to the new array (up to `min(old_size, new_size)`)
3. Deallocates the old array memory

If the new size is larger, extra elements are initialized to the default value (0 for numeric types). If smaller, elements beyond the new size are discarded. This makes dynamic arrays perfect for implementing growable buffers, variable-length packet storage, and adaptive data structures.

**Performance and Memory Considerations**

While dynamic arrays provide flexibility, they come with performance trade-offs:

- **Allocation overhead**: `new[]` requires heap allocation, which is slower than stack allocation
- **Indirection**: Accessing elements requires pointer dereferencing
- **Fragmentation**: Repeated allocate/deallocate cycles can fragment memory
- **Copying cost**: Resizing requires copying all existing elements

For performance-critical code, consider:
- Allocating once with maximum expected size
- Using queues for frequently changing sizes
- Batching resize operations
- Reusing arrays instead of repeated allocate/deallocate

**When to Use Dynamic Arrays**

Dynamic arrays are ideal for:

- **Variable-length data**: Packets, transactions, test vectors with unknown size
- **File-based tests**: Reading data from files where count is unknown initially
- **Adaptive algorithms**: Algorithms that adjust buffer sizes based on runtime conditions
- **Memory efficiency**: When maximum size would waste significant memory
- **Testbench flexibility**: Allowing test configuration to control array sizes

Avoid dynamic arrays when:
- Size is known at compile time (use fixed arrays)
- Frequent resizing is needed (use queues)
- Maximum performance is critical (use packed/unpacked fixed arrays)

#### Syntax

```systemverilog
data_type array_name [];              // Declaration (no allocation)
array_name = new[size];               // Allocation
array_name = new[new_size](old_arr);  // Resize with data preservation
array_name.delete();                  // Deallocation

// Examples:
int dyn_arr[];                        // Declare dynamic array
dyn_arr = new[100];                   // Allocate 100 integers
dyn_arr = new[200](dyn_arr);          // Resize to 200, preserve data
dyn_arr.delete();                     // Free memory
```

#### Characteristics

*   **Runtime Sizing**: Size determined during simulation, not at compile time
*   **Heap Allocation**: Memory allocated from heap, not stack
*   **Resizable**: Can grow or shrink with `new[size](old_array)`
*   **Data Preservation**: Resizing preserves existing data
*   **Explicit Management**: Must manually allocate and deallocate
*   **NULL State**: Starts as NULL, returns to NULL after `.delete()`
*   **Size Query**: `.size()` method returns current element count
*   **Memory Efficient**: Allocates only what's needed

### Visual: Dynamic Array Lifecycle

```mermaid
sequenceDiagram
    participant Code
    participant Handle as Array Handle
    participant Heap as Memory Heap
    
    Note over Code,Heap: Phase 1: Declaration
    Code->>Handle: int dyn[]
    Note over Handle: NULL<br/>(no allocation)
    
    Note over Code,Heap: Phase 2: Allocation
    Code->>Heap: dyn = new[5]
    Heap-->>Handle: Allocate 5 elements
    Note over Heap: [0][0][0][0][0]<br/>20 bytes allocated
    
    Note over Code,Heap: Phase 3: Initialization
    Code->>Heap: dyn[i] = i * 10
    Note over Heap: [0][10][20][30][40]
    
    Note over Code,Heap: Phase 4: Resize (Grow)
    Code->>Heap: dyn = new[10](dyn)
    Heap-->>Heap: Allocate 10<br/>Copy old 5<br/>Free old
    Note over Heap: [0][10][20][30][40][0][0][0][0][0]<br/>40 bytes allocated
    
    Note over Code,Heap: Phase 5: Resize (Shrink)
    Code->>Heap: dyn = new[3](dyn)
    Heap-->>Heap: Allocate 3<br/>Copy first 3<br/>Free old
    Note over Heap: [0][10][20]<br/>12 bytes allocated
    
    Note over Code,Heap: Phase 6: Deallocation
    Code->>Heap: dyn.delete()
    Heap-->>Handle: Free all memory
    Note over Handle: NULL again<br/>0 bytes allocated
```

### Visual: Memory Allocation and Resizing

```mermaid
graph TB
    subgraph "Initial State: int dyn[]"
    S1["Handle: dyn<br/>Status: NULL<br/>Size: 0<br/>Memory: 0 bytes"]
    end
    
    subgraph "After new[5]"
    S2["Handle: dyn → Heap<br/>Size: 5<br/>Memory: 20 bytes"]
    S2A["[0] [1] [2] [3] [4]"]
    S2 --> S2A
    end
    
    subgraph "After new[10](dyn)"
    S3["Handle: dyn → New Heap<br/>Size: 10<br/>Memory: 40 bytes"]
    S3A["[0] [1] [2] [3] [4] [5] [6] [7] [8] [9]<br/>First 5 copied, last 5 initialized to 0"]
    S3 --> S3A
    S3B["Old memory freed"]
    end
    
    subgraph "After delete()"
    S4["Handle: dyn<br/>Status: NULL<br/>Size: 0<br/>Memory: 0 bytes"]
    S4A["All heap memory freed"]
    end
    
    S1 --> S2
    S2 --> S3
    S3 --> S4
    
    style S1 fill:#FFCDD2,stroke:#C62828,stroke-width:3px,color:#000
    style S2 fill:#C8E6C9,stroke:#388E3C,stroke-width:3px,color:#000
    style S2A fill:#E8F5E9,stroke:#4CAF50,color:#000
    style S3 fill:#BBDEFB,stroke:#1976D2,stroke-width:3px,color:#000
    style S3A fill:#E3F2FD,stroke:#42A5F5,color:#000
    style S3B fill:#FFF9C4,stroke:#F57C00,color:#000
    style S4 fill:#FFCDD2,stroke:#C62828,stroke-width:3px,color:#000
    style S4A fill:#FFEBEE,stroke:#EF5350,color:#000
```

### Visual: Memory Space Occupation

```mermaid
graph LR
    subgraph "Fixed Array: int arr[100]"
    direction TB
    F1["Compile-time allocation"]
    F2["Memory: 400 bytes"]
    F3["Always allocated"]
    F4["Wasted if unused"]
    F1 --> F2 --> F3 --> F4
    end
    
    subgraph "Dynamic Array: int dyn[]"
    direction TB
    D1["Runtime allocation"]
    D2["Memory: Variable"]
    D3["Allocated on demand"]
    D4["No waste"]
    D1 --> D2 --> D3 --> D4
    end
    
    subgraph "Comparison"
    direction TB
    C1["Fixed: Predictable"]
    C2["Dynamic: Flexible"]
    C3["Fixed: Fast access"]
    C4["Dynamic: Allocation overhead"]
    end
    
    style F1 fill:#FFCDD2,stroke:#C62828,color:#000
    style F2 fill:#FFCDD2,stroke:#C62828,color:#000
    style F3 fill:#FFCDD2,stroke:#C62828,color:#000
    style F4 fill:#FFCDD2,stroke:#C62828,color:#000
    style D1 fill:#C8E6C9,stroke:#388E3C,color:#000
    style D2 fill:#C8E6C9,stroke:#388E3C,color:#000
    style D3 fill:#C8E6C9,stroke:#388E3C,color:#000
    style D4 fill:#C8E6C9,stroke:#388E3C,color:#000
```

#### Dynamic Array Methods

Dynamic arrays provide essential methods for memory management and querying:

| Method | Description | Return Type | Example |
|:-------|:------------|:------------|:--------|
| `new[size]` | Allocate array with `size` elements | - | `dyn = new[100]` |
| `new[size](old)` | Resize array, preserve data | - | `dyn = new[200](dyn)` |
| `delete()` | Deallocate all memory | void | `dyn.delete()` |
| `size()` | Return current number of elements | int | `n = dyn.size()` |

**Detailed Method Usage:**

```systemverilog
int dyn[];

// 1. Allocation
dyn = new[10];              // Allocate 10 elements, all initialized to 0
int sz = dyn.size();        // sz = 10

// 2. Resize (grow)
dyn = new[20](dyn);         // Allocate 20, copy first 10, initialize last 10 to 0
// dyn[0..9] preserve values, dyn[10..19] = 0

// 3. Resize (shrink)
dyn = new[5](dyn);          // Allocate 5, copy first 5, discard rest
// Only dyn[0..4] remain

// 4. Deallocation
dyn.delete();               // Free all memory
sz = dyn.size();            // sz = 0 (NULL state)

// 5. Reallocation
dyn = new[15];              // Can allocate again after delete
```

**Common Patterns:**

```systemverilog
// Pattern 1: Read from file with unknown size
int data[];
int count;
$fscanf(file, "%d", count);
data = new[count];
foreach(data[i]) $fscanf(file, "%d", data[i]);

// Pattern 2: Growable buffer
int buffer[];
int capacity = 10;
buffer = new[capacity];
// When full, double the size
buffer = new[capacity * 2](buffer);

// Pattern 3: Temporary array
int temp[] = new[100];
// Use temp...
temp.delete();  // Free when done
```

#### Example: Dynamic Array Complete Workflow

```systemverilog
module dynamic_arrays;
    int dyn_arr[];
    
    initial begin
        $display("=== Dynamic Array Lifecycle ===\n");
        
        // 1. Initial state
        $display("1. After declaration:");
        $display("   Size: %0d (unallocated)\n", dyn_arr.size());
        
        // 2. Allocate
        dyn_arr = new[5];
        $display("2. After new[5]:");
        $display("   Size: %0d", dyn_arr.size());
        $display("   Content: %p\n", dyn_arr);
        
        // 3. Initialize
        foreach(dyn_arr[i]) dyn_arr[i] = i * 10;
        $display("3. After initialization:");
        $display("   Content: %p\n", dyn_arr);
        
        // 4. Resize (preserving data)
        dyn_arr = new[8](dyn_arr);
        $display("4. After resize to 8:");
        $display("   Size: %0d", dyn_arr.size());
        $display("   Content: %p\n", dyn_arr);
        
        // 5. Add new data
        dyn_arr[5] = 100;
        dyn_arr[6] = 200;
        dyn_arr[7] = 300;
        $display("5. After adding elements:");
        $display("   Content: %p\n", dyn_arr);
        
        // 6. Delete
        dyn_arr.delete();
        $display("6. After delete():");
        $display("   Size: %0d", dyn_arr.size());
    end
endmodule
```

**Output:**
```text
=== Dynamic Array Lifecycle ===

1. After declaration:
   Size: 0 (unallocated)

2. After new[5]:
   Size: 5
   Content: '{0, 0, 0, 0, 0}

3. After initialization:
   Content: '{0, 10, 20, 30, 40}

4. After resize to 8:
   Size: 8
   Content: '{0, 10, 20, 30, 40, 0, 0, 0}

5. After adding elements:
   Content: '{0, 10, 20, 30, 40, 100, 200, 300}

6. After delete():
   Size: 0
```

### <a name="ch2-assoc"></a>2.4 Associative Arrays

> **Definition:**  
> An associative array is a sparse, hash-table-like data structure that stores elements using a key-value pair mechanism, allocating memory only for indices (keys) that are explicitly written to. Unlike traditional arrays with contiguous indices, associative arrays can use any data type as an index (int, string, custom types), making them ideal for modeling large, sparse address spaces like 64-bit memories. Memory is allocated on-demand, so an associative array with only 10 entries in a 2^32 address space uses memory for just those 10 entries. They provide built-in methods for traversal (`.first()`, `.next()`), existence checking (`.exists()`), and management (`.delete()`), making them essential for verification scoreboard implementations and reference models.

#### Detailed Explanation

**Hash Table Architecture**

Associative arrays are implemented using hash table data structures, fundamentally different from traditional arrays that use contiguous integer indices. Instead of allocating a fixed block of memory for all possible indices, associative arrays use a hash function to map arbitrary keys to storage locations, allocating memory only when a key-value pair is actually stored.

This sparse allocation model is revolutionary for hardware verification. Consider modeling a 64-bit address space (2^64 possible addresses). A traditional array would require impossibly large memory. An associative array with string keys or 64-bit address keys allocates memory only for addresses actually accessed, making it practical to model entire memory systems with just the memory needed for test data.

The hash table implementation provides average O(1) lookup, insertion, and deletion performance, making associative arrays efficient even with thousands of entries. The simulator manages the hash function, collision resolution, and memory allocation automatically, giving you a simple key-value interface.

**Key Types and Flexibility**

One of the most powerful features of associative arrays is the ability to use any data type as a key:

- **Integer keys**: `int cache [bit[31:0]]` - Memory address spaces
- **String keys**: `int config [string]` - Configuration parameters, named registers
- **Custom types**: `data_t lookup [packet_header_t]` - Complex key structures
- **Enumerated keys**: `state_data_t fsm_info [state_t]` - FSM state information

This flexibility allows you to create natural, readable data structures. Instead of manually mapping strings to integers or maintaining separate lookup tables, you can directly use meaningful keys. For example, `config["TIMEOUT"]` is far more readable than `config[0]` with a separate comment explaining what index 0 means.

**Sparse Memory Modeling**

The primary use case for associative arrays in verification is modeling sparse memory spaces. Real hardware often has large address spaces with only small portions actually implemented or used in tests. For example:

- A 32-bit address space (4GB) where only 1MB is actually used in a test
- A register file with 1024 possible addresses but only 32 registers implemented
- A cache with 64-bit tags but only hundreds of entries
- A scoreboard tracking transactions by unique IDs in a large ID space

Without associative arrays, you'd either waste enormous amounts of memory allocating the full space, or implement complex manual sparse storage with linked lists or custom data structures. Associative arrays provide this sparse storage automatically and efficiently.

**Traversal and Ordering**

Unlike traditional arrays where you can iterate with a simple for loop, associative arrays require special traversal methods because keys aren't necessarily contiguous integers. SystemVerilog provides a complete set of traversal methods:

- `.first(ref key)`: Get the first key (in internal ordering)
- `.next(ref key)`: Get the next key after the current one
- `.last(ref key)`: Get the last key
- `.prev(ref key)`: Get the previous key

These methods enable forward and backward iteration through all entries. The ordering is implementation-defined (usually based on hash order or insertion order), not necessarily sorted by key value. If you need sorted traversal, you must extract keys, sort them, then access in sorted order.

**When to Use Associative Arrays**

Associative arrays are ideal for:

- **Sparse memory models**: Large address spaces with few actual entries
- **Scoreboards**: Tracking transactions by ID, address, or tag
- **Configuration databases**: Named parameters and settings
- **Reference models**: Storing expected results indexed by transaction ID
- **Coverage bins**: Mapping test scenarios to hit counts
- **Symbol tables**: Name-to-value mappings

Avoid associative arrays when:
- Keys are contiguous integers 0 to N (use regular arrays)
- You need guaranteed ordering (use sorted dynamic arrays)
- Performance is critical and size is small (fixed arrays are faster)
- You need frequent size changes (queues are better)

#### Syntax

```systemverilog
data_type array_name [index_type];

// Examples:
int memory [bit[31:0]];          // 32-bit address keys
string names [int];               // Integer keys, string values
real coefficients [string];       // String keys, real values
packet_t transactions [bit[63:0]]; // 64-bit ID keys
```

#### Characteristics

*   **Sparse Storage**: Memory allocated only for existing keys
*   **Flexible Keys**: Any data type can be used as index
*   **Hash-Based**: O(1) average lookup, insert, delete performance
*   **Unordered**: No guaranteed key ordering (implementation-defined)
*   **Dynamic Size**: Grows and shrinks automatically
*   **Existence Checking**: `.exists()` method to test if key present
*   **Traversal Methods**: `.first()`, `.next()`, `.last()`, `.prev()` for iteration
*   **Memory Efficient**: Ideal for large, sparse address spaces

### Visual: Associative Array Hash Table Structure

```mermaid
graph TB
    subgraph "Declaration: int cache [bit[31:0]]"
    DECL["Associative Array<br/>Hash Table Implementation"]
    end
    
    subgraph "Hash Table Internals"
    direction TB
    HASH["Hash Function"]
    DECL --> HASH
    end
    
    subgraph "Sparse Storage"
    direction LR
    HASH --> E1["Key: 0x1000<br/>Value: 0xAA<br/>Hash: 0x45"]
    HASH --> E2["Key: 0x5000<br/>Value: 0xBB<br/>Hash: 0x12"]
    HASH --> E3["Key: 0xF000<br/>Value: 0xCC<br/>Hash: 0x89"]
    end
    
    subgraph "Unallocated Space"
    direction TB
    U1["0x0000 - 0x0FFF: Not allocated"]
    U2["0x1001 - 0x4FFF: Not allocated"]
    U3["0x5001 - 0xEFFF: Not allocated"]
    end
    
    style DECL fill:#9575CD,stroke:#5E35B1,stroke-width:4px,color:#FFF
    style HASH fill:#BA68C8,stroke:#7B1FA2,stroke-width:3px,color:#FFF
    style E1 fill:#CE93D8,stroke:#8E24AA,stroke-width:2px,color:#000
    style E2 fill:#CE93D8,stroke:#8E24AA,stroke-width:2px,color:#000
    style E3 fill:#CE93D8,stroke:#8E24AA,stroke-width:2px,color:#000
    style U1 fill:#F5F5F5,stroke:#9E9E9E,stroke-dasharray: 5 5,color:#666
    style U2 fill:#F5F5F5,stroke:#9E9E9E,stroke-dasharray: 5 5,color:#666
    style U3 fill:#F5F5F5,stroke:#9E9E9E,stroke-dasharray: 5 5,color:#666
```

### Visual: Memory Space Occupation Comparison

```mermaid
graph LR
    subgraph "Fixed Array: int arr[1000000]"
    direction TB
    F1["Allocated: 4 MB"]
    F2["Used: 40 bytes (10 entries)"]
    F3["Wasted: 3.99996 MB"]
    F4["Efficiency: 0.001%"]
    F1 --> F2 --> F3 --> F4
    end
    
    subgraph "Associative: int aa[bit[31:0]]"
    direction TB
    A1["Allocated: ~80 bytes"]
    A2["Used: 40 bytes (10 entries)"]
    A3["Overhead: ~40 bytes (hash)"]
    A4["Efficiency: 50%"]
    A1 --> A2 --> A3 --> A4
    end
    
    subgraph "Savings"
    direction TB
    S1["Memory Saved: 3.99992 MB"]
    S2["Ratio: 50,000:1"]
    end
    
    style F1 fill:#FFCDD2,stroke:#C62828,color:#000
    style F2 fill:#FFCDD2,stroke:#C62828,color:#000
    style F3 fill:#FFCDD2,stroke:#C62828,stroke-width:4px,color:#000
    style F4 fill:#FFCDD2,stroke:#C62828,color:#000
    style A1 fill:#C8E6C9,stroke:#388E3C,color:#000
    style A2 fill:#C8E6C9,stroke:#388E3C,color:#000
    style A3 fill:#FFF9C4,stroke:#F57C00,color:#000
    style A4 fill:#C8E6C9,stroke:#388E3C,stroke-width:3px,color:#000
    style S1 fill:#A5D6A7,stroke:#2E7D32,stroke-width:3px,color:#000
    style S2 fill:#A5D6A7,stroke:#2E7D32,stroke-width:3px,color:#000
```

### Visual: Traversal Methods Flowchart

```mermaid
graph TD
    START["Start Traversal"]
    FIRST["aa.first(key)"]
    CHECK1{Key exists?}
    PROCESS["Process aa[key]"]
    NEXT["aa.next(key)"]
    CHECK2{More keys?}
    END["End Traversal"]
    
    START --> FIRST
    FIRST --> CHECK1
    CHECK1 -->|Yes| PROCESS
    CHECK1 -->|No| END
    PROCESS --> NEXT
    NEXT --> CHECK2
    CHECK2 -->|Yes| PROCESS
    CHECK2 -->|No| END
    
    style START fill:#C8E6C9,stroke:#388E3C,stroke-width:3px,color:#000
    style FIRST fill:#BBDEFB,stroke:#1976D2,stroke-width:2px,color:#000
    style CHECK1 fill:#FFE0B2,stroke:#F57C00,stroke-width:2px,color:#000
    style PROCESS fill:#CE93D8,stroke:#8E24AA,stroke-width:2px,color:#000
    style NEXT fill:#BBDEFB,stroke:#1976D2,stroke-width:2px,color:#000
    style CHECK2 fill:#FFE0B2,stroke:#F57C00,stroke-width:2px,color:#000
    style END fill:#FFCDD2,stroke:#C62828,stroke-width:3px,color:#000
```

#### Associative Array Methods

Associative arrays provide comprehensive methods for management and traversal:

| Method | Description | Return Type | Example |
|:-------|:------------|:------------|:--------|
| `num()` | Returns number of entries | int | `count = aa.num()` |
| `exists(key)` | Checks if key exists | bit (1/0) | `if (aa.exists(addr))` |
| `first(ref key)` | Gets first key | bit (1/0) | `aa.first(k)` |
| `last(ref key)` | Gets last key | bit (1/0) | `aa.last(k)` |
| `next(ref key)` | Gets next key after current | bit (1/0) | `aa.next(k)` |
| `prev(ref key)` | Gets previous key | bit (1/0) | `aa.prev(k)` |
| `delete(key)` | Deletes specific entry | void | `aa.delete(addr)` |
| `delete()` | Deletes all entries | void | `aa.delete()` |

**Detailed Method Usage:**

```systemverilog
int memory [bit[31:0]];
bit [31:0] addr;

// 1. Add entries
memory[32'h1000] = 100;
memory[32'h2000] = 200;
memory[32'h3000] = 300;

// 2. Check existence
if (memory.exists(32'h1000))
    $display("Address 0x1000 exists");

// 3. Get count
int num_entries = memory.num();  // Returns 3

// 4. Forward traversal
if (memory.first(addr)) begin
    do begin
        $display("Addr: 0x%h, Data: %0d", addr, memory[addr]);
    end while (memory.next(addr));
end

// 5. Backward traversal
if (memory.last(addr)) begin
    do begin
        $display("Addr: 0x%h, Data: %0d", addr, memory[addr]);
    end while (memory.prev(addr));
end

// 6. Delete specific entry
memory.delete(32'h2000);

// 7. Delete all
memory.delete();
```

**Common Patterns:**

```systemverilog
// Pattern 1: Scoreboard
class scoreboard;
    packet_t expected [bit[31:0]];  // Index by transaction ID
    
    function void add_expected(bit[31:0] id, packet_t pkt);
        expected[id] = pkt;
    endfunction
    
    function bit check(bit[31:0] id, packet_t actual);
        if (!expected.exists(id)) begin
            $error("Unexpected transaction ID: 0x%h", id);
            return 0;
        end
        return (expected[id] == actual);
    endfunction
endclass

// Pattern 2: Configuration database
int config [string];
config["TIMEOUT"] = 1000;
config["MAX_RETRY"] = 5;
config["BUFFER_SIZE"] = 256;

// Pattern 3: Sparse memory
bit [7:0] sparse_mem [bit[63:0]];
sparse_mem[64'h0000_0000_1000_0000] = 8'hAA;
sparse_mem[64'hFFFF_FFFF_F000_0000] = 8'hBB;
// Only 2 bytes allocated in 2^64 address space!
```

#### Example: Associative Array Complete Demo

| Method | Description | Return Type |
|:-------|:------------|:------------|
| `num()` | Returns number of entries | int |
| `exists(key)` | Checks if key exists | bit |
| `first(ref key)` | Gets first key | bit |
| `last(ref key)` | Gets last key | bit |
| `next(ref key)` | Gets next key | bit |
| `prev(ref key)` | Gets previous key | bit |
| `delete(key)` | Deletes specific entry | void |
| `delete()` | Deletes all entries | void |

#### Example: Associative Array Complete Demo

```systemverilog
module associative_arrays;
    // String-indexed associative array
    int inventory [string];
    string item;
    
    initial begin
        $display("=== Associative Array Demo ===\n");
        
        // 1. Populate
        inventory["Apple"] = 50;
        inventory["Banana"] = 30;
        inventory["Orange"] = 20;
        inventory["Mango"] = 100;
        
        $display("1. Inventory populated");
        $display("   Total items: %0d\n", inventory.num());
        
        // 2. Check existence
        if (inventory.exists("Apple"))
            $display("2. Apple exists: quantity = %0d\n", inventory["Apple"]);
        
        // 3. Traverse forward
        $display("3. Forward traversal:");
        if (inventory.first(item)) begin
            do begin
                $display("   %s: %0d", item, inventory[item]);
            end while (inventory.next(item));
        end
        $display("");
        
        // 4. Traverse backward
        $display("4. Backward traversal:");
        if (inventory.last(item)) begin
            do begin
                $display("   %s: %0d", item, inventory[item]);
            end while (inventory.prev(item));
        end
        $display("");
        
        // 5. Delete specific entry
        inventory.delete("Banana");
        $display("5. After deleting Banana:");
        $display("   Total items: %0d\n", inventory.num());
        
        // 6. Delete all
        inventory.delete();
        $display("6. After delete():");
        $display("   Total items: %0d", inventory.num());
    end
endmodule
```

**Output:**
```text
=== Associative Array Demo ===

1. Inventory populated
   Total items: 4

2. Apple exists: quantity = 50

3. Forward traversal:
   Apple: 50
   Banana: 30
   Mango: 100
   Orange: 20

4. Backward traversal:
   Orange: 20
   Mango: 100
   Banana: 30
   Apple: 50

5. After deleting Banana:
   Total items: 3

6. After delete():
   Total items: 0
```

### <a name="ch2-queues"></a>2.5 Queues

> **Definition:**  
> A queue is a dynamic, ordered collection that combines the benefits of arrays and linked lists, providing efficient O(1) insertion and deletion operations at both the front and back ends. Declared using the `$` symbol (e.g., `int q[$]`), queues automatically manage memory and can grow or shrink as needed during simulation. They are the go-to data structure for implementing FIFOs, LIFOs (stacks), and any scenario requiring frequent push/pop operations. Queues support indexed access like arrays (`q[0]`), iteration with `foreach`, and specialized methods like `push_front()`, `push_back()`, `pop_front()`, `pop_back()`, `insert()`, and `delete()`. Their versatility makes them indispensable in verification for modeling buffers, transaction queues, and scoreboards.

#### Syntax
```systemverilog
data_type queue_name [$];
```

### Visual: Queue Operations

```mermaid
graph LR
    subgraph "Queue Operations"
    direction LR
    PF[push_front] -->|Insert at front| Q[QUEUE STORAGE]
    PB[push_back] -->|Insert at back| Q
    Q -->|Remove from front| POF[pop_front]
    Q -->|Remove from back| POB[pop_back]
    end
    
    style Q fill:#FFD54F,stroke:#F57C00,stroke-width:4px,color:#000
    style PF fill:#66BB6A,stroke:#2E7D32,stroke-width:3px,color:#FFF
    style PB fill:#66BB6A,stroke:#2E7D32,stroke-width:3px,color:#FFF
    style POF fill:#EF5350,stroke:#C62828,stroke-width:3px,color:#FFF
    style POB fill:#EF5350,stroke:#C62828,stroke-width:3px,color:#FFF
```

#### Queue Methods

| Method | Description | Example |
|:-------|:------------|:--------|
| `size()` | Returns number of elements | `q.size()` |
| `push_front(val)` | Insert at front | `q.push_front(10)` |
| `push_back(val)` | Insert at back | `q.push_back(20)` |
| `pop_front()` | Remove and return front | `val = q.pop_front()` |
| `pop_back()` | Remove and return back | `val = q.pop_back()` |
| `insert(index, val)` | Insert at position | `q.insert(2, 99)` |
| `delete(index)` | Delete at position | `q.delete(1)` |
| `delete()` | Delete all elements | `q.delete()` |

#### Example: Queue Complete Operations

```systemverilog
module queues;
    int q[$];
    int value;
    
    initial begin
        $display("=== Queue Operations Demo ===\n");
        
        // 1. Initialize
        q = {1, 2, 3};
        $display("1. Initial queue: %p\n", q);
        
        // 2. Push operations
        q.push_front(0);
        q.push_back(4);
        $display("2. After push_front(0) and push_back(4):");
        $display("   Queue: %p\n", q);
        
        // 3. Pop operations
        value = q.pop_front();
        $display("3. pop_front() returned: %0d", value);
        $display("   Queue now: %p\n", q);
        
        value = q.pop_back();
        $display("4. pop_back() returned: %0d", value);
        $display("   Queue now: %p\n", q);
        
        // 5. Insert at specific position
        q.insert(1, 99);
        $display("5. After insert(1, 99):");
        $display("   Queue: %p\n", q);
        
        // 6. Delete at specific position
        q.delete(1);
        $display("6. After delete(1):");
        $display("   Queue: %p\n", q);
        
        // 7. Size
        $display("7. Queue size: %0d", q.size());
    end
endmodule
```

**Output:**
```text
=== Queue Operations Demo ===

1. Initial queue: '{1, 2, 3}

2. After push_front(0) and push_back(4):
   Queue: '{0, 1, 2, 3, 4}

3. pop_front() returned: 0
   Queue now: '{1, 2, 3, 4}

4. pop_back() returned: 4
   Queue now: '{1, 2, 3}

5. After insert(1, 99):
   Queue: '{1, 99, 2, 3}

6. After delete(1):
   Queue: '{1, 2, 3}

7. Queue size: 3
```

### <a name="ch2-methods"></a>2.6 Array Methods and Operations

SystemVerilog provides powerful array manipulation methods:

#### Array Reduction Methods

```systemverilog
module array_methods;
    int arr[] = '{10, 20, 30, 40, 50};
    int result;
    
    initial begin
        $display("=== Array Reduction Methods ===");
        $display("Array: %p\n", arr);
        
        // Sum
        result = arr.sum();
        $display("sum():     %0d", result);
        
        // Product
        result = arr.product();
        $display("product(): %0d", result);
        
        // AND
        result = arr.and();
        $display("and():     %0d", result);
        
        // OR
        result = arr.or();
        $display("or():      %0d", result);
        
        // XOR
        result = arr.xor();
        $display("xor():     %0d", result);
    end
endmodule
```

**Output:**
```text
=== Array Reduction Methods ===
Array: '{10, 20, 30, 40, 50}

sum():     150
product(): 12000000
and():     0
or():      62
xor():     48
```

---

<div style="page-break-after: always;"></div>

## <a name="chapter-3"></a>Chapter 3: Strings - Text Processing

### <a name="ch3-basics"></a>3.1 String Basics

> **Definition:**  
> A `string` is a built-in dynamic data type in SystemVerilog that represents variable-length sequences of characters (bytes), providing automatic memory management and resizing capabilities. Unlike Verilog's fixed-width `reg` arrays used for text, SystemVerilog strings behave like strings in high-level programming languages, supporting concatenation, comparison, and manipulation operations natively. Strings offer rich built-in methods for common operations: `.len()` for length, `.toupper()`/`.tolower()` for case conversion, `.substr()` for extraction, and `.getc()`/`.putc()` for character access. They are essential in verification for creating dynamic test names, formatting display messages, parsing text-based protocols, and building flexible testbench infrastructure. The automatic resizing eliminates the need for manual buffer management.

```systemverilog
string s1 = "Hello";
string s2 = "World";
string s3;
```

### <a name="ch3-methods"></a>3.2 String Methods

| Method | Description | Example |
|:-------|:------------|:--------|
| `len()` | Returns string length | `s.len()` |
| `getc(i)` | Returns ASCII value at index | `s.getc(0)` |
| `putc(i, c)` | Sets character at index | `s.putc(0, "H")` |
| `toupper()` | Converts to uppercase | `s.toupper()` |
| `tolower()` | Converts to lowercase | `s.tolower()` |
| `substr(i, j)` | Returns substring | `s.substr(0, 4)` |
| `compare(s2)` | Compares strings | `s1.compare(s2)` |
| `icompare(s2)` | Case-insensitive compare | `s1.icompare(s2)` |

### <a name="ch3-ops"></a>3.3 String Operations

```systemverilog
module string_operations;
    string s1 = "SystemVerilog";
    string s2 = "Verification";
    string s3;
    
    initial begin
        $display("=== String Operations ===\n");
        
        // 1. Concatenation
        s3 = {s1, " ", s2};
        $display("1. Concatenation: %s\n", s3);
        
        // 2. Length
        $display("2. Length of '%s': %0d\n", s1, s1.len());
        
        // 3. Character access
        $display("3. First char of '%s': %c (ASCII: %0d)\n", 
                 s1, s1.getc(0), s1.getc(0));
        
        // 4. Case conversion
        $display("4. Uppercase: %s", s1.toupper());
        $display("   Lowercase: %s\n", s1.tolower());
        
        // 5. Substring
        $display("5. Substring [0:5]: %s\n", s1.substr(0, 5));
        
        // 6. Comparison
        if (s1 == s2)
            $display("6. Strings are equal");
        else
            $display("6. Strings are different\n");
        
        // 7. Search
        s3 = "The quick brown fox";
        $display("7. Original: %s", s3);
        // Note: SystemVerilog doesn't have built-in search,
        // but you can implement it
    end
endmodule
```

**Output:**
```text
=== String Operations ===

1. Concatenation: SystemVerilog Verification

2. Length of 'SystemVerilog': 13

3. First char of 'SystemVerilog': S (ASCII: 83)

4. Uppercase: SYSTEMVERILOG
   Lowercase: systemverilog

5. Substring [0:5]: System

6. Strings are different

7. Original: The quick brown fox
```

---

<div style="page-break-after: always;"></div>

## <a name="chapter-4"></a>Chapter 4: Structures and Unions

### <a name="ch4-struct"></a>4.1 Structure Fundamentals

> **Definition:**  
> A structure (`struct`) is a composite data type that groups multiple variables of potentially different data types under a single unified name, enabling logical organization of related data. Structures can be either **packed** (stored as contiguous bits, allowing vector operations) or **unpacked** (stored with potential padding, like C structs). Packed structures are synthesizable and commonly used for defining register maps, protocol headers, and bus interfaces where bit-level access is required. Unpacked structures are ideal for high-level verification objects like transactions, configurations, and complex data containers. Members are accessed using dot notation (`packet.header`), and structures support nesting, arrays of structures, and typedef aliasing for code reusability.

```systemverilog
struct {
    bit [7:0] header;
    bit [31:0] data;
    bit [7:0] checksum;
} packet;
```

### <a name="ch4-packed"></a>4.2 Packed vs Unpacked Structures

### Visual: Packed vs Unpacked Structures

```mermaid
graph TD
    subgraph "Packed Struct"
    PS[struct packed]
    PS --> PSM[Contiguous Memory]
    PSM --> F1[Field 1: 8 bits]
    PSM --> F2[Field 2: 16 bits]
    PSM --> F3[Field 3: 8 bits]
    end
    
    subgraph "Unpacked Struct"
    US[struct]
    US --> USM[Separate Memory]
    USM --> UF1[Field 1]
    USM --> UF2[Field 2]
    USM --> UF3[Field 3]
    end
    
    style PS fill:#42A5F5,stroke:#1565C0,stroke-width:4px,color:#FFF
    style US fill:#AB47BC,stroke:#6A1B9A,stroke-width:4px,color:#FFF
    style PSM fill:#90CAF9,stroke:#1976D2,stroke-width:2px,color:#000
    style USM fill:#CE93D8,stroke:#8E24AA,stroke-width:2px,color:#000
    style F1 fill:#BBDEFB,stroke:#1976D2,color:#000
    style F2 fill:#BBDEFB,stroke:#1976D2,color:#000
    style F3 fill:#BBDEFB,stroke:#1976D2,color:#000
    style UF1 fill:#E1BEE7,stroke:#8E24AA,color:#000
    style UF2 fill:#E1BEE7,stroke:#8E24AA,color:#000
    style UF3 fill:#E1BEE7,stroke:#8E24AA,color:#000
```

#### Example: Packed Structure

```systemverilog
module packed_struct;
    // Define packed structure
    typedef struct packed {
        bit [7:0] header;
        bit [15:0] address;
        bit [31:0] data;
        bit [7:0] crc;
    } packet_t;
    
    packet_t pkt;
    logic [63:0] raw_bits;
    
    initial begin
        $display("=== Packed Structure ===\n");
        
        // 1. Field access
        pkt.header = 8'hAA;
        pkt.address = 16'h1234;
        pkt.data = 32'hDEADBEEF;
        pkt.crc = 8'h55;
        
        $display("1. Field values:");
        $display("   header:  0x%h", pkt.header);
        $display("   address: 0x%h", pkt.address);
        $display("   data:    0x%h", pkt.data);
        $display("   crc:     0x%h\n", pkt.crc);
        
        // 2. Treat as vector
        raw_bits = pkt;
        $display("2. As 64-bit vector: 0x%h\n", raw_bits);
        
        // 3. Assign from vector
        pkt = 64'hFFFF_FFFF_FFFF_FFFF;
        $display("3. After assigning 64'hFFFF_FFFF_FFFF_FFFF:");
        $display("   header:  0x%h", pkt.header);
        $display("   address: 0x%h", pkt.address);
        $display("   data:    0x%h", pkt.data);
        $display("   crc:     0x%h", pkt.crc);
    end
endmodule
```

**Output:**
```text
=== Packed Structure ===

1. Field values:
   header:  0xaa
   address: 0x1234
   data:    0xdeadbeef
   crc:     0x55

2. As 64-bit vector: 0xaa1234deadbeef55

3. After assigning 64'hFFFF_FFFF_FFFF_FFFF:
   header:  0xff
   address: 0xffff
   data:    0xffffffff
   crc:     0xff
```

### <a name="ch4-union"></a>4.3 Unions

> **Definition:**  
> A union is a special data type where multiple member variables occupy the same memory location, allowing different interpretations of the same underlying bits. At any given time, only one member holds a meaningful value, but you can read the data through any member, enabling powerful type-casting and data reinterpretation capabilities. Unions are particularly useful for viewing the same data in different formats (e.g., a 32-bit word as four bytes or two half-words), implementing variant records, or parsing protocol fields where the same bits represent different meanings based on context. Packed unions ensure all members have the same bit width and are stored contiguously, making them synthesizable. Common use cases include protocol decoders, endianness conversion, and memory-efficient data structures in verification.

```systemverilog
module unions;
    // Define packed union
    typedef union packed {
        bit [31:0] word;
        bit [15:0] half [2];
        bit [7:0] byte [4];
    } data_view_t;
    
    data_view_t view;
    
    initial begin
        $display("=== Union Demo ===\n");
        
        // Assign as word
        view.word = 32'h12345678;
        
        $display("Assigned as word: 0x%h\n", view.word);
        
        // Read as half-words
        $display("Read as half-words:");
        $display("  half[1]: 0x%h", view.half[1]);
        $display("  half[0]: 0x%h\n", view.half[0]);
        
        // Read as bytes
        $display("Read as bytes:");
        foreach(view.byte[i])
            $display("  byte[%0d]: 0x%h", i, view.byte[i]);
    end
endmodule
```

**Output:**
```text
=== Union Demo ===

Assigned as word: 0x12345678

Read as half-words:
  half[1]: 0x1234
  half[0]: 0x5678

Read as bytes:
  byte[0]: 0x12
  byte[1]: 0x34
  byte[2]: 0x56
  byte[3]: 0x78
```

### <a name="ch4-nested"></a>4.4 Nested Structures

```systemverilog
module nested_struct;
    typedef struct packed {
        bit [3:0] version;
        bit [3:0] ihl;
    } ip_header_t;
    
    typedef struct packed {
        ip_header_t header;
        bit [15:0] length;
        bit [31:0] src_addr;
        bit [31:0] dst_addr;
    } ip_packet_t;
    
    ip_packet_t pkt;
    
    initial begin
        $display("=== Nested Structure ===\n");
        
        pkt.header.version = 4;
        pkt.header.ihl = 5;
        pkt.length = 16'd1500;
        pkt.src_addr = 32'hC0A80001;  // 192.168.0.1
        pkt.dst_addr = 32'hC0A800FE;  // 192.168.0.254
        
        $display("IP Packet:");
        $display("  Version: %0d", pkt.header.version);
        $display("  IHL: %0d", pkt.header.ihl);
        $display("  Length: %0d", pkt.length);
        $display("  Source: 0x%h", pkt.src_addr);
        $display("  Dest: 0x%h", pkt.dst_addr);
    end
endmodule
```

---

<div style="page-break-after: always;"></div>

## <a name="chapter-5"></a>Chapter 5: Enumerations

### <a name="ch5-basics"></a>5.1 Enumeration Basics

> **Definition:**  
> An enumeration (`enum`) is a user-defined data type that creates a set of named symbolic constants, replacing magic numbers with meaningful identifiers and providing strong type checking. Enums are essential for FSM (Finite State Machine) design, opcodes, protocol states, and any scenario requiring a fixed set of named values. SystemVerilog enums offer powerful features: automatic value assignment, explicit value specification, type safety (preventing invalid assignments), and built-in methods (`.name()` for string conversion, `.next()`/`.prev()` for iteration, `.first()`/`.last()` for bounds). Enums significantly improve code readability, debuggability (waveforms show "IDLE" instead of "2'b00"), and maintainability. They can be based on any integral type (`logic [1:0]`, `int`, etc.) and are strongly recommended over `parameter` for state definitions.

```systemverilog
typedef enum {IDLE, ACTIVE, DONE} state_t;
```

### <a name="ch5-methods"></a>5.2 Enumeration Methods

| Method | Description | Return |
|:-------|:------------|:-------|
| `first()` | First value in enum | enum value |
| `last()` | Last value in enum | enum value |
| `next()` | Next value | enum value |
| `prev()` | Previous value | enum value |
| `num()` | Number of elements | int |
| `name()` | String name of value | string |

### <a name="ch5-fsm"></a>5.3 FSM Design with Enums

```systemverilog
module fsm_with_enum;
    // Define state enum
    typedef enum logic [1:0] {
        IDLE  = 2'b00,
        SETUP = 2'b01,
        RUN   = 2'b10,
        DONE  = 2'b11
    } state_t;
    
    state_t current_state, next_state;
    
    initial begin
        $display("=== FSM with Enumerations ===\n");
        
        current_state = IDLE;
        
        // 1. Display current state
        $display("1. Current state: %s (value: %b)", 
                 current_state.name(), current_state);
        
        // 2. Iterate through states
        $display("\n2. All states:");
        current_state = current_state.first();
        do begin
            $display("   %s = %b", current_state.name(), current_state);
            current_state = current_state.next();
        end while (current_state != current_state.first());
        
        // 3. Number of states
        $display("\n3. Total states: %0d", current_state.num());
    end
endmodule
```

**Output:**
```text
=== FSM with Enumerations ===

1. Current state: IDLE (value: 00)

2. All states:
   IDLE = 00
   SETUP = 01
   RUN = 10
   DONE = 11

3. Total states: 4
```

---

<div style="page-break-after: always;"></div>

## <a name="chapter-6"></a>Chapter 6: User-Defined Types

### <a name="ch6-typedef"></a>6.1 Typedef Fundamentals

> **Definition:**  
> `typedef` is a powerful language construct that creates a user-defined alias (alternative name) for an existing data type, enhancing code abstraction, readability, and maintainability. It doesn't create a new type but provides a more meaningful or concise name for complex type declarations. Typedefs are invaluable for defining reusable types like `addr_t` for addresses, `data_t` for data buses, or `transaction_t` for complex structures, allowing changes to the underlying type definition in a single location. They support aliasing of all SystemVerilog types: basic types, arrays, structures, enums, and even function prototypes. Common naming convention uses `_t` suffix (e.g., `packet_t`, `state_t`) to clearly identify user-defined types, improving code documentation and reducing errors from type mismatches.

```systemverilog
typedef bit [31:0] word_t;
typedef bit [7:0] byte_t;
```

### <a name="ch6-complex"></a>6.2 Complex Type Definitions

```systemverilog
module typedef_examples;
    // Basic typedefs
    typedef bit [31:0] addr_t;
    typedef bit [63:0] data_t;
    
    // Array typedef
    typedef byte mem_t [256];
    
    // Struct typedef
    typedef struct packed {
        addr_t address;
        data_t data;
        bit read_write;
    } transaction_t;
    
    // Usage
    addr_t start_addr, end_addr;
    mem_t memory;
    transaction_t trans;
    
    initial begin
        $display("=== Typedef Usage ===\n");
        
        start_addr = 32'h1000;
        end_addr = 32'h2000;
        
        trans.address = start_addr;
        trans.data = 64'hDEADBEEF_CAFEBABE;
        trans.read_write = 1'b1;
        
        $display("Transaction:");
        $display("  Address: 0x%h", trans.address);
        $display("  Data: 0x%h", trans.data);
        $display("  R/W: %b", trans.read_write);
    end
endmodule
```

---

<div style="page-break-after: always;"></div>

## <a name="chapter-7"></a>Chapter 7: Advanced Topics

### <a name="ch7-casting"></a>7.1 Type Casting

```systemverilog
module type_casting;
    byte signed_val;
    bit [7:0] unsigned_val;
    int integer_val;
    
    initial begin
        $display("=== Type Casting ===\n");
        
        // Signed to unsigned
        signed_val = -10;
        unsigned_val = unsigned'(signed_val);
        $display("Signed -10 as unsigned: %0d", unsigned_val);
        
        // Static cast
        integer_val = int'(8'hFF);
        $display("8'hFF as int: %0d", integer_val);
    end
endmodule
```

### <a name="ch7-memory"></a>7.2 Memory Management

Best practices for memory-efficient code:

1.  Use 2-state types in testbenches
2.  Use dynamic arrays for variable-size data
3.  Use associative arrays for sparse data
4.  Delete unused dynamic arrays

### <a name="ch7-perf"></a>7.3 Performance Considerations

| Type | Memory | Speed | Use Case |
|:-----|:-------|:------|:---------|
| 2-State | Low | Fast | Testbench |
| 4-State | High | Slower | RTL |
| Dynamic | Variable | Medium | Variable data |
| Associative | Sparse | Slow | Large address space |
| Queue | Variable | Fast | FIFO/LIFO |

---

<div style="page-break-after: always;"></div>

## <a name="chapter-8"></a>Chapter 8: Interview Preparation

### <a name="ch8-fund"></a>8.1 Fundamental Questions

**Q1: What is the difference between `logic` and `wire`?**

**A:** 
*   `wire` is a Verilog net type that must be driven by continuous assignment or module output
*   `logic` is a SystemVerilog variable type that can be driven by procedural blocks OR continuous assignment (but not both)
*   `logic` is 4-state like `wire`
*   `logic` can replace `reg` in most cases

**Q2: Explain packed vs unpacked arrays.**

**A:**
*   **Packed**: Dimensions before name `bit [7:0] data`. Stored as contiguous bits. Can be used in arithmetic.
*   **Unpacked**: Dimensions after name `bit data [8]`. Stored as separate elements. Cannot be used as single vector.

**Q3: When would you use a queue instead of a dynamic array?**

**A:**
*   Use **queue** when frequently adding/removing elements from ends (FIFO/LIFO operations)
*   Use **dynamic array** when size is set once and random access is primary operation
*   Queues have better performance for push/pop operations

**Q4: What happens when you assign X/Z to a 2-state variable?**

**A:** X and Z are converted to 0. This can hide bugs where X-propagation should be caught.

**Q5: Explain the difference between packed and unpacked structures.**

**A:**
*   **Packed struct**: Stored as contiguous bits. Can be assigned to/from vectors. Used for hardware modeling.
*   **Unpacked struct**: Fields stored separately. Cannot be treated as vector. Used for software-like data structures.

**Q6: How does an associative array save memory?**

**A:** It only allocates memory for indices that are actually written to, making it ideal for modeling large, sparse address spaces like 64-bit memory.

**Q7: What is the default value for 2-state and 4-state variables?**

**A:**
*   **4-state types** (`logic`, `reg`, `integer`): Default to **X** (unknown)
*   **2-state types** (`bit`, `int`, `byte`): Default to **0**

**Q8: Can you use a `logic` variable in both procedural and continuous assignments?**

**A:** No. A `logic` variable can be driven by either procedural blocks (`always`, `initial`) OR continuous assignment (`assign`), but **not both simultaneously**. Attempting to do so will cause a multiple driver error.

**Q9: What is the difference between `byte` and `bit [7:0]`?**

**A:**
*   `byte`: 8-bit **signed** 2-state type (range: -128 to 127)
*   `bit [7:0]`: 8-bit **unsigned** 2-state type (range: 0 to 255)

**Q10: How do you resize a dynamic array while preserving existing data?**

**A:** Use `new[new_size](old_array)`:
```systemverilog
int dyn[] = new[5];
dyn = new[10](dyn);  // Resize to 10, copy old 5 elements
```

### <a name="ch8-adv"></a>8.2 Advanced Questions

**Q11: What are the key differences between `reg` and `logic`?**

**A:**
*   `reg` is a Verilog keyword; `logic` is SystemVerilog
*   `reg` can only be driven by procedural blocks
*   `logic` can be driven by procedural blocks OR `assign` (but not both)
*   `logic` is the recommended replacement for `reg` in SystemVerilog

**Q12: Explain the difference between `foreach` and `for` loops for arrays.**

**A:**
*   **`foreach`**: Automatically iterates through all array indices. No need to specify bounds. Works with all array types.
*   **`for`**: Manual loop control. Requires explicit index management. More flexible but error-prone.

Example:
```systemverilog
int arr[5];
foreach(arr[i]) arr[i] = i;  // Automatic bounds
for(int i=0; i<5; i++) arr[i] = i;  // Manual bounds
```

**Q13: What is a union and when would you use it?**

**A:** A union allows multiple variables to share the same memory location. Use cases:
*   **Data type conversion**: View same data in different formats (e.g., int as bytes)
*   **Memory optimization**: When only one member is active at a time
*   **Protocol parsing**: Interpret raw data as structured fields

**Q14: How do associative array methods `first()`, `next()`, `last()`, and `prev()` work?**

**A:**
*   `first(ref index)`: Sets `index` to first key, returns 1 if exists, 0 if empty
*   `next(ref index)`: Sets `index` to next key after current, returns 1 if exists
*   `last(ref index)`: Sets `index` to last key
*   `prev(ref index)`: Sets `index` to previous key

Used for traversing associative arrays in order.

**Q15: What is the difference between `string` and `bit [N:0]` for text storage?**

**A:**
*   **`string`**: Dynamic length, automatic resizing, built-in methods (`.len()`, `.toupper()`), easier manipulation
*   **`bit [N:0]`**: Fixed length, manual management, no built-in string methods, more memory efficient for fixed-size text

**Q16: Explain enum methods: `.name()`, `.next()`, `.prev()`, `.first()`, `.last()`**

**A:**
*   `.name()`: Returns string representation of enum value (e.g., "IDLE")
*   `.next()`: Returns next enum value in sequence
*   `.prev()`: Returns previous enum value
*   `.first()`: Returns first enum value
*   `.last()`: Returns last enum value
*   `.num()`: Returns total number of enum values

**Q17: What happens if you don't allocate a dynamic array before accessing it?**

**A:** Runtime error. The array pointer is NULL, and accessing `arr[0]` will cause a simulation error. Always allocate with `new[]` before use.

**Q18: How do you delete a specific entry from an associative array?**

**A:** Use `.delete(key)`:
```systemverilog
int aa[string];
aa["key1"] = 10;
aa.delete("key1");  // Deletes specific entry
aa.delete();        // Deletes all entries
```

**Q19: What is the advantage of using `typedef` for complex types?**

**A:**
*   **Readability**: `transaction_t` is clearer than `struct packed {bit[7:0] addr; ...}`
*   **Maintainability**: Change definition in one place, affects all uses
*   **Reusability**: Share type definitions across modules
*   **Abstraction**: Hide implementation details

**Q20: Explain the difference between queue methods `push_front()` vs `push_back()` and `pop_front()` vs `pop_back()`.**

**A:**
*   `push_front(val)`: Insert element at the **beginning** (index 0)
*   `push_back(val)`: Insert element at the **end** (last index)
*   `pop_front()`: Remove and return element from **beginning**
*   `pop_back()`: Remove and return element from **end**

This allows queues to function as both FIFO (push_back + pop_front) and LIFO/stack (push_back + pop_back).

### <a name="ch8-code"></a>8.3 Coding Challenges

**Challenge 1: Implement a FIFO using a queue**

```systemverilog
module fifo #(parameter DEPTH = 8);
    int queue[$];
    
    function void push(int data);
        if (queue.size() < DEPTH)
            queue.push_back(data);
        else
            $display("FIFO Full!");
    endfunction
    
    function int pop();
        if (queue.size() > 0)
            return queue.pop_front();
        else begin
            $display("FIFO Empty!");
            return -1;
        end
    endfunction
    
    function bit is_full();
        return (queue.size() == DEPTH);
    endfunction
    
    function bit is_empty();
        return (queue.size() == 0);
    endfunction
endmodule
```

**Challenge 2: Implement a sparse memory model using associative arrays**

```systemverilog
module sparse_memory;
    bit [7:0] mem [bit[31:0]];  // Sparse 32-bit address space
    
    function void write(bit [31:0] addr, bit [7:0] data);
        mem[addr] = data;
        $display("Write: addr=0x%h, data=0x%h", addr, data);
    endfunction
    
    function bit [7:0] read(bit [31:0] addr);
        if (mem.exists(addr))
            return mem[addr];
        else begin
            $display("Read from uninitialized address 0x%h", addr);
            return 8'hXX;
        end
    endfunction
    
    function int get_usage();
        return mem.num();  // Returns only allocated addresses
    endfunction
endmodule
```

**Challenge 3: Create a parameterized stack using a queue**

```systemverilog
module stack #(parameter WIDTH = 32, DEPTH = 16);
    bit [WIDTH-1:0] stack_data [$];
    
    function void push(bit [WIDTH-1:0] data);
        if (stack_data.size() < DEPTH) begin
            stack_data.push_back(data);
            $display("Pushed: 0x%h, Size: %0d", data, stack_data.size());
        end else
            $display("Stack Overflow!");
    endfunction
    
    function bit [WIDTH-1:0] pop();
        if (stack_data.size() > 0) begin
            bit [WIDTH-1:0] data = stack_data.pop_back();
            $display("Popped: 0x%h, Size: %0d", data, stack_data.size());
            return data;
        end else begin
            $display("Stack Underflow!");
            return '0;
        end
    endfunction
    
    function bit [WIDTH-1:0] peek();
        if (stack_data.size() > 0)
            return stack_data[$];  // Last element
        else
            return '0;
    endfunction
endmodule
```


---

<div style="page-break-after: always;"></div>

## <a name="appendix-a"></a>Appendix A: Quick Reference

### Data Type Summary

| Category | Types | Size | States | Default |
|:---------|:------|:-----|:-------|:--------|
| 4-State | logic, reg, integer, time | Variable | 0,1,X,Z | X |
| 2-State | bit, byte, int, longint | Variable | 0,1 | 0 |
| Arrays | Packed, Unpacked, Dynamic, Assoc, Queue | Variable | - | - |
| Text | string | Dynamic | - | "" |
| User | struct, union, enum, typedef | Variable | - | - |

---

## <a name="appendix-b"></a>Appendix B: Common Pitfalls

### Pitfall 1: Using bit for RTL signals
**Wrong:**
```systemverilog
module dut(input bit clk, input bit rst_n);
```

**Correct:**
```systemverilog
module dut(input logic clk, input logic rst_n);
```

### Pitfall 2: Not checking array bounds
**Wrong:**
```systemverilog
int arr[10];
arr[15] = 100;  // Out of bounds!
```

**Correct:**
```systemverilog
int arr[10];
if (index < arr.size())
    arr[index] = 100;
```

### Pitfall 3: Forgetting to allocate dynamic arrays
**Wrong:**
```systemverilog
int dyn[];
dyn[0] = 10;  // ERROR: Not allocated!
```

**Correct:**
```systemverilog
int dyn[];
dyn = new[5];
dyn[0] = 10;
```

---

