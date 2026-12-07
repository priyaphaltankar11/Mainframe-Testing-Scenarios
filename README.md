# Mainframe Testing Scenarios

A practical, fictional portfolio project demonstrating Mainframe QA concepts across COBOL-style batch processing, JCL, DB2, batch reconciliation, regression testing, test data, and defect reporting.

> **Project type:** Personal learning / portfolio project  
> **Application:** ABC Banking System (fictional)  
> **Environment:** Illustrative only. No production system or client environment is represented.

## Project objective

Document how a Mainframe Tester can design test scenarios, prepare test data, validate batch processing, verify database updates, and report defects.

## Business scenario

ABC Banking System receives a daily transaction file. A batch process validates each transaction, updates account balances for accepted transactions, and records rejected transactions for review.

### Illustrative processing flow

1. Receive the transaction input file.
2. Validate record layout and mandatory fields.
3. Validate account and transaction details.
4. Apply accepted transactions to account balances.
5. Write accepted and rejected records to separate outputs.
6. Reconcile input, accepted, and rejected record counts.

## Repository contents

| Folder | Contents |
|---|---|
| `01-COBOL-Testing` | Program logic, input/output and validation scenarios |
| `02-JCL-Testing` | Job execution, dataset and error scenarios |
| `03-DB2-Testing` | DB2 validation scenarios and sample SQL |
| `04-Batch-Processing` | Batch flow and reconciliation checks |
| `05-Regression-Testing` | Regression test checklist |
| `06-Test-Data` | Fictional sample transaction data |
| `07-Defect-Management` | Sample defect reports and reporting template |

## Test case approach

Each test case should identify:
- Test Case ID
- Scenario / objective
- Preconditions
- Test data
- Test steps
- Expected result
- Actual result
- Status

The CSV files use `Not Executed` as the initial status. Update actual results and status only after executing the test in an authorized environment.

## Key testing coverage

- Positive and negative testing
- Boundary value testing
- Mandatory field validation
- Duplicate transaction handling
- File layout and record validation
- JCL/job completion and return-code checks
- DB2 data validation
- Batch record-count reconciliation
- Regression testing
- Defect documentation

## Important assumptions

The examples use an illustrative transaction model:
- Transaction type `C` means credit.
- Transaction type `D` means debit.
- Transaction amount must be greater than zero.
- Account number must exist.
- A debit must not exceed the available balance.
- Duplicate transactions are identified by transaction ID.
- Accepted transactions update the account balance.
- Rejected transactions do not update the balance.

These are sample business rules for this portfolio, not universal banking rules. A real system's requirements may differ.

## How to use this repository

1. Review the business rules and sample data.
2. Read each scenario document.
3. Review the test case CSV files.
4. Check the SQL examples and adapt table/column names to the target DB2 schema.
5. Record actual results only after execution.
6. Add evidence only when it is synthetic and safe to publish.

## Tools and concepts

COBOL concepts · JCL concepts · DB2 SQL · Batch Testing · Functional Testing · Negative Testing · Regression Testing · Data Validation · Defect Management · GitHub

## Disclaimer

This is an independently created learning project using fictional names and sample data. It does not contain TCS, client, employer, production, or confidential information. The illustrative JCL and SQL are templates and must be reviewed and adapted before use in any real environment.
