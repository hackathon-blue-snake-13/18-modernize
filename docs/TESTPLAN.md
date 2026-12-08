# Test Plan - COBOL Student Account Management System

**Project:** Student Account Management System  
**Version:** 1.0  
**Date:** December 2024  
**Prepared for:** Business Stakeholders & Development Team  

## Overview

This test plan documents comprehensive test cases for the COBOL Student Account Management System. These test cases validate all business logic, functional requirements, and edge cases. This plan serves as the basis for future unit and integration testing during the Node.js migration.

---

## Test Case Summary

| Test Category | Count | Purpose |
|---------------|-------|---------|
| Account Initialization | 1 | Verify starting account state |
| View Balance | 3 | Verify balance retrieval functionality |
| Credit Operations | 4 | Verify deposit functionality |
| Debit Operations | 6 | Verify withdrawal and validation logic |
| Input Validation | 3 | Verify error handling |
| Data Persistence | 2 | Verify balance persistence across operations |
| Integration | 2 | Verify multi-operation workflows |
| **Total** | **21** | **Complete coverage of business logic** |

---

## Detailed Test Cases

### Account Initialization Tests

| Test Case ID | TC-INIT-001 |
|--------------|-------------|
| **Test Case Description** | Verify account initializes with correct starting balance |
| **Pre-conditions** | Application started fresh for first time |
| **Test Steps** | 1. Launch application<br/>2. Select Menu Option 1 (View Balance)<br/>3. Observe displayed balance |
| **Expected Result** | Account balance displays as 1000.00 (formatted as 001000.00) |
| **Actual Result** | _____________________ |
| **Status (Pass/Fail)** | _____ |
| **Comments** | Verify exact initial balance matches business requirement |

---

### View Balance Tests

| Test Case ID | TC-VIEW-001 |
|--------------|-------------|
| **Test Case Description** | View balance after account initialization (no transactions) |
| **Pre-conditions** | 1. Application launched<br/>2. No prior transactions executed |
| **Test Steps** | 1. Select Menu Option 1 (View Balance)<br/>2. Record displayed balance<br/>3. Select Menu Option 4 (Exit) |
| **Expected Result** | 1. Display message: "Current balance: 001000.00"<br/>2. Menu returns for next operation |
| **Actual Result** | _____________________ |
| **Status (Pass/Fail)** | _____ |
| **Comments** | Baseline test - verifies initial state |

---

| Test Case ID | TC-VIEW-002 |
|--------------|-------------|
| **Test Case Description** | View balance after successful credit operation |
| **Pre-conditions** | 1. Application launched<br/>2. Initial balance is 1000.00<br/>3. Credit operation completed successfully |
| **Test Steps** | 1. Execute Credit with amount 500<br/>2. Select Menu Option 1 (View Balance)<br/>3. Record displayed balance |
| **Expected Result** | 1. Balance displays as 1500.00 (formatted as 001500.00)<br/>2. Menu returns for next operation |
| **Actual Result** | _____________________ |
| **Status (Pass/Fail)** | _____ |
| **Comments** | Verifies balance accurately reflects previous credit |

---

| Test Case ID | TC-VIEW-003 |
|--------------|-------------|
| **Test Case Description** | View balance after successful debit operation |
| **Pre-conditions** | 1. Application launched<br/>2. Initial balance is 1000.00<br/>3. Debit operation completed successfully |
| **Test Steps** | 1. Execute Debit with amount 300<br/>2. Select Menu Option 1 (View Balance)<br/>3. Record displayed balance |
| **Expected Result** | 1. Balance displays as 700.00 (formatted as 000700.00)<br/>2. Menu returns for next operation |
| **Actual Result** | _____________________ |
| **Status (Pass/Fail)** | _____ |
| **Comments** | Verifies balance accurately reflects previous debit |

---

### Credit Operation Tests

| Test Case ID | TC-CREDIT-001 |
|--------------|-------------|
| **Test Case Description** | Credit account with standard amount |
| **Pre-conditions** | 1. Application launched<br/>2. Initial balance is 1000.00<br/>3. User selects Menu Option 2 (Credit Account) |
| **Test Steps** | 1. Enter credit amount: 500<br/>2. Record displayed message<br/>3. Record displayed new balance |
| **Expected Result** | 1. Display message: "Amount credited. New balance: 001500.00"<br/>2. Balance calculation: 1000 + 500 = 1500<br/>3. Menu returns for next operation |
| **Actual Result** | _____________________ |
| **Status (Pass/Fail)** | _____ |
| **Comments** | Standard credit operation - most common use case |

