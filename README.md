# Mini Compiler – Implementasi Konstruksi Percabangan (If-Else)

## Mata Kuliah

Teknik Kompilasi

## Nama

Fatimah Azzahra

---

# Implementasi Konstruksi Sintaksis Compiler Sederhana

## 1. Pemilihan Konstruksi

Pada tugas ini dipilih konstruksi sintaksis **percabangan (Conditional Statement) menggunakan `if-else`**. Konstruksi ini digunakan untuk mengeksekusi suatu perintah berdasarkan kondisi tertentu. Jika kondisi bernilai benar (*true*), maka blok **if** akan dijalankan. Sebaliknya, jika kondisi bernilai salah (*false*), maka blok **else** akan dijalankan.

Contoh sintaks yang digunakan:

```c
if (x > 10) {
    y = x + 1;
} else {
    y = x - 1;
}
```

---

# 2. Grammar (BNF)

Grammar berikut digunakan untuk mendefinisikan aturan sintaksis konstruksi **if-else**.

```bnf
<program> ::= <if_statement>

<if_statement> ::= "if" "(" <condition> ")" "{"
                   <statement>
                   "}"
                   "else"
                   "{"
                   <statement>
                   "}"

<condition> ::= <identifier> <rel_op> <number>

<statement> ::= <identifier> "=" <expression> ";"

<expression> ::= <identifier> <arith_op> <number>

<rel_op> ::= ">" | "<" | "==" | ">=" | "<="

<arith_op> ::= "+" | "-" | "*" | "/"

<identifier> ::= huruf diikuti huruf atau angka

<number> ::= angka
```

---

# 3. Implementasi Program

Program berikut dibuat menggunakan bahasa **Python**.

```python
import re

# =========================
# LEXICAL ANALYSIS
# =========================

token_specification = [
    ("IF", r"if"),
    ("ELSE", r"else"),
    ("NUMBER", r"\d+"),
    ("ID", r"[a-zA-Z_][a-zA-Z0-9_]*"),
    ("RELOP", r">=|<=|==|>|<"),
    ("ARITHOP", r"\+|-|\*|/"),
    ("ASSIGN", r"="),
    ("LPAREN", r"\("),
    ("RPAREN", r"\)"),
    ("LBRACE", r"\{"),
    ("RBRACE", r"\}"),
    ("SEMI", r";"),
    ("SKIP", r"[ \t\n]+"),
    ("MISMATCH", r"."),
]

token_regex = "|".join(
    f"(?P<{name}>{pattern})"
    for name, pattern in token_specification
)

def lexer(code):
    tokens = []

    for match in re.finditer(token_regex, code):

        kind = match.lastgroup
        value = match.group()

        if kind == "SKIP":
            continue

        elif kind == "MISMATCH":
            raise SyntaxError(
                f"Karakter tidak dikenal: {value}"
            )

        else:
            tokens.append((kind, value))

    return tokens


# =========================
# SYNTAX ANALYSIS
# =========================

class Parser:

    def __init__(self, tokens):
        self.tokens = tokens
        self.pos = 0

    def current(self):
        if self.pos < len(self.tokens):
            return self.tokens[self.pos]
        return None

    def eat(self, token_type):

        token = self.current()

        if token and token[0] == token_type:
            self.pos += 1
            return token

        raise SyntaxError(
            f"Token {token_type} diharapkan"
        )

    def parse(self):
        return self.if_statement()

    def if_statement(self):

        self.eat("IF")
        self.eat("LPAREN")

        condition = self.condition()

        self.eat("RPAREN")
        self.eat("LBRACE")

        true_stmt = self.statement()

        self.eat("RBRACE")
        self.eat("ELSE")
        self.eat("LBRACE")

        false_stmt = self.statement()

        self.eat("RBRACE")

        return {
            "type": "IfElse",
            "condition": condition,
            "true_branch": true_stmt,
            "false_branch": false_stmt
        }

    def condition(self):

        left = self.eat("ID")[1]
        op = self.eat("RELOP")[1]
        right = self.eat("NUMBER")[1]

        return {
            "left": left,
            "operator": op,
            "right": int(right)
        }

    def statement(self):

        var = self.eat("ID")[1]

        self.eat("ASSIGN")

        expr = self.expression()

        self.eat("SEMI")

        return {
            "variable": var,
            "expression": expr
        }

    def expression(self):

        left = self.eat("ID")[1]
        op = self.eat("ARITHOP")[1]
        right = self.eat("NUMBER")[1]

        return {
            "left": left,
            "operator": op,
            "right": int(right)
        }


# =========================
# SEMANTIC ANALYSIS
# =========================

def semantic_check(ast, symbol_table):

    cond = ast["condition"]["left"]

    if cond not in symbol_table:
        raise NameError(
            f"Variabel {cond} belum dideklarasikan"
        )

    for branch in [
        "true_branch",
        "false_branch"
    ]:

        stmt = ast[branch]
        expr = stmt["expression"]["left"]

        if expr not in symbol_table:
            raise NameError(
                f"Variabel {expr} belum dideklarasikan"
            )

        symbol_table[stmt["variable"]] = "int"

    return True


# =========================
# THREE ADDRESS CODE
# =========================

def generate_tac(ast):

    tac = []

    c = ast["condition"]
    t = ast["true_branch"]
    f = ast["false_branch"]

    tac.append(
        f"if {c['left']} {c['operator']} {c['right']} goto L1"
    )

    tac.append("goto L2")

    tac.append("L1:")

    e = t["expression"]

    tac.append(
        f"t1 = {e['left']} {e['operator']} {e['right']}"
    )

    tac.append(
        f"{t['variable']} = t1"
    )

    tac.append("goto L3")

    tac.append("L2:")

    e = f["expression"]

    tac.append(
        f"t2 = {e['left']} {e['operator']} {e['right']}"
    )

    tac.append(
        f"{f['variable']} = t2"
    )

    tac.append("L3:")

    return tac


# =========================
# MAIN
# =========================

code = """
if (x > 10) {
    y = x + 1;
} else {
    y = x - 1;
}
"""

symbol_table = {
    "x": "int"
}

print("===== INPUT =====")
print(code)

print("\n===== TOKEN =====")

tokens = lexer(code)

for t in tokens:
    print(t)

print("\n===== AST =====")

parser = Parser(tokens)

ast = parser.parse()

print(ast)

print("\n===== SEMANTIC =====")

semantic_check(ast, symbol_table)

print("Semantic Valid")

print(symbol_table)

print("\n===== TAC =====")

for line in generate_tac(ast):
    print(line)
```

