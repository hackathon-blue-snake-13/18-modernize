# Testing Guide - COBOL Student Account Management System

## Quick Start

### Prerequisites
- GnuCOBOL compiler installed (`cobc` command)
- Terminal/Command line access
- Access to the project directory

### Compilation

```bash
cd /workspaces/18-modernize
cobc -x src/cobol/main.cob src/cobol/operations.cob src/cobol/data.cob -o accountsystem
```

**Expected Output:** No errors, executable `accountsystem` is created

---

## Running the Application

### Interactive Mode (Manual Testing)

```bash
./accountsystem
```

The application will display a menu and prompt for input. Enter options interactively.

### Automated Testing with Input Piping

```bash
./accountsystem << 'EOF'
1
2
500
3
300
4
EOF
```

This runs the application with predefined inputs:
- `1` = View Balance
- `2` = Credit with amount 500
- `3` = Debit with amount 300
- `4` = Exit

---

## Test Scenarios

### Test Case 1: View Initial Balance

**Purpose:** Verify the account starts with $1,000.00

**Steps:**
```
1. Run application
2. Enter: 1 (View Balance)
3. Enter: 4 (Exit)
```

**Expected Output:**
```
Current balance: 001000.00
```

**Automated Test:**
```bash
./accountsystem << 'EOF'
1
4
EOF
```

---

### Test Case 2: Credit Account

**Purpose:** Verify funds can be added to the account

**Steps:**
```
1. Run application
2. Enter: 2 (Credit Account)
3. Enter: 500 (Amount)
4. Enter: 1 (View Balance)
5. Enter: 4 (Exit)
```

**Expected Output:**
```
Enter credit amount: 
Amount credited. New balance: 001500.00
Current balance: 001500.00
```

**Automated Test:**
```bash
./accountsystem << 'EOF'
2
500
1
4
EOF
```

---

### Test Case 3: Debit Account (Sufficient Funds)

**Purpose:** Verify funds can be withdrawn when available

**Steps:**
```
1. Run application
2. Enter: 2 (Credit Account)
3. Enter: 500 (Amount)
4. Enter: 3 (Debit Account)
5. Enter: 300 (Amount)
6. Enter: 1 (View Balance)
7. Enter: 4 (Exit)
```

**Expected Output:**
```
Amount credited. New balance: 001500.00
Amount debited. New balance: 001200.00
Current balance: 001200.00
```

**Automated Test:**
```bash
./accountsystem << 'EOF'
2
500
3
300
1
4
EOF
```

---

### Test Case 4: Debit Account (Insufficient Funds) ⚠️

**Purpose:** Verify overdraft protection - transaction rejected when insufficient funds

**Steps:**
```
1. Run application
2. Enter: 3 (Debit Account)
3. Enter: 2000 (Amount - more than balance)
4. Enter: 1 (View Balance)
5. Enter: 4 (Exit)
```

**Expected Output:**
```
Enter debit amount: 
Insufficient funds for this debit.
Current balance: 001000.00
```

**Critical Validation:** Balance should remain unchanged at 1000.00

**Automated Test:**
```bash
./accountsystem << 'EOF'
3
2000
1
4
EOF
```

---

### Test Case 5: Invalid Menu Choice

**Purpose:** Verify error handling for invalid input

**Steps:**
```
1. Run application
2. Enter: 5 (Invalid choice)
3. Enter: 1 (Valid choice)
4. Enter: 4 (Exit)
```

**Expected Output:**
```
Invalid choice, please select 1-4.
Current balance: 001000.00
```

**Automated Test:**
```bash
./accountsystem << 'EOF'
5
1
4
EOF
```

---

### Test Case 6: Multiple Operations

**Purpose:** Verify data persistence and balance consistency across multiple transactions

**Steps:**
```
1. Run application
2. Enter: 1 (View Balance) → Should show 1000.00
3. Enter: 2 (Credit) → Amount: 750 → Should show 1750.00
4. Enter: 3 (Debit) → Amount: 500 → Should show 1250.00
5. Enter: 2 (Credit) → Amount: 300 → Should show 1550.00
6. Enter: 3 (Debit) → Amount: 200 → Should show 1350.00
7. Enter: 1 (View Balance) → Should show 1350.00
8. Enter: 4 (Exit)
```

**Automated Test:**
```bash
./accountsystem << 'EOF'
1
2
750
3
500
2
300
3
200
1
4
EOF
```

**Expected Output Sequence:**
```
Current balance: 001000.00
Amount credited. New balance: 001750.00
Amount debited. New balance: 001250.00
Amount credited. New balance: 001550.00
Amount debited. New balance: 001350.00
Current balance: 001350.00
```

---

### Test Case 7: Exit Program

**Purpose:** Verify clean program termination

**Steps:**
```
1. Run application
2. Enter: 4 (Exit)
```

**Expected Output:**
```
Exiting the program. Goodbye!
```

**Automated Test:**
```bash
./accountsystem << 'EOF'
4
EOF
```

---

### Test Case 8: Debit Exact Balance

**Purpose:** Verify debit works when withdrawal equals balance

**Steps:**
```
1. Run application
2. Enter: 3 (Debit)
3. Enter: 1000 (Exact current balance)
4. Enter: 1 (View Balance)
5. Enter: 4 (Exit)
```

**Expected Output:**
```
Amount debited. New balance: 000000.00
Current balance: 000000.00
```

**Automated Test:**
```bash
./accountsystem << 'EOF'
3
1000
1
4
EOF
```

---