---

| Test Case ID | TC-CREDIT-002 |
|--------------|-------------|
| **Test Case Description** | Credit account with zero amount |
| **Pre-conditions** | 1. Application launched<br/>2. Initial balance is 1000.00<br/>3. User selects Menu Option 2 (Credit Account) |
| **Test Steps** | 1. Enter credit amount: 0<br/>2. Record displayed new balance |
| **Expected Result** | 1. Display message: "Amount credited. New balance: 001000.00"<br/>2. Balance unchanged (1000 + 0 = 1000)<br/>3. Transaction processed without error |
| **Actual Result** | _____________________ |
| **Status (Pass/Fail)** | _____ |
| **Comments** | Edge case - verify zero credit is processed |

---

| Test Case ID | TC-CREDIT-003 |
|--------------|-------------|
| **Test Case Description** | Credit account with large amount |
| **Pre-conditions** | 1. Application launched<br/>2. Initial balance is 1000.00<br/>3. User selects Menu Option 2 (Credit Account) |
| **Test Steps** | 1. Enter credit amount: 999999.99<br/>2. Record displayed new balance |
| **Expected Result** | 1. Display message: "Amount credited. New balance: 1000999.99"<br/>2. Balance calculation: 1000.00 + 999999.99 = 1000999.99<br/>3. Field size (9(6)V99) accommodates value |
| **Actual Result** | _____________________ |
| **Status (Pass/Fail)** | _____ |
| **Comments** | Edge case - verify large amounts handled correctly |

---

| Test Case ID | TC-CREDIT-004 |
|--------------|-------------|
| **Test Case Description** | Multiple sequential credit operations |
| **Pre-conditions** | 1. Application launched<br/>2. Initial balance is 1000.00 |
| **Test Steps** | 1. Credit with amount 500 → Record balance<br/>2. Credit with amount 300 → Record balance<br/>3. Credit with amount 200 → Record balance |
| **Expected Result** | 1. After first credit: 1500.00<br/>2. After second credit: 1800.00<br/>3. After third credit: 2000.00<br/>4. Each operation displays correctly and returns to menu |
| **Actual Result** | _____________________ |
| **Status (Pass/Fail)** | _____ |
| **Comments** | Verifies credits accumulate correctly and balance persists |

---

### Debit Operation Tests

| Test Case ID | TC-DEBIT-001 |
|--------------|-------------|
| **Test Case Description** | Debit account with standard amount (sufficient funds) |
| **Pre-conditions** | 1. Application launched<br/>2. Initial balance is 1000.00<br/>3. Debit amount is 300 (less than available balance)<br/>4. User selects Menu Option 3 (Debit Account) |
| **Test Steps** | 1. Enter debit amount: 300<br/>2. Record displayed message<br/>3. Record displayed new balance |
| **Expected Result** | 1. Display message: "Amount debited. New balance: 000700.00"<br/>2. Balance calculation: 1000 - 300 = 700<br/>3. Menu returns for next operation |
| **Actual Result** | _____________________ |
| **Status (Pass/Fail)** | _____ |
| **Comments** | Standard debit operation - most common use case |

---

| Test Case ID | TC-DEBIT-002 |
|--------------|-------------|
| **Test Case Description** | Debit account with insufficient funds (critical validation) |
| **Pre-conditions** | 1. Application launched<br/>2. Initial balance is 1000.00<br/>3. Debit amount is 2000 (exceeds available balance)<br/>4. User selects Menu Option 3 (Debit Account) |
| **Test Steps** | 1. Enter debit amount: 2000<br/>2. Record displayed message<br/>3. View balance to verify no change |
| **Expected Result** | 1. Display message: "Insufficient funds for this debit."<br/>2. Transaction rejected - NOT processed<br/>3. Balance remains unchanged at 1000.00<br/>4. Menu returns for next operation<br/>5. **CRITICAL:** Balance must NOT be modified |
| **Actual Result** | _____________________ |
| **Status (Pass/Fail)** | _____ |
| **Comments** | **CRITICAL BUSINESS RULE** - Overdraft protection. Transaction must be rejected AND balance must NOT change. This is essential for account integrity. |

---

