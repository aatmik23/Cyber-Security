# Fundamentals of Security Models

## Overview

Security models give formal rules for protecting information. This note introduces three foundational security models:

- Bell-LaPadula Model
- The Biba Integrity Model
- The Clark-Wilson Model

## Key Concepts

### Bell-LaPadula Model

The Bell-LaPadula model protects confidentiality. Its summary is "write up, read down."

**Simple Security Property:** "no read up." A lower security level cannot read at an upper security level.

**Star Security Property:** "no write down." A higher security level cannot write down to a lower security level.

**Discretionary Security Property:** this property uses an access matrix to allow read and write operations.

| Subjects | Object A | Object B |
| --- | --- | --- |
| Subject 1 | Write | No access |
| Subject 2 | Read/Write | Read |

The Bell-LaPadula model has limitations. For example, it was not designed to handle file-sharing.

### Biba Integrity Model

The Biba model aims to achieve **integrity**. Its summary is "read up, write down." It specifies two main rules:

**Simple Integrity Property:** "no read down." A higher integrity subject should not read from a lower integrity object.

**Star Integrity Property:** "no write up." A lower integrity subject should not write to a higher integrity object.

The Biba model suffers from various limitations. One example is that it does not handle internal threats (insider threats).

### Clark-Wilson Model

The Clark-Wilson model aims to achieve integrity. It uses four components:

- **Constrained Data Item (CDI):** a data type whose integrity we want to preserve.
- **Unconstrained Data Item (UDI):** data types beyond CDIs, such as user and system input.
- **Transformation Procedures (TPs):** programmed operations, such as read and write, which should maintain the integrity of CDIs.
- **Integrity Verification Procedures (IVPs):** procedures that check and ensure the validity of CDIs.

## Key Takeaways

- Bell-LaPadula protects confidentiality: no read up, no write down.
- Biba protects integrity: no read down, no write up.
- Clark-Wilson protects integrity using CDIs, UDIs, transformation procedures, and integrity verification procedures.
- Each model has limitations, such as file-sharing in Bell-LaPadula and insider threats in Biba.