## Comprehensive Test Suite

Run all test cases in sequence with this master test script:

```bash
#!/bin/bash

echo "=== Compiling COBOL Application ==="
cobc -x src/cobol/main.cob src/cobol/operations.cob src/cobol/data.cob -o accountsystem

echo ""
echo "=== Test 1: View Initial Balance ==="
./accountsystem << 'EOF'
1
4
EOF

echo ""
echo "=== Test 2: Credit Account ==="
./accountsystem << 'EOF'
2
500
1
4
EOF

echo ""
echo "=== Test 3: Debit (Sufficient Funds) ==="
./accountsystem << 'EOF'
2
500
3
300
1
4
EOF

echo ""
echo "=== Test 4: Debit (Insufficient Funds) ==="
./accountsystem << 'EOF'
3
2000
1
4
EOF

echo ""
echo "=== Test 5: Invalid Input ==="
./accountsystem << 'EOF'
5
1
4
EOF

echo ""
echo "=== Test 6: Multiple Operations ==="
./accountsystem << 'EOF'
1
2
750
3
500
2
300
3
200
1
4
EOF

echo ""
echo "=== Test 7: Exit Program ==="
./accountsystem << 'EOF'
4
EOF

echo ""
echo "=== Test 8: Debit Exact Balance ==="
./accountsystem << 'EOF'
3
1000
1
4
EOF

echo ""
echo "=== All Tests Completed ==="
```

**Save as:** `test_all.sh`

**Run with:**
```bash
chmod +x test_all.sh
./test_all.sh
```

---

## Validation Checklist

Use this checklist to verify all functionality:

### Core Functionality
- [ ] Application compiles without errors
- [ ] Application runs and displays menu
- [ ] Menu shows options 1-4
- [ ] Program accepts user input

### View Balance (Menu Option 1)
- [ ] Displays initial balance as 1000.00
- [ ] Displays updated balance after credit
- [ ] Displays updated balance after debit
- [ ] Balance format is correct (XXXXXX.XX)

### Credit Account (Menu Option 2)
- [ ] Prompts for credit amount
- [ ] Accepts numeric input
- [ ] Correctly adds amount to balance
- [ ] Displays new balance
- [ ] Allows multiple credits in one session

### Debit Account (Menu Option 3)
- [ ] Prompts for debit amount
- [ ] Accepts numeric input
- [ ] Deducts amount when sufficient funds exist
- [ ] Displays new balance after successful debit
- [ ] **Rejects transaction with error when insufficient funds**
- [ ] Balance unchanged after rejected debit
- [ ] Allows multiple debits in one session

### Input Validation
- [ ] Menu choice 5 shows error message
- [ ] Menu choice 0 shows error message
- [ ] Menu choice -1 shows error message
- [ ] Invalid choices loop back to menu
- [ ] Program continues after invalid input

### Exit (Menu Option 4)
- [ ] Displays goodbye message
- [ ] Program terminates cleanly
- [ ] No errors on exit

### Data Persistence
- [ ] Balance persists across multiple operations
- [ ] Final balance is accurate after all operations
- [ ] Balance updates correctly in sequence

---

## Common Test Output Patterns

### Successful Credit
```
Enter credit amount: 
Amount credited. New balance: 001500.00
```

### Successful Debit
```
Enter debit amount: 
Amount debited. New balance: 001200.00
```

### Rejected Debit (Insufficient Funds)
```
Enter debit amount: 
Insufficient funds for this debit.
```

### Invalid Menu Choice
```
Invalid choice, please select 1-4.
```

### Program Exit
```
Exiting the program. Goodbye!
```

---

## Troubleshooting

### Compilation Errors

**Error:** `cobc: command not found`
- **Solution:** Install GnuCOBOL: `apt-get install gnucobol` (Linux) or use package manager

**Error:** `cannot find input file: src/cobol/main.cob`
- **Solution:** Ensure you're in the project root directory `/workspaces/18-modernize`

### Runtime Issues

**Problem:** Application hangs waiting for input
- **Solution:** Provide input via piping or type manually and press Enter

**Problem:** Balance shows unexpected value
- **Solution:** Remember each session starts fresh with 1000.00

**Problem:** Debit operation fails unexpectedly
- **Solution:** Check balance is sufficient; use View Balance (option 1) first to verify

---

## Performance Expectations

| Operation | Expected Time |
|-----------|----------------|
| Compilation | < 1 second |
| Menu display | < 100ms |
| View balance | < 100ms |
| Credit operation | < 100ms |
| Debit operation | < 100ms |
| Exit | < 100ms |

---

## Edge Cases to Test

1. **Zero Balance After Full Withdrawal**
   - Debit 1000 from starting 1000.00 balance
   - Verify balance shows 000000.00

2. **Multiple Credits in Sequence**
   - Credit 500, then 300, then 200
   - Verify final balance is 2000.00

3. **Alternating Credits and Debits**
   - Credit 500, Debit 200, Credit 300, Debit 100
   - Verify final balance is 1500.00

4. **Debit Just Below Available Balance**
   - Balance 1000, Debit 999.99
   - Verify succeeds with 0.01 remaining

5. **Large Amounts**
   - Credit 999999.99 (maximum supported)
   - Verify handles large numbers correctly

---

## Regression Testing

After any code changes, re-run all test cases to ensure:
- No new bugs introduced
- Existing functionality still works
- Balance calculations remain accurate
- Validation rules still enforced

---

**Last Updated:** December 2024
**Testing Guide Version:** 1.0