| Test Case ID | TC-DEBIT-003 |
|--------------|-------------|
| **Test Case Description** | Debit account with amount equal to current balance |
| **Pre-conditions** | 1. Application launched<br/>2. Initial balance is 1000.00<br/>3. Debit amount is exactly 1000<br/>4. User selects Menu Option 3 (Debit Account) |
| **Test Steps** | 1. Enter debit amount: 1000<br/>2. Record displayed message<br/>3. Record displayed new balance<br/>4. View balance to confirm |
| **Expected Result** | 1. Display message: "Amount debited. New balance: 000000.00"<br/>2. Balance calculation: 1000 - 1000 = 0<br/>3. Balance shows zero but is valid<br/>4. Menu returns for next operation |
| **Actual Result** | _____________________ |
| **Status (Pass/Fail)** | _____ |
| **Comments** | Edge case - full balance withdrawal, resulting in zero balance |

---

| Test Case ID | TC-DEBIT-004 |
|--------------|-------------|
| **Test Case Description** | Debit account with amount slightly less than balance |
| **Pre-conditions** | 1. Application launched<br/>2. Balance is 1000.00<br/>3. Debit amount is 999.99 (1 cent less than balance)<br/>4. User selects Menu Option 3 (Debit Account) |
| **Test Steps** | 1. Enter debit amount: 999.99<br/>2. Record displayed message<br/>3. Record displayed new balance |
| **Expected Result** | 1. Display message: "Amount debited. New balance: 000000.01"<br/>2. Balance calculation: 1000.00 - 999.99 = 0.01<br/>3. Decimal precision maintained<br/>4. Menu returns for next operation |
| **Actual Result** | _____________________ |
| **Status (Pass/Fail)** | _____ |
| **Comments** | Edge case - verifies decimal precision (cents) are handled correctly |

---

| Test Case ID | TC-DEBIT-005 |
|--------------|-------------|
| **Test Case Description** | Debit account after credit (sufficient funds scenario) |
| **Pre-conditions** | 1. Application launched<br/>2. Credit operation: +500 (balance now 1500)<br/>3. Debit amount is 800 (less than current balance)<br/>4. User selects Menu Option 3 (Debit Account) |
| **Test Steps** | 1. Execute credit 500<br/>2. Execute debit 800<br/>3. Record displayed message and new balance |
| **Expected Result** | 1. After credit: 1500.00<br/>2. After debit: Display "Amount debited. New balance: 000700.00"<br/>3. Balance calculation: 1500 - 800 = 700 |
| **Actual Result** | _____________________ |
| **Status (Pass/Fail)** | _____ |
| **Comments** | Integration test - verifies debit works correctly on modified balance |

---

| Test Case ID | TC-DEBIT-006 |
|--------------|-------------|
| **Test Case Description** | Multiple sequential debit operations (sufficient funds throughout) |
| **Pre-conditions** | 1. Application launched<br/>2. Initial balance is 1000.00<br/>3. Each debit: 100, 200, 150 (all within available balance) |
| **Test Steps** | 1. Debit 100 → Record balance<br/>2. Debit 200 → Record balance<br/>3. Debit 150 → Record balance<br/>4. View balance to confirm final amount |
| **Expected Result** | 1. After debit 1: 900.00<br/>2. After debit 2: 700.00<br/>3. After debit 3: 550.00<br/>4. Each operation succeeds and displays correctly<br/>5. Final balance is 550.00 |
| **Actual Result** | _____________________ |
| **Status (Pass/Fail)** | _____ |
| **Comments** | Verifies multiple debits accumulate correctly and validation works each time |

---

### Input Validation Tests

| Test Case ID | TC-VALID-001 |
|--------------|-------------|
| **Test Case Description** | Invalid menu choice - option less than 1 |
| **Pre-conditions** | 1. Application displaying menu<br/>2. Valid choices are 1, 2, 3, 4 |
| **Test Steps** | 1. Enter menu choice: 0<br/>2. Record displayed message<br/>3. Observe if menu re-displays |
| **Expected Result** | 1. Display message: "Invalid choice, please select 1-4."<br/>2. Menu re-displays<br/>3. Application ready for new input<br/>4. No transaction executed |
| **Actual Result** | _____________________ |
| **Status (Pass/Fail)** | _____ |
| **Comments** | Validates lower boundary - choice must be >= 1 |

---

