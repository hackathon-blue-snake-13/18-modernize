# COBOL Student Account Management System - Documentation

## Overview

This documentation covers the COBOL-based Student Account Management System. The system provides core functionality for managing student account balances, including viewing balances, crediting accounts, and debiting accounts with built-in validation.

## Project Structure

```
/src/cobol/
├── main.cob          # Main entry point and user interface
├── data.cob          # Data persistence layer
└── operations.cob    # Business logic for account operations
```

---

## COBOL Files

### 1. **main.cob** - Main Program Entry Point

**Program ID:** `MainProgram`

**Purpose:**
This is the primary entry point of the account management system. It provides an interactive command-line menu system that allows users to perform various account operations.

**Key Functions:**

- **Menu Display**: Presents a user-friendly menu with four options:
  - Option 1: View Balance
  - Option 2: Credit Account
  - Option 3: Debit Account
  - Option 4: Exit Program
  
- **User Input Processing**: Accepts numeric user input (1-4) and routes to appropriate operations

- **Program Loop**: Maintains a continuous loop until the user selects the exit option

**Data Elements:**

| Variable | Type | Purpose |
|----------|------|---------|
| `USER-CHOICE` | Numeric (PIC 9) | Stores the user's menu selection |
| `CONTINUE-FLAG` | Alphanumeric (PIC X(3)) | Controls the main program loop ('YES'/'NO') |

**Business Rules:**

- Input validation: Only accepts choices 1-4; displays error message for invalid selections
- Program continues until user explicitly selects option 4 (Exit)
- Displays goodbye message before termination

**Program Flow:**
1. Display menu options
2. Accept user choice
3. Evaluate choice using EVALUATE statement:
   - `1` → Call Operations program with 'TOTAL' action
   - `2` → Call Operations program with 'CREDIT' action
   - `3` → Call Operations program with 'DEBIT' action
   - `4` → Set CONTINUE-FLAG to 'NO' and exit
   - Other → Display invalid choice message
4. Repeat until user chooses to exit

---

### 2. **data.cob** - Data Persistence Layer

**Program ID:** `DataProgram`

**Purpose:**
This module serves as the data persistence layer for the account management system. It manages the storage and retrieval of account balance information using COBOL's WORKING-STORAGE section.

**Key Functions:**

- **READ Operation**: Retrieves the current account balance from persistent storage
- **WRITE Operation**: Updates the account balance in persistent storage
- **Balance Management**: Maintains account balance state across program calls

**Data Elements:**

| Variable | Type | Initial Value | Purpose |
|----------|------|---------------|---------|
| `STORAGE-BALANCE` | Numeric (PIC 9(6)V99) | 1000.00 | Stores the persistent account balance |
| `OPERATION-TYPE` | Alphanumeric (PIC X(6)) | Varies | Specifies the operation (READ/WRITE) |
| `PASSED-OPERATION` | Alphanumeric (PIC X(6)) | From caller | Linkage section: operation type |
| `BALANCE` | Numeric (PIC 9(6)V99) | From caller | Linkage section: balance value |

**Business Rules:**

- Initial account balance is set to $1000.00
- Supports only two operations: READ and WRITE
- READ operation: Returns current balance without modification
- WRITE operation: Updates stored balance with new value
- Uses LINKAGE SECTION for inter-program communication

**Program Flow:**
1. Receive operation type and balance value via LINKAGE SECTION
2. IF operation is 'READ':
   - Copy STORAGE-BALANCE to output BALANCE variable
3. ELSE IF operation is 'WRITE':
   - Copy input BALANCE to STORAGE-BALANCE
4. Return control to calling program

**Data Format:**
- **STORAGE-BALANCE**: 6 digits before decimal point + 2 digits after (maximum: 999,999.99)

---

### 3. **operations.cob** - Business Logic and Account Operations

**Program ID:** `Operations`

**Purpose:**
This module encapsulates the core business logic for account operations. It handles the three main account management functions: balance inquiry, credit (deposit), and debit (withdrawal) operations, with appropriate validation and error handling.

**Key Functions:**

#### **TOTAL (View Balance)**
- Calls DataProgram to retrieve current balance
- Displays balance to user
- No balance modification

#### **CREDIT (Deposit Funds)**
- Prompts user to enter credit amount
- Retrieves current balance from DataProgram
- Adds credit amount to current balance
- Updates balance in DataProgram
- Displays new balance to user
- No validation restrictions on credit amount (can add any positive amount)

#### **DEBIT (Withdraw Funds)**
- Prompts user to enter debit amount
- Retrieves current balance from DataProgram
- **Validates** that account has sufficient funds (balance >= debit amount)
- If funds available: Subtracts amount and updates balance
- If insufficient funds: Displays error message and prevents transaction
- Displays new balance only if transaction succeeds

