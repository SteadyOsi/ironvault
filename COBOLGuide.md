# 🏦 IronVault: COBOL Learning Guide & Cheatsheet

A hands-on guide to learning COBOL by building **IronVault**, a gold & silver purchase ledger with a bank-style architecture:

```
┌──────────────┐   HTTP/JSON   ┌──────────────┐  runs program  ┌──────────────┐
│   Angular    │ ────────────► │  Middleware  │ ─────────────► │    COBOL     │
│  (frontend)  │ ◄──────────── │  (Node.js)   │ ◄───────────── │  + data file │
└──────────────┘               └──────────────┘   text output  └──────────────┘
   what users see            translator / gatekeeper        "system of record"
```

---

## 📚 Table of Contents

**Part 1: COBOL Fundamentals**

1. [Installation](#lesson-1--installation)
2. [Your First Program](#lesson-2--your-first-program)
3. [Variables & the DATA DIVISION](#lesson-3--variables--the-data-division)
4. [Making Numbers Pretty (Edited Pictures)](#lesson-4--making-numbers-pretty-edited-pictures)
5. [User Input (ACCEPT)](#lesson-5--user-input-accept)
6. [Decisions (IF)](#lesson-6--decisions-if)
7. [Loops (PERFORM UNTIL)](#lesson-7--loops-perform-until)

**Part 2: Building the Tracker**

8. Paragraphs _(folded into Lesson 10)_
9. [Files: Saving & Reading](#lesson-9--files-saving--reading)
10. [Putting It Together: The Menu Program](#lesson-10--putting-it-together-the-menu-program)

**Part 3: Bank-Style Architecture**

11. [Connecting COBOL to Middleware](#lesson-11--connecting-cobol-to-middleware)
12. [The Middleware (Node.js + Express)](#lesson-12--the-middleware-nodejs--express)
13. [Databases & COBOL](#lesson-13--databases--cobol)

**Reference**

- [🧾 Quick-Reference Cheatsheet](#-quick-reference-cheatsheet)
- [🐛 Common Errors & Traps](#-common-errors--traps)

---

# Part 1: COBOL Fundamentals

## Lesson 1: Installation

COBOL source is plain text. A **compiler** translates it into a program you can run. We use **GnuCOBOL** (command: `cobc`).

| System                             | Install                                                                                   |
| ---------------------------------- | ----------------------------------------------------------------------------------------- |
| **Linux (Ubuntu/Debian/Pop!\_OS)** | `sudo apt update && sudo apt install gnucobol`                                            |
| **Mac**                            | Install [Homebrew](https://brew.sh), then `brew install gnucobol`                         |
| **Windows**                        | `wsl --install` in an admin PowerShell, restart, open Ubuntu, then use the Linux commands |

**Verify:**

```bash
cobc --version        # expect GnuCOBOL 3.x
```

**Editor:** VS Code plus a COBOL extension, for syntax colors.

---

## Lesson 2: Your First Program

### The four divisions (always in this order)

| Division         | Purpose                          | IronVault example        |
| ---------------- | -------------------------------- | ------------------------ |
| `IDENTIFICATION` | Program name                     | `METAL-LEDGER`           |
| `ENVIRONMENT`    | Files used                       | the ledger file          |
| `DATA`           | All variables, declared up front | ounces, price, date      |
| `PROCEDURE`      | The instructions                 | "ask for price, save it" |

```cobol
IDENTIFICATION DIVISION.
PROGRAM-ID. HELLO.

PROCEDURE DIVISION.
    DISPLAY "GOLD & SILVER TRACKER"
    DISPLAY "---------------------"
    DISPLAY "Coming soon..."
    STOP RUN.
```

### Compile & run

```bash
cobc -x -free hello.cob     # -x = make a runnable program, -free = free format
./hello
```

### Key rules

- **A period ends a statement block.** Modern style: one period at the end of a paragraph, not after every line.
- `DISPLAY` prints, `STOP RUN` ends the program.
- COBOL is case-insensitive; UPPERCASE is tradition.
- `-free` lets you indent freely. Classic COBOL requires code in specific columns (a holdover from punch cards).
- Don't name programs `test`: that's a built-in Linux command.

---

## Lesson 3: Variables & the DATA DIVISION

Every variable is declared **up front** with an exact size and type, using a **PIC** (picture) clause.

```cobol
DATA DIVISION.
WORKING-STORAGE SECTION.
01 WS-METAL      PIC X(6)    VALUE "Gold".
01 WS-OUNCES     PIC 9(3)V99 VALUE 1.50.
01 WS-PRICE-OZ   PIC 9(5)V99 VALUE 2650.00.
```

| PIC       | Meaning                      | Example          |
| --------- | ---------------------------- | ---------------- |
| `X(20)`   | 20 characters of text        | `"Silver Eagle"` |
| `9(5)`    | whole number, up to 5 digits | `12345`          |
| `9(4)V99` | 4 digits + 2 decimals        | `2650.50`        |
| `S9(5)`   | **signed** (can be negative) | `-123`           |

- `X` = any character · `9` = digit · `(n)` = how many
- **`V` = an invisible decimal point.** COBOL knows where it is but doesn't store it. That gives **exact** decimal math with no `0.1 + 0.2 = 0.30000000000000004` problem, which is why banks trust COBOL with money.
- `01` = level number (top-level variable) · `VALUE` = starting value · `WS-` = an optional "working storage" naming habit

### 💡 Fixed size, always

Fields **never shrink**. In memory, 1.50 in a `9(3)V99` is the digits `00150`. Text gets padded with spaces: `"Gold"` in `X(6)` is `"Gold  "`.
How `DISPLAY` shows raw numbers varies by compiler (GnuCOBOL shows `001.50`), but **what's stored never changes**. Your middleware will read those raw digits later.

---

## Lesson 4: Making Numbers Pretty (Edited Pictures)

Two kinds of numeric fields:

1. **Working fields** (`9`, `V`) are **for math**
2. **Display (edited) fields** are **for humans**

Do the math in working fields, then `MOVE` the result into a display field.

| Symbol | Effect                                                      |
| ------ | ----------------------------------------------------------- |
| `Z`    | digit; a leading zero shows as a space                      |
| `.`    | **visible** decimal point                                   |
| `,`    | comma (hidden when not needed)                              |
| `$`    | **floating** dollar sign that sits right against the number |

```cobol
01 WS-TOTAL   PIC 9(7)V99.
01 D-OUNCES   PIC ZZ9.99.
01 D-PRICE    PIC $$$,$$9.99.
01 D-TOTAL    PIC $$,$$$,$$9.99.
...
COMPUTE WS-TOTAL = WS-OUNCES * WS-PRICE-OZ
MOVE WS-OUNCES   TO D-OUNCES
MOVE WS-PRICE-OZ TO D-PRICE
MOVE WS-TOTAL    TO D-TOTAL
DISPLAY "Total:  " D-TOTAL
```

### 🧮 The `$` counting rule

> The **first** `$` holds only the dollar sign. **Every symbol after it** (`$` or `9`) holds one digit.

| Picture         | Digits | Max             |
| --------------- | ------ | --------------- |
| `$$$9.99`       | 3      | `$999.99`       |
| `$$,$$9.99`     | 4      | `$9,999.99`     |
| `$$$,$$9.99`    | 5      | `$99,999.99`    |
| `$$,$$$,$$9.99` | 7      | `$9,999,999.99` |

### ⚠️ Rules

- **`V` in working fields, `.` in display fields.** COBOL won't do math with a display field.
- **Size display fields for the LARGEST possible value**, not your test value.
- Too-small display fields **silently chop off digits on the left** with no error. That's a classic banking bug.
- **Change the display field to match the working field**, not the other way around.
- **Test with big numbers** (e.g. a price of `12650.00`) to catch truncation.

---

## Lesson 5: User Input (ACCEPT)

### ❌ Don't accept straight into numbers

```cobol
ACCEPT WS-OUNCES      *> "1.5", "abc" or "$2,650" can turn into garbage
```

### ✅ The safe pattern: accept as text, then convert

```cobol
01 WS-INPUT    PIC X(20).
...
DISPLAY "Ounces: " WITH NO ADVANCING
ACCEPT WS-INPUT
COMPUTE WS-OUNCES = FUNCTION NUMVAL(WS-INPUT)

DISPLAY "Price: " WITH NO ADVANCING
ACCEPT WS-INPUT
COMPUTE WS-PRICE = FUNCTION NUMVAL-C(WS-INPUT)
```

| Tool                | Purpose                                           |
| ------------------- | ------------------------------------------------- |
| `WITH NO ADVANCING` | keep the cursor on the same line                  |
| `FUNCTION NUMVAL`   | text → number (`"1.5"` → 1.5)                     |
| `FUNCTION NUMVAL-C` | **currency** text → number (`"$2,650.00"` → 2650) |

- Text fields (like the metal) can be accepted directly.
- `NUMVAL("abc")` silently returns **0**. Lesson 6 handles that.

### 🧾 The receipt pattern

After input, print a formatted summary using display fields:

```cobol
DISPLAY " "
DISPLAY "--- RECEIPT ---"
DISPLAY "Metal:  " METAL
DISPLAY "Ounces: " D-OUNCES
DISPLAY "Price:  " D-PRICE
DISPLAY "Total:  " D-TOTAL
```

---

## Lesson 6: Decisions (IF)

```cobol
IF OUNCES > 0
    DISPLAY "Looks good"
ELSE
    DISPLAY "Ounces must be more than zero"
END-IF
```

- Operators: `>` `<` `=` `>=` `<=` `NOT =`, or in English: `IS GREATER THAN`
- Combine with `AND` / `OR`
- **Always close with `END-IF`**

### ⚠️ The period trap

```cobol
IF OUNCES > 0
    DISPLAY "Looks good".      *> <-- this period ENDS the IF!
    DISPLAY "Saving..."        *> now runs EVERY time
END-IF
```

**Never put periods inside an `IF`.**

### Validating input

```cobol
IF FUNCTION TEST-NUMVAL(WS-INPUT) = 0
    *> valid number
ELSE
    *> junk
END-IF
```

- `TEST-NUMVAL` returns **0 = valid**. Otherwise it returns the position of the first bad character.
- `TEST-NUMVAL-C` is the currency version.
- **Order matters:** check that it's valid → `COMPUTE` → then check `> 0`.

### ✅ Exercise checklist

- [ ] Reject invalid or ≤ 0 ounces
- [ ] Reject invalid or ≤ 0 price (`TEST-NUMVAL-C`)
- [ ] Only accept `Gold` or `Silver`
- [ ] Test with `abc`, `0`, `-5`, `Platinum`

---

## Lesson 7: Loops (PERFORM UNTIL)

```cobol
PERFORM UNTIL condition
    *> repeats...
END-PERFORM
```

⚠️ The condition is checked **before** each pass. If it's already true, the body never runs.

### The flag pattern: re-ask until valid

```cobol
01 WS-VALID     PIC X VALUE "N".
   88 INPUT-OK        VALUE "Y".
...
MOVE "N" TO WS-VALID                 *> RESET before each loop!
PERFORM UNTIL INPUT-OK
    DISPLAY "Ounces: " WITH NO ADVANCING
    ACCEPT WS-INPUT
    IF FUNCTION TEST-NUMVAL(WS-INPUT) = 0
        COMPUTE OUNCES = FUNCTION NUMVAL(WS-INPUT)
        IF OUNCES > 0                *> nested IF
            SET INPUT-OK TO TRUE
        END-IF
    END-IF
    IF NOT INPUT-OK
        DISPLAY "Invalid, try again."
    END-IF
END-PERFORM
```

### Level-88 condition names

```cobol
01 WS-VALID   PIC X VALUE "N".
   88 INPUT-OK      VALUE "Y".
```

- `IF INPUT-OK` means `IF WS-VALID = "Y"`
- `SET INPUT-OK TO TRUE` means `MOVE "Y" TO WS-VALID`
- You'll see them everywhere in banking code: `ACCOUNT-CLOSED`, `END-OF-FILE`...

### Tips

- **Reset the flag** before reusing it, or the next loop gets skipped.
- `FUNCTION UPPER-CASE(WS-INPUT)` makes `gold`, `GOLD` and `Gold` all match.

---

# Part 2: Building the Tracker

## Lesson 9: Files: Saving & Reading

### Group items: a record

```cobol
01 PURCHASE-REC.               *> the whole record (no PIC)
   05 PR-DATE      PIC X(8).   *> YYYYMMDD
   05 PR-METAL     PIC X(6).
   05 PR-OUNCES    PIC 9(3)V99.
   05 PR-PRICE     PIC 9(7)V99.
   05 PR-TOTAL     PIC 9(7)V99.
```

`01` = the whole record, `05` = its fields. Writing `PURCHASE-REC` writes every field side by side.

### Declaring the file

```cobol
ENVIRONMENT DIVISION.
INPUT-OUTPUT SECTION.
FILE-CONTROL.
    SELECT OPTIONAL LEDGER-FILE ASSIGN TO "ledger.dat"
        ORGANIZATION IS LINE SEQUENTIAL.

DATA DIVISION.
FILE SECTION.
FD LEDGER-FILE.                *> FD = File Description
01 PURCHASE-REC.
   ...fields...

WORKING-STORAGE SECTION.
   ...variables...
```

- `LINE SEQUENTIAL` = a plain text file, one record per line
- `OPTIONAL` = OK if the file doesn't exist yet

### Open modes

| Mode          | Meaning                                 |
| ------------- | --------------------------------------- |
| `OPEN EXTEND` | append to the end ✅ (ledgers)          |
| `OPEN OUTPUT` | ⚠️ **ERASES the file**                  |
| `OPEN INPUT`  | read only                               |
| `OPEN I-O`    | read + write (indexed files, Lesson 13) |

### Writing

```cobol
MOVE FUNCTION CURRENT-DATE(1:8) TO PR-DATE    *> (start:length) slicing
OPEN EXTEND LEDGER-FILE
WRITE PURCHASE-REC
CLOSE LEDGER-FILE
```

### Reading

```cobol
01 WS-EOF        PIC X VALUE "N".
   88 END-OF-FILE      VALUE "Y".
...
OPEN INPUT LEDGER-FILE
PERFORM UNTIL END-OF-FILE
    READ LEDGER-FILE
        AT END     SET END-OF-FILE TO TRUE
        NOT AT END DISPLAY PR-DATE " " PR-METAL " " PR-TOTAL
    END-READ
END-PERFORM
CLOSE LEDGER-FILE
```

### What's in the file

```
20261128Silver01000000003125000031250
```

Fields packed side by side, **no decimal points**. Decode it: date `20261128` · metal `Silver` · ounces `01000` (10.00) · price `000003125` (31.25) · total `000031250` (312.50).

---

## Lesson 10: Putting It Together: The Menu Program

### Paragraphs: COBOL's functions

```cobol
PROCEDURE DIVISION.
MAIN-LOGIC.
    PERFORM SAY-HELLO
    STOP RUN.              *> without this, execution FALLS INTO the next paragraph!

SAY-HELLO.
    DISPLAY "Hello!".
```

- A paragraph = a name + a period, ending where the next one begins
- `PERFORM name` runs it and comes back
- One period at the **end** of each paragraph

### EVALUATE: COBOL's switch/case

```cobol
EVALUATE WS-CHOICE
    WHEN "1"    PERFORM ADD-PURCHASE
    WHEN "2"    PERFORM LIST-PURCHASES
    WHEN "3"    PERFORM SHOW-SUMMARY
    WHEN "4"    SET USER-QUIT TO TRUE
    WHEN OTHER  DISPLAY "Invalid choice."
END-EVALUATE
```

### The blueprint

```cobol
MAIN-LOGIC.
    PERFORM UNTIL USER-QUIT
        PERFORM SHOW-MENU
        EVALUATE WS-CHOICE ... END-EVALUATE
    END-PERFORM
    STOP RUN.

SHOW-MENU.        *> display the menu, ACCEPT WS-CHOICE
ADD-PURCHASE.     *> ask (with validation loops) → write record
LIST-PURCHASES.   *> read loop → display each record
SHOW-SUMMARY.     *> read all → total gold/silver separately → averages
```

### The summary math

```cobol
IF PR-METAL = "Gold"
    ADD PR-OUNCES TO WS-GOLD-OZ
    ADD PR-TOTAL  TO WS-GOLD-COST
END-IF
...
IF WS-GOLD-OZ > 0                                         *> avoid divide-by-zero
    COMPUTE WS-GOLD-AVG ROUNDED = WS-GOLD-COST / WS-GOLD-OZ
END-IF
```

- **`ROUNDED`** rounds properly ($2,666.67) instead of chopping ($2,666.66)
- **Reset the totals to 0** at the start of the summary, or a second run double-counts
- **Average cost per ounce** is the number metals stackers care about most

### Build tip

Build **one paragraph at a time**: menu + quit → add → list → summary. Compile after each step.

---

# Part 3: Bank-Style Architecture

## Lesson 11: Connecting COBOL to Middleware

### 🥇 The golden rule

> **Only COBOL writes the data.** COBOL is the **system of record**, the official source of truth. The middleware asks; COBOL decides.

### Interactive vs. transaction programs

| Interactive (Lesson 10)   | Transaction (Lesson 11)                 |
| ------------------------- | --------------------------------------- |
| A human types into a menu | A machine passes command-line arguments |
| Loops say "try again"     | **Reject and return an error code**     |
| Runs until you quit       | Does one job and exits                  |

```bash
./ironvault-tx ADD Gold 1.50 2650.00
./ironvault-tx LIST
./ironvault-tx SUMMARY
```

### Reading command-line arguments

```cobol
ACCEPT WS-COMMAND FROM ARGUMENT-VALUE     *> 1st word
ACCEPT WS-METAL   FROM ARGUMENT-VALUE     *> 2nd word
ACCEPT WS-INPUT   FROM ARGUMENT-VALUE     *> 3rd word
```

### Return codes (part of the contract)

```cobol
MOVE 3 TO RETURN-CODE
STOP RUN
```

| Code | Meaning                        |
| ---- | ------------------------------ |
| 0    | OK                             |
| 1    | Unknown command                |
| 2    | Invalid metal                  |
| 3    | Invalid ounces                 |
| 4    | Invalid price                  |
| 5    | Record not found _(Lesson 13)_ |
| 9    | File error                     |

Test it: `./ironvault-tx ADD Gold abc 100; echo $?`

### Fixed-width output layout (part of the contract)

| Field  | Start (COBOL, 1-based) | Length | Notes                    |
| ------ | ---------------------- | ------ | ------------------------ |
| Date   | 1                      | 8      | YYYYMMDD                 |
| Metal  | 9                      | 6      | space-padded             |
| Ounces | 15                     | 5      | last 2 digits = decimals |
| Price  | 20                     | 9      | last 2 digits = decimals |
| Total  | 29                     | 9      | last 2 digits = decimals |

### Copybooks: one shared layout

Put the record layout in `purchase-rec.cpy`:

```cobol
FD LEDGER-FILE.
COPY "purchase-rec.cpy".
```

Every program shares one definition. Change it once, and every program picks it up.

### ✅ Exercise checklist

- [ ] Create `purchase-rec.cpy` and use `COPY`
- [ ] Write `ironvault-tx.cob` with `ADD`, `LIST`, `SUMMARY`
- [ ] Test the return codes with `echo $?`
- [ ] Document everything in `docs/cobol-contract.md`

---

## Lesson 12: The Middleware (Node.js + Express)

The middleware is a **translator** (JSON ↔ fixed-width text) and a **gatekeeper** (validation, error mapping).

### Project layout

```
ironvault/
├── cobol/        ironvault-tx.cob, purchase-rec.cpy, ledger.dat
├── middleware/   package.json, server.js
├── frontend/     (Angular)
├── docs/         cobol-contract.md
└── .gitignore
```

```bash
cd middleware
npm init -y
npm install express cors
```

`.gitignore`:

```
node_modules/
cobol/ledger.dat
cobol/ironvault-tx
```

### Calling COBOL safely

```javascript
const { execFile } = require("child_process");
const path = require("path");

const COBOL_DIR = path.join(__dirname, "..", "cobol");
const COBOL_BIN = path.join(COBOL_DIR, "ironvault-tx");

function runCobol(args) {
  return new Promise((resolve) => {
    execFile(COBOL_BIN, args, { cwd: COBOL_DIR }, (error, stdout, stderr) => {
      let code = 0;
      if (error) code = typeof error.code === "number" ? error.code : -1;
      resolve({ code, stdout, stderr });
    });
  });
}
```

- **`execFile`, NOT `exec`**: `exec` runs arguments through a shell, which allows injection (`; rm -rf /`)
- **`cwd: COBOL_DIR`**: otherwise COBOL creates a new, empty `ledger.dat` in the wrong folder
- `error.code` is your COBOL `RETURN-CODE`

### Parsing fixed-width → JSON

⚠️ **COBOL counts from 1, JavaScript from 0.** `substring(start, END)` takes an end position, not a length.

| Field  | JS `substring`        |
| ------ | --------------------- |
| Date   | `(0, 8)`              |
| Metal  | `(8, 14)` + `.trim()` |
| Ounces | `(14, 19)`            |
| Price  | `(19, 28)`            |
| Total  | `(28, 37)`            |

```javascript
function parseRecord(line) {
  return {
    date: line.substring(0, 8),
    metal: line.substring(8, 14).trim(),
    ouncesHundredths: parseInt(line.substring(14, 19), 10),
    priceCents: parseInt(line.substring(19, 28), 10),
    totalCents: parseInt(line.substring(28, 37), 10),
  };
}
```

💰 **Keep money as integer cents** in JavaScript. Only add the decimal point when displaying it.

### Return codes → HTTP status

| HTTP | Meaning                             |
| ---- | ----------------------------------- |
| 2xx  | success (`200`, `201 Created`)      |
| 4xx  | **caller's** mistake (`400`, `404`) |
| 5xx  | **our** mistake (`500`)             |

```javascript
const COBOL_ERRORS = {
  1: [500, "Unknown command"], // middleware bug
  2: [400, "Invalid metal"],
  3: [400, "Invalid ounces"],
  4: [400, "Invalid price"],
  5: [404, "Not found"],
  9: [500, "Ledger file error"],
};
```

### Endpoints

```javascript
const app = express();
app.use(express.json());
app.use(cors({ origin: "http://localhost:4200" })); // Angular dev server

app.get("/api/purchases", async (req, res) => {
  const result = await runCobol(["LIST"]);
  if (result.code !== 0)
    return res.status(500).json({ error: "Could not read ledger" });
  res.json(
    result.stdout
      .split("\n")
      .filter((l) => l.trim() !== "")
      .map(parseRecord),
  );
});

app.post("/api/purchases", async (req, res) => {
  /* validate → ADD → map code */
});
app.get("/api/summary", async (req, res) => {
  /* your SUMMARY contract */
});

app.listen(3000, () =>
  console.log("ironvault middleware on http://localhost:3000"),
);
```

### 🛡️ Defense in depth

Validate in the middleware (fast, friendly errors) **and** in COBOL (the final authority).

```javascript
const MONEY = /^\d+(\.\d{1,2})?$/;
```

### Testing with curl

```bash
curl -i http://localhost:3000/api/purchases
curl -i -X POST http://localhost:3000/api/purchases \
  -H "Content-Type: application/json" \
  -d '{"metal":"Gold","ounces":"1.50","price":"2650.00"}'
```

### Bonus & future concerns

- **Audit log:** append timestamp + arguments + return code for every call (`fs.appendFile`)
- **Concurrency:** two simultaneous writes = trouble. That's why banks use transaction systems like CICS.

---

## Lesson 13: Databases & COBOL

### Why sequential files don't scale

Finding, updating or deleting one record means reading or rewriting the **whole file**, and records have no IDs.

### The storage ladder

| Level | Mainframe       | What                  | GnuCOBOL                  |
| ----- | --------------- | --------------------- | ------------------------- |
| 1     | QSAM            | Sequential files      | `LINE SEQUENTIAL`         |
| 2     | **VSAM (KSDS)** | Indexed by key        | `ORGANIZATION IS INDEXED` |
| 3     | **DB2**         | Relational + SQL      | PostgreSQL + precompiler  |
| ‒     | IMS             | Hierarchical (legacy) | ‒                         |

---

### Part A: Indexed files (VSAM-style)

Check support: `cobc --info | grep -i indexed`

```cobol
01 PURCHASE-REC.
   05 PR-ID        PIC 9(8).        *> unique key
   05 PR-DATE      PIC X(8).
   ...

SELECT OPTIONAL LEDGER-FILE ASSIGN TO "ledger.idx"
    ORGANIZATION IS INDEXED
    ACCESS MODE IS DYNAMIC          *> by key AND in order
    RECORD KEY IS PR-ID
    FILE STATUS IS WS-FS.
```

| Operation | Code                                                                    |
| --------- | ----------------------------------------------------------------------- |
| Open      | `OPEN I-O LEDGER-FILE`                                                  |
| Add       | `WRITE PURCHASE-REC INVALID KEY ... END-WRITE`                          |
| Find      | `MOVE 42 TO PR-ID` then `READ LEDGER-FILE INVALID KEY ... END-READ`     |
| Update    | `REWRITE PURCHASE-REC` (after a READ)                                   |
| Delete    | `MOVE 42 TO PR-ID` then `DELETE LEDGER-FILE INVALID KEY ... END-DELETE` |
| List all  | `READ LEDGER-FILE NEXT RECORD AT END ... END-READ`                      |

**ID strategies:** last ID + 1 (easy), or a **control record** (ID `00000000` stores the next ID; bank-style).

🔒 Indexed files are **binary**, so the middleware _can't_ read them directly. The golden rule is now enforced by the file format.

---

### Part B: Relational databases (DB2-style)

#### Embedded SQL

```cobol
EXEC SQL
    INSERT INTO PURCHASES (PURCHASE_DATE, METAL, OUNCES, PRICE_PER_OZ, TOTAL)
    VALUES (:PR-DATE, :PR-METAL, :PR-OUNCES, :PR-PRICE, :PR-TOTAL)
END-EXEC
IF SQLCODE NOT = 0
    DISPLAY "Insert failed: " SQLCODE
END-IF
```

- `:NAME` = **host variable** (a COBOL variable passed into the SQL)
- `SQLCODE`: `0` OK · `100` not found / no more rows · **negative** = error

#### Cursors (many rows, one at a time)

```cobol
EXEC SQL DECLARE C1 CURSOR FOR
    SELECT ID, METAL, TOTAL FROM PURCHASES ORDER BY ID
END-EXEC
EXEC SQL OPEN C1 END-EXEC
PERFORM UNTIL SQLCODE = 100
    EXEC SQL FETCH C1 INTO :PR-ID, :PR-METAL, :PR-TOTAL END-EXEC
    IF SQLCODE = 0
        DISPLAY PR-ID " " PR-METAL " " PR-TOTAL
    END-IF
END-PERFORM
EXEC SQL CLOSE C1 END-EXEC
```

It's the same shape as file reading: **OPEN → FETCH loop → CLOSE**.

#### The precompiler

```
program.cbl (EXEC SQL) → [precompiler] → plain COBOL (CALLs) → [cobc] → program
```

Mainframe: IBM DB2 precompiler. GnuCOBOL: **GixSQL** or **OCESQL**.

#### Table design

```sql
CREATE TABLE purchases (
    id            SERIAL PRIMARY KEY,
    purchase_date DATE          NOT NULL,
    metal         VARCHAR(6)    NOT NULL CHECK (metal IN ('Gold', 'Silver')),
    ounces        NUMERIC(5,2)  NOT NULL CHECK (ounces > 0),
    price_per_oz  NUMERIC(9,2)  NOT NULL CHECK (price_per_oz > 0),
    total         NUMERIC(9,2)  NOT NULL
);
```

| COBOL                 | SQL            |
| --------------------- | -------------- |
| `PIC 9(3)V99`         | `NUMERIC(5,2)` |
| `PIC 9(7)V99`         | `NUMERIC(9,2)` |
| `PIC X(6)`            | `VARCHAR(6)`   |
| `PIC X(8)` (YYYYMMDD) | `DATE`         |

- 🚫 **Never use `FLOAT`/`REAL` for money.** `NUMERIC` is SQL's version of `V`.
- **`COMP-3`** = packed decimal (two digits per byte), common in DB2 host variables: `PIC S9(7)V99 COMP-3`

#### Architecture rule

- **Reads:** often allowed directly (frequently against a read-only copy)
- **Writes:** **always go through COBOL**, where the business rules live

### ✅ Exercise checklist

- [ ] Check indexed support with `cobc --info`
- [ ] Add `PR-ID` to the copybook and choose an ID strategy
- [ ] Write `migrate.cob`: sequential `ledger.dat` → indexed `ledger.idx`
- [ ] Add `GET <id>` and `DELETE <id>` to `ironvault-tx` (return code 5 = not found)
- [ ] Add `GET` and `DELETE /api/purchases/:id` (5 → HTTP 404)
- [ ] _Phase 2:_ PostgreSQL + GixSQL

---

# 🧾 Quick-Reference Cheatsheet

## Compile & run

```bash
cobc -x -free program.cob      # compile to a runnable program
./program                      # run
echo $?                        # last program's return code
cobc --info                    # compiler features (indexed support, etc.)
```

## Program skeleton

```cobol
IDENTIFICATION DIVISION.
PROGRAM-ID. NAME.

ENVIRONMENT DIVISION.
INPUT-OUTPUT SECTION.
FILE-CONTROL.
    SELECT OPTIONAL MY-FILE ASSIGN TO "file.dat"
        ORGANIZATION IS LINE SEQUENTIAL
        FILE STATUS IS WS-FS.

DATA DIVISION.
FILE SECTION.
FD MY-FILE.
COPY "record.cpy".

WORKING-STORAGE SECTION.
01 WS-FS        PIC XX.

PROCEDURE DIVISION.
MAIN-LOGIC.
    PERFORM DO-WORK
    STOP RUN.

DO-WORK.
    DISPLAY "Working".
```

## PIC symbols

| Symbol | Type    | Meaning                                      |
| ------ | ------- | -------------------------------------------- |
| `X`    | working | any character                                |
| `9`    | working | digit                                        |
| `V`    | working | invisible decimal point                      |
| `S`    | working | sign (negative allowed)                      |
| `Z`    | display | digit, leading zero → space                  |
| `.`    | display | visible decimal point                        |
| `,`    | display | comma                                        |
| `$`    | display | floating dollar sign (first one = sign only) |

## Core verbs

| Verb            | Example                                               |
| --------------- | ----------------------------------------------------- |
| `DISPLAY`       | `DISPLAY "Hi " WS-NAME`                               |
| `ACCEPT`        | `ACCEPT WS-INPUT`                                     |
| `MOVE`          | `MOVE WS-A TO WS-B`                                   |
| `COMPUTE`       | `COMPUTE WS-T ROUNDED = WS-A * WS-B`                  |
| `ADD`           | `ADD WS-A TO WS-TOTAL`                                |
| `IF`            | `IF X > 0 ... ELSE ... END-IF`                        |
| `EVALUATE`      | `EVALUATE X WHEN "1" ... WHEN OTHER ... END-EVALUATE` |
| `PERFORM`       | `PERFORM PARA-NAME`                                   |
| `PERFORM UNTIL` | `PERFORM UNTIL DONE ... END-PERFORM`                  |
| `SET`           | `SET INPUT-OK TO TRUE`                                |
| `STOP RUN`      | end the program                                       |

## Intrinsic functions

| Function                     | Purpose                |
| ---------------------------- | ---------------------- |
| `FUNCTION NUMVAL(x)`         | text → number          |
| `FUNCTION NUMVAL-C(x)`       | currency text → number |
| `FUNCTION TEST-NUMVAL(x)`    | 0 = valid number       |
| `FUNCTION TEST-NUMVAL-C(x)`  | 0 = valid currency     |
| `FUNCTION UPPER-CASE(x)`     | uppercase              |
| `FUNCTION CURRENT-DATE(1:8)` | today as YYYYMMDD      |

## File verbs

| Verb                                          | Use                      |
| --------------------------------------------- | ------------------------ |
| `OPEN INPUT / OUTPUT / EXTEND / I-O`          | open (⚠️ OUTPUT erases!) |
| `READ ... AT END ... NOT AT END ... END-READ` | sequential read          |
| `READ ... INVALID KEY ... END-READ`           | read by key              |
| `READ ... NEXT RECORD`                        | next record (indexed)    |
| `WRITE rec`                                   | add a record             |
| `REWRITE rec`                                 | update a record          |
| `DELETE file`                                 | delete by key            |
| `CLOSE file`                                  | close                    |

## File status codes

| Code | Meaning               |
| ---- | --------------------- |
| `00` | success               |
| `05` | optional file created |
| `10` | end of file           |
| `22` | duplicate key         |
| `23` | record not found      |
| `35` | file not found        |
| `9x` | serious error         |

## SQLCODE

| Code     | Meaning                  |
| -------- | ------------------------ |
| `0`      | success                  |
| `100`    | not found / no more rows |
| negative | error                    |

## IronVault contract

| Return code | Meaning         | HTTP      |
| ----------- | --------------- | --------- |
| 0           | OK              | 200 / 201 |
| 1           | Unknown command | 500       |
| 2           | Invalid metal   | 400       |
| 3           | Invalid ounces  | 400       |
| 4           | Invalid price   | 400       |
| 5           | Not found       | 404       |
| 9           | File error      | 500       |

---

# 🐛 Common Errors & Traps

| Trap                        | Symptom                       | Fix                                        |
| --------------------------- | ----------------------------- | ------------------------------------------ |
| Missing period              | Confusing compile errors      | End each paragraph with `.`                |
| Period inside `IF`          | Code runs when it shouldn't   | No periods inside `IF`/`PERFORM` blocks    |
| Display field too small     | Digits silently vanish        | Use the `$` counting rule; test big values |
| `.` in a working field      | Math fails                    | `V` for working fields, `.` for display    |
| `ACCEPT` into a number      | Garbage values                | Accept text → `NUMVAL`                     |
| `NUMVAL("abc")`             | Returns 0 silently            | Check `TEST-NUMVAL` first                  |
| Flag not reset              | Second loop skipped           | `MOVE "N"` before each loop                |
| No `STOP RUN` in main       | Falls into the next paragraph | End the main paragraph with `STOP RUN.`    |
| Totals not reset            | Summary double-counts         | Zero the totals at the start               |
| Divide by zero              | Crash or garbage              | `IF divisor > 0` first                     |
| `OPEN OUTPUT` on the ledger | **All data erased**           | Use `EXTEND` or `I-O`                      |
| Program named `test`        | Runs nothing                  | `test` is a shell built-in; rename it      |
| Node `cwd` not set          | Data "disappears"             | `execFile(..., { cwd: COBOL_DIR })`        |
| Using `exec` in Node        | Shell injection risk          | Use `execFile`                             |
| 1-based vs 0-based          | Parsed fields shifted         | COBOL position − 1 = JS index              |
| Money as floats             | `0.30000000000000004`         | Integer cents / `NUMERIC` / `V`            |

---

_Next up: Lesson 14, the Angular frontend or batch processing._ 🏦