| Test Case ID | TC-VALID-002 |
|--------------|-------------|
| **Test Case Description** | Invalid menu choice - option greater than 4 |
| **Pre-conditions** | 1. Application displaying menu<br/>2. Valid choices are 1, 2, 3, 4 |
| **Test Steps** | 1. Enter menu choice: 5<br/>2. Record displayed message<br/>3. Observe if menu re-displays |
| **Expected Result** | 1. Display message: "Invalid choice, please select 1-4."<br/>2. Menu re-displays<br/>3. Application ready for new input<br/>4. No transaction executed |
| **Actual Result** | _____________________ |
| **Status (Pass/Fail)** | _____ |
| **Comments** | Validates upper boundary - choice must be <= 4 |

---

| Test Case ID | TC-VALID-003 |
|--------------|-------------|
| **Test Case Description** | Recovery from invalid input - subsequent valid choice |
| **Pre-conditions** | 1. Application displaying menu<br/>2. Invalid choice has been entered |
| **Test Steps** | 1. Enter invalid menu choice: 9<br/>2. Record error message<br/>3. Enter valid menu choice: 1 (View Balance)<br/>4. Record operation result |
| **Expected Result** | 1. Invalid choice displays error message<br/>2. Menu re-displays<br/>3. Valid choice executes correctly<br/>4. Balance displays as 001000.00<br/>5. Application continues normally |
| **Actual Result** | _____________________ |
| **Status (Pass/Fail)** | _____ |
| **Comments** | Verifies application recovers gracefully from invalid input |

---

### Data Persistence Tests

| Test Case ID | TC-PERSIST-001 |
|--------------|-------------|
| **Test Case Description** | Balance persists across multiple different operations |
| **Pre-conditions** | 1. Application launched<br/>2. Initial balance is 1000.00 |
| **Test Steps** | 1. View balance → Record 1000.00<br/>2. Credit 500 → Record 1500.00<br/>3. View balance → Record 1500.00<br/>4. Debit 300 → Record 1200.00<br/>5. View balance → Record 1200.00 |
| **Expected Result** | 1. After view: 1000.00<br/>2. After credit: 1500.00<br/>3. Balance persists: 1500.00<br/>4. After debit: 1200.00<br/>5. Final balance: 1200.00<br/>6. Each operation reflects previous updates |
| **Actual Result** | _____________________ |
| **Status (Pass/Fail)** | _____ |
| **Comments** | CRITICAL - Verifies balance is maintained in persistent storage and not reset between operations |

---

| Test Case ID | TC-PERSIST-002 |
|--------------|-------------|
| **Test Case Description** | Balance persists after rejected debit attempt |
| **Pre-conditions** | 1. Application launched<br/>2. Balance is 500.00 (from previous credit)<br/>3. Attempted debit is 2000 (exceeds balance) |
| **Test Steps** | 1. View balance → Record 500.00<br/>2. Attempt debit 2000 → Record error message<br/>3. View balance → Record final balance |
| **Expected Result** | 1. Initial balance: 500.00<br/>2. Debit rejected: "Insufficient funds for this debit."<br/>3. Final balance after rejection: 500.00<br/>4. Balance unchanged after failed transaction |
| **Actual Result** | _____________________ |
| **Status (Pass/Fail)** | _____ |
| **Comments** | CRITICAL - Verifies failed debit does NOT modify balance, ensuring transaction atomicity |

---

### Integration Tests

| Test Case ID | TC-INTEG-001 |
|--------------|-------------|
| **Test Case Description** | Complete user workflow - multiple transactions |
| **Pre-conditions** | 1. Application launched fresh<br/>2. All operations available |
| **Test Steps** | 1. View balance (should be 1000)<br/>2. Credit 750<br/>3. View balance (should be 1750)<br/>4. Debit 500<br/>5. View balance (should be 1250)<br/>6. Credit 300<br/>7. View balance (should be 1550)<br/>8. Debit 1000<br/>9. View balance (should be 550) |
| **Expected Result** | Step results:<br/>1. 001000.00<br/>2. 001750.00<br/>3. 001750.00<br/>4. 001250.00<br/>5. 001250.00<br/>6. 001550.00<br/>7. 001550.00<br/>8. 000550.00<br/>9. 000550.00<br/>All operations complete successfully |
| **Actual Result** | _____________________ |
| **Status (Pass/Fail)** | _____ |
| **Comments** | End-to-end workflow - simulates real-world usage pattern |

---