**Data Elements:**

| Variable | Type | Purpose |
|----------|------|---------|
| `OPERATION-TYPE` | Alphanumeric (PIC X(6)) | Specifies the operation: 'TOTAL', 'CREDIT', or 'DEBIT' |
| `AMOUNT` | Numeric (PIC 9(6)V99) | Stores transaction amount entered by user |
| `FINAL-BALANCE` | Numeric (PIC 9(6)V99) | Current account balance (initial: 1000.00) |
| `PASSED-OPERATION` | Alphanumeric (PIC X(6)) | Linkage section: operation type from caller |

**Business Rules:**

1. **Balance Inquiry Rules:**
   - Operation: `TOTAL`
   - Action: Retrieve and display current balance without modification

2. **Credit (Deposit) Rules:**
   - Operation: `CREDIT`
   - Action: Increase account balance by specified amount
   - Validation: None (any amount can be credited)
   - Response: Confirm transaction and display new balance

3. **Debit (Withdrawal) Rules:**
   - Operation: `DEBIT`
   - Action: Decrease account balance by specified amount
   - **Critical Validation**: Account must have sufficient funds
   - Insufficient Funds Handling: Prevent transaction and display "Insufficient funds for this debit." message
   - Response: Confirm transaction and display new balance only if successful

4. **Data Validation:**
   - Amount input must be numeric
   - Debit amounts must not exceed current balance

**Program Flow:**

```
1. Receive PASSED-OPERATION parameter
2. EVALUATE OPERATION-TYPE:
   
   WHEN 'TOTAL ' (View Balance):
      a. Call DataProgram with 'READ' operation
      b. Display "Current balance: " + FINAL-BALANCE
      c. Return
   
   WHEN 'CREDIT' (Deposit):
      a. Display "Enter credit amount: "
      b. Accept AMOUNT from user
      c. Call DataProgram with 'READ' operation
      d. ADD AMOUNT TO FINAL-BALANCE
      e. Call DataProgram with 'WRITE' operation
      f. Display "Amount credited. New balance: " + FINAL-BALANCE
      g. Return
   
   WHEN 'DEBIT ' (Withdraw):
      a. Display "Enter debit amount: "
      b. Accept AMOUNT from user
      c. Call DataProgram with 'READ' operation
      d. IF FINAL-BALANCE >= AMOUNT:
         - SUBTRACT AMOUNT FROM FINAL-BALANCE
         - Call DataProgram with 'WRITE' operation
         - Display "Amount debited. New balance: " + FINAL-BALANCE
      e. ELSE:
         - Display "Insufficient funds for this debit."
      f. Return
   
3. GOBACK to calling program
```

---

## System Integration Flow

```
┌─────────────────────────────────────────────────────────────┐
│                      MainProgram                            │
│                   (main.cob)                                │
│         User Interface & Menu System                        │
└────────────────────┬────────────────────────────────────────┘
                     │
                     │ CALL Operations
                     │ (Operation Type)
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                    Operations                               │
│                   (operations.cob)                          │
│       Business Logic Layer - Account Management            │
└────────────────────┬────────────────────────────────────────┘
                     │
                     │ CALL DataProgram
                     │ (READ/WRITE, Balance)
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                   DataProgram                               │
│                   (data.cob)                                │
│          Data Persistence Layer - Balance Storage           │
└─────────────────────────────────────────────────────────────┘
```

---

## Student Account Business Rules Summary

### Account Initialization
- All new student accounts are initialized with a balance of **$1,000.00**

### Transaction Rules

| Transaction Type | Rules | Restrictions |
|------------------|-------|--------------|
| **View Balance (TOTAL)** | Display current balance | None |
| **Credit (Deposit)** | Add funds to account | None - any amount accepted |
| **Debit (Withdrawal)** | Subtract funds from account | **Must have sufficient balance** |

### Validation & Error Handling
1. **Insufficient Funds Check**: All debit transactions are validated before processing
2. **Failed Debit Handling**: Transaction is rejected with message; balance remains unchanged
3. **Input Validation**: User menu choices restricted to valid options (1-4)

### Data Integrity
- Balance is stored in WORKING-STORAGE with format: 9(6)V99 (up to 999,999.99)
- Balance persists across program calls within the same execution session
- Decimal precision: 2 decimal places (cents)

---

## Technical Notes

### COBOL Divisions Used
- **IDENTIFICATION DIVISION**: Program identification
- **DATA DIVISION**: Working storage and linkage sections for data
- **PROCEDURE DIVISION**: Program logic and control flow

### Inter-Program Communication
- Uses LINKAGE SECTION for parameter passing between programs
- Programs communicate via CALL statements with USING clause