---

# 4. Tahapan Kompilasi

## A. Lexical Analysis

Tahap pertama adalah **Lexical Analysis**, yaitu proses memecah source code menjadi token-token yang dapat dikenali oleh compiler. Token yang dihasilkan meliputi keyword (`if`, `else`), identifier (`x`, `y`), operator (`>`, `+`, `-`), angka (`10`, `1`), serta simbol seperti kurung dan titik koma.

Contoh hasil token:

```text
(IF, if)
(LPAREN, ()
(ID, x)
(RELOP, >)
(NUMBER, 10)
(RPAREN, ))
...
```

---

## B. Syntax Analysis

Tahap kedua adalah **Syntax Analysis**. Pada tahap ini parser memeriksa apakah susunan token telah sesuai dengan grammar yang telah dibuat. Jika sesuai, parser akan membentuk **Abstract Syntax Tree (AST)**.

Struktur AST yang dihasilkan:

```text
IfElse
├── Condition
│   ├── x
│   ├── >
│   └── 10
├── True Branch
│   └── y = x + 1
└── False Branch
    └── y = x - 1
```

---

## C. Semantic Analysis

Tahap **Semantic Analysis** bertujuan untuk memastikan bahwa variabel yang digunakan telah dideklarasikan pada *symbol table*. Pada contoh ini variabel **x** telah dideklarasikan sebagai bertipe **int**, sedangkan variabel **y** akan ditambahkan ke dalam *symbol table* setelah proses assignment.

Contoh *symbol table*:

```text
x : int
y : int
```

Jika terdapat variabel yang belum dideklarasikan, maka program akan menghasilkan pesan kesalahan (*error*).

---

## D. Code Generation (Three Address Code)

Tahap terakhir adalah menghasilkan **Three Address Code (TAC)**.

Hasil TAC:

```text
if x > 10 goto L1
goto L2

L1:
t1 = x + 1
y = t1
goto L3

L2:
t2 = x - 1
y = t2

L3:
```

Kode TAC di atas menunjukkan bahwa apabila kondisi **x > 10** bernilai benar maka program akan menuju label **L1**, sedangkan jika kondisi salah maka program menuju **L2**. Setelah salah satu blok selesai dieksekusi, program dilanjutkan ke **L3**.

---

# 5. Contoh Output Program

```text
===== TOKEN =====
(IF, if)
(ID, x)
(RELOP, >)
(NUMBER, 10)
...

===== AST =====

IfElse

===== SEMANTIC =====

Semantic Valid

===== TAC =====

if x > 10 goto L1
goto L2
L1:
t1 = x + 1
y = t1
goto L3
L2:
t2 = x - 1
y = t2
L3:
```

---

# 6. Kesimpulan
Berdasarkan implementasi yang telah dibuat, konstruksi sintaksis **percabangan (if-else)** berhasil disimulasikan melalui empat tahapan utama dalam proses kompilasi, yaitu **Lexical Analysis**, **Syntax Analysis**, **Semantic Analysis**, dan **Code Generation (Three Address Code)**. Program mampu memecah source code menjadi token, membentuk Abstract Syntax Tree (AST), melakukan pengecekan semantik terhadap variabel yang digunakan, serta menghasilkan Three Address Code (TAC). Implementasi ini menunjukkan bagaimana proses dasar sebuah compiler bekerja dalam menerjemahkan kode sumber menjadi representasi yang lebih mudah diproses oleh mesin.