| Test Case ID | TC-INTEG-002 |
|--------------|-------------|
| **Test Case Description** | Debit validation workflow - attempt overdraft then successful debit |
| **Pre-conditions** | 1. Application launched fresh<br/>2. Initial balance 1000.00 |
| **Test Steps** | 1. Attempt debit 2000 (insufficient funds)<br/>2. Verify error message<br/>3. View balance (verify unchanged)<br/>4. Attempt debit 500 (sufficient funds)<br/>5. View balance (verify updated) |
| **Expected Result** | 1. Error: "Insufficient funds for this debit."<br/>2. Balance still 1000.00<br/>3. Balance displays 001000.00<br/>4. Debit succeeds: "Amount debited. New balance: 000500.00"<br/>5. Balance displays 000500.00<br/>6. Validation logic works correctly in both scenarios |
| **Actual Result** | _____________________ |
| **Status (Pass/Fail)** | _____ |
| **Comments** | Tests the debit validation logic transitions - rejected then accepted |

---

## Test Execution Instructions

### Prerequisites
- GnuCOBOL compiler installed
- Access to source code: `src/cobol/main.cob`, `src/cobol/operations.cob`, `src/cobol/data.cob`
- Terminal access to execute commands

### Compilation
```bash
cd /workspaces/18-modernize
cobc -x src/cobol/main.cob src/cobol/operations.cob src/cobol/data.cob -o accountsystem
```

### Execution
```bash
./accountsystem
```

### Expected Behavior
- Application displays menu with options 1-4
- Accepts user input and performs requested operations
- Displays appropriate messages for each operation
- Validates input and shows error for invalid choices
- Maintains balance across operations
- Rejects debit operations with insufficient funds

---

## Acceptance Criteria

**All tests must achieve the following status to approve functionality:**

- [ ] All 21 test cases executed
- [ ] All View Balance tests (TC-VIEW-*) pass
- [ ] All Credit tests (TC-CREDIT-*) pass
- [ ] All Debit tests (TC-DEBIT-*) pass
- [ ] All validation tests (TC-VALID-*) pass
- [ ] **CRITICAL:** TC-DEBIT-002 passes (insufficient funds validation)
- [ ] **CRITICAL:** TC-PERSIST-002 passes (balance not modified after rejected debit)
- [ ] All persistence tests (TC-PERSIST-*) pass
- [ ] All integration tests (TC-INTEG-*) pass
- [ ] No unexpected errors or exceptions
- [ ] Application terminates cleanly on exit

---

## Test Results Summary

| Category | Total Tests | Passed | Failed | Pass Rate |
|----------|------------|--------|--------|-----------|
| Account Initialization | 1 | ___ | ___ | ___% |
| View Balance | 3 | ___ | ___ | ___% |
| Credit Operations | 4 | ___ | ___ | ___% |
| Debit Operations | 6 | ___ | ___ | ___% |
| Input Validation | 3 | ___ | ___ | ___% |
| Data Persistence | 2 | ___ | ___ | ___% |
| Integration Tests | 2 | ___ | ___ | ___% |
| **TOTAL** | **21** | **___** | **___** | **___%** |

---

## Notes for Node.js Migration

When migrating this COBOL application to Node.js, ensure the following business logic is preserved:

### Core Business Rules
1. **Initial Balance:** Account must start at exactly $1,000.00
2. **Credit Operations:** Any positive amount can be credited; balance increases
3. **Debit Operations:** Only allow debit if balance >= debit amount
4. **Insufficient Funds:** Reject debit and return error; DO NOT modify balance
5. **Balance Persistence:** Balance must persist across all operations in a session
6. **Input Validation:** Menu choices must be 1-4; reject others with error message

### Data Model
- **Balance Field:** Numeric with 6 digits before decimal + 2 after (9(6)V99)
- **Maximum Value:** 999,999.99
- **Minimum Value:** 0.00
- **Decimal Precision:** 2 decimal places (cents)

### Operation Types
- **TOTAL/View:** Read-only operation, no balance modification
- **CREDIT/Deposit:** Add amount to balance
- **DEBIT/Withdrawal:** Subtract amount from balance (with validation)
- **EXIT:** Terminate application

### Critical Validations
- **Menu Input:** Must be 1, 2, 3, or 4
- **Amount Input:** Must be numeric
- **Debit Amount:** Must not exceed current balance
- **Transaction Atomicity:** Failed debit must not modify balance

---

**Test Plan Version:** 1.0  
**Last Updated:** December 2024  
**Status:** Ready for Stakeholder Review and QA Execution