### Key COBOL Statements
- `EVALUATE` - Multi-way branching for menu selection
- `CALL ... USING` - Inter-program communication
- `PERFORM UNTIL` - Loop control in main menu
- `IF...ELSE IF...END-IF` - Conditional logic for operations
- `ADD`/`SUBTRACT` - Arithmetic operations on balances
- `GOBACK` - Return to calling program

---

## Future Enhancement Opportunities

1. **Account Types**: Support different account types (checking, savings, etc.)
2. **Transaction History**: Log all transactions with timestamps
3. **Interest Calculation**: Implement interest accrual for savings accounts
4. **Multiple Student Accounts**: Support managing multiple student accounts
5. **Database Integration**: Replace WORKING-STORAGE with database persistence
6. **Audit Trail**: Implement logging for compliance and auditing
7. **Overdraft Protection**: Allow configurable overdraft limits
8. **Student ID Association**: Link accounts to student identifiers

---

## Testing Checklist

- [ ] Menu displays correctly and accepts valid input (1-4)
- [ ] Invalid menu choices (< 1 or > 4) show error message
- [ ] View Balance displays correct initial balance (1000.00)
- [ ] Credit operation increases balance correctly
- [ ] Debit operation decreases balance when funds available
- [ ] Debit operation rejects when insufficient funds
- [ ] Exit option terminates program cleanly
- [ ] Balance persists across multiple operations
- [ ] Decimal values handled correctly (cents)

---

## Data Flow Sequence Diagrams

### Overall System Flow

```mermaid
sequenceDiagram
    actor User
    participant Main as MainProgram<br/>(main.cob)
    participant Ops as Operations<br/>(operations.cob)
    participant Data as DataProgram<br/>(data.cob)
    
    User->>Main: Select Menu Option (1-4)
    Main->>Main: Validate Choice
    
    alt Choice = 1 (View Balance)
        Main->>Ops: CALL 'Operations' USING 'TOTAL '
        Ops->>Data: CALL 'DataProgram' USING 'READ', Balance
        Data->>Data: Retrieve STORAGE-BALANCE
        Data-->>Ops: Return Current Balance
        Ops->>User: Display "Current balance: [amount]"
        Ops-->>Main: GOBACK
    
    else Choice = 2 (Credit Account)
        Main->>Ops: CALL 'Operations' USING 'CREDIT'
        Ops->>User: Display "Enter credit amount: "
        User->>Ops: Enter Amount
        Ops->>Data: CALL 'DataProgram' USING 'READ', Balance
        Data-->>Ops: Return Current Balance
        Ops->>Ops: ADD Amount TO Balance
        Ops->>Data: CALL 'DataProgram' USING 'WRITE', New Balance
        Data->>Data: Update STORAGE-BALANCE
        Data-->>Ops: Confirm Write
        Ops->>User: Display "Amount credited. New balance: [amount]"
        Ops-->>Main: GOBACK
    
    else Choice = 3 (Debit Account)
        Main->>Ops: CALL 'Operations' USING 'DEBIT '
        Ops->>User: Display "Enter debit amount: "
        User->>Ops: Enter Amount
        Ops->>Data: CALL 'DataProgram' USING 'READ', Balance
        Data-->>Ops: Return Current Balance
        
        alt Balance >= Amount
            Ops->>Ops: SUBTRACT Amount FROM Balance
            Ops->>Data: CALL 'DataProgram' USING 'WRITE', New Balance
            Data->>Data: Update STORAGE-BALANCE
            Data-->>Ops: Confirm Write
            Ops->>User: Display "Amount debited. New balance: [amount]"
        else Balance < Amount
            Ops->>User: Display "Insufficient funds for this debit."
        end
        Ops-->>Main: GOBACK
    
    else Choice = 4 (Exit)
        Main->>Main: Set CONTINUE-FLAG = 'NO'
        Main->>User: Display "Exiting the program. Goodbye!"
        Main->>Main: STOP RUN
    end
    
    Main->>Main: Loop Back to Menu (unless Exit)
```

### View Balance (TOTAL) Flow in Detail

```mermaid
sequenceDiagram
    actor User
    participant Main as MainProgram
    participant Ops as Operations
    participant Data as DataProgram
    participant Store as Working Storage<br/>(STORAGE-BALANCE)
    
    User->>Main: Selects Option 1
    Main->>Ops: CALL with 'TOTAL ' parameter
    activate Ops
    
    Ops->>Ops: Move 'TOTAL ' to OPERATION-TYPE
    Ops->>Ops: Evaluate OPERATION-TYPE
    
    Ops->>Data: CALL 'DataProgram' USING 'READ', FINAL-BALANCE
    activate Data
    
    Data->>Store: Read STORAGE-BALANCE (1000.00)
    Data->>Data: Move STORAGE-BALANCE to BALANCE parameter
    Data-->>Ops: Return BALANCE value
    deactivate Data
    
    Ops->>Ops: Store returned value in FINAL-BALANCE
    Ops->>User: Display current balance
    User-->>Ops: Receives "Current balance: 1000.00"
    
    Ops-->>Main: GOBACK
    deactivate Ops
    
    Main->>Main: Resume main menu loop
```

### Credit Account (CREDIT) Flow in Detail

```mermaid
sequenceDiagram
    actor User
    participant Main as MainProgram
    participant Ops as Operations
    participant Data as DataProgram
    participant Store as Working Storage<br/>(STORAGE-BALANCE)
    
    User->>Main: Selects Option 2
    Main->>Ops: CALL with 'CREDIT' parameter
    activate Ops
    
    Ops->>Ops: Move 'CREDIT' to OPERATION-TYPE
    Ops->>Ops: Evaluate OPERATION-TYPE
    
    Ops->>User: Display "Enter credit amount: "
    User->>Ops: Enters AMOUNT (e.g., 500.00)
    
    Ops->>Data: CALL 'DataProgram' USING 'READ', FINAL-BALANCE
    activate Data
    Data->>Store: Read STORAGE-BALANCE (1000.00)
    Data-->>Ops: Return 1000.00
    deactivate Data
    
    Ops->>Ops: ADD 500.00 TO FINAL-BALANCE<br/>(FINAL-BALANCE = 1500.00)
    
    Ops->>Data: CALL 'DataProgram' USING 'WRITE', FINAL-BALANCE
    activate Data
    Data->>Store: Write 1500.00 to STORAGE-BALANCE
    Data-->>Ops: Confirm write complete
    deactivate Data
    
    Ops->>User: Display "Amount credited.<br/>New balance: 1500.00"
    
    Ops-->>Main: GOBACK
    deactivate Ops
    
    Main->>Main: Resume main menu loop
```

### Debit Account (DEBIT) Flow with Validation

```mermaid
sequenceDiagram
    actor User
    participant Main as MainProgram
    participant Ops as Operations
    participant Data as DataProgram
    participant Store as Working Storage<br/>(STORAGE-BALANCE)
    
    User->>Main: Selects Option 3
    Main->>Ops: CALL with 'DEBIT ' parameter
    activate Ops
    
    Ops->>Ops: Move 'DEBIT ' to OPERATION-TYPE
    Ops->>Ops: Evaluate OPERATION-TYPE
    
    Ops->>User: Display "Enter debit amount: "
    User->>Ops: Enters AMOUNT (e.g., 300.00)
    
    Ops->>Data: CALL 'DataProgram' USING 'READ', FINAL-BALANCE
    activate Data
    Data->>Store: Read STORAGE-BALANCE (1500.00)
    Data-->>Ops: Return 1500.00
    deactivate Data
    
    Ops->>Ops: IF FINAL-BALANCE >= AMOUNT
    
    alt Sufficient Funds (1500.00 >= 300.00)
        Ops->>Ops: SUBTRACT 300.00 FROM FINAL-BALANCE<br/>(FINAL-BALANCE = 1200.00)
        
        Ops->>Data: CALL 'DataProgram' USING 'WRITE', FINAL-BALANCE
        activate Data
        Data->>Store: Write 1200.00 to STORAGE-BALANCE
        Data-->>Ops: Confirm write complete
        deactivate Data
        
        Ops->>User: Display "Amount debited.<br/>New balance: 1200.00"
    
    else Insufficient Funds
        Ops->>User: Display "Insufficient funds for this debit."
        Note over Store: STORAGE-BALANCE remains unchanged
    end
    
    Ops-->>Main: GOBACK
    deactivate Ops
    
    Main->>Main: Resume main menu loop
```

### Data Model and Storage

```mermaid
graph TD
    A["Working Storage<br/>in DataProgram"] -->|Contains| B["STORAGE-BALANCE<br/>PIC 9(6)V99<br/>Initial: 1000.00"]
    
    C["Operations Program"] -->|READ| A
    C -->|WRITE| A
    
    D["MainProgram"] -->|CALL| C
    
    E["User"] -->|Menu Input| D
    E -->|View Balance| F["Display Balance"]
    E -->|Credit Amount| G["Add Funds"]
    E -->|Debit Amount| H["Withdraw Funds<br/>with Validation"]
    
    F --> C
    G --> C
    H --> C
    
    C -->|Retrieve Current Balance| A
    C -->|Update Balance| A
    
    style B fill:#e1f5ff
    style A fill:#b3e5fc
    style C fill:#fff3e0
    style D fill:#fce4ec
```

---

**Last Updated:** December 2024
**Documentation Version:** 1.0
