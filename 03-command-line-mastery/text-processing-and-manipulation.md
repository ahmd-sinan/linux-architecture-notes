# Text Processing and Manipulation Utilities 📝🔧

In Linux, almost everything—configuration files, system logs, scripts, and command output—is stored as **plain text**. Because of this, Linux provides a rich set of small, focused command-line tools that let you read, search, sort, slice, and transform text files without ever opening a heavy graphical editor.


---

## Viewing & Creating Simple Files (`cat`, `tac`, `echo`)

### `cat` (Concatenate)
`cat` is short for **concatenate** (meaning "link together"). It reads one or more files from top to bottom and prints their contents straight to your terminal screen. It is best for **small files** that fit easily on your screen.

```bash
# Print the contents of a single file
$ cat notes.txt

# Print line numbers alongside every line (-n)
$ cat -n /etc/hosts
```

**Combining and Creating Files with `cat`:**
| Command | What It Does |
| :--- | :--- |
| **`cat file1 file2`** | Prints all of `file1`, followed immediately by all of `file2`. |
| **`cat file1 file2 > combined.txt`** | Combines both files and saves the result into `combined.txt`. |
| **`cat file2 >> file1`** | Appends the contents of `file2` to the bottom of `file1`. |
| **`cat > newfile.txt`** | Lets you type text directly from your keyboard into `newfile.txt`. Press **`CTRL-D`** on a new line to save and exit. |
| **`cat >> existing.txt`** | Appends what you type to the end of `existing.txt` until you press **`CTRL-D`**. |

### `tac` (Reverse `cat`)
`tac` (`cat` spelled backward) does the exact same thing as `cat`, except it prints the **last line first** and works its way up to the first line. The words inside each line stay normal—only the line order is flipped.

```bash
$ cat numbers.txt
one
two
three

$ tac numbers.txt
three
two
one
```

### Here Documents (`cat << EOF`)
A **Here Document** lets you write multiple lines of text into a file directly from the terminal without opening an editor. You pick a marker word (usually `EOF`, meaning *End of File*). Everything you type until you write `EOF` on its own line gets saved.

```bash
$ cat << EOF > greeting.txt
> Hello!
> Your home folder is: $HOME
> Today is: $(date)
> EOF
```
- **Variable expansion:** In the example above, `$HOME` and `$(date)` are automatically replaced with their real values.
- **Preventing expansion:** If you are writing a script and want to keep literal `$` signs untouched, put single quotes around `'EOF'`:
  ```bash
  $ cat << 'EOF' > script.sh
  echo "Your home folder is $HOME"
  EOF
  ```
![cat](../assets/using-cat.png)

### `echo` (Display Text or Variables)
`echo` prints whatever text you give it to the screen. It is commonly used to check environment variables or quickly write a single line into a file.

```bash
# Print a simple message
$ echo "Hello, Linux!"
Hello, Linux!

# Print the value of an environment variable
$ echo $USER
alice

# Overwrite (>) or append (>>) a line to a file
$ echo "Server started" > status.log
$ echo "All checks passed" >> status.log
```

**Special Characters with `echo -e`:**
By default, `echo` treats `\n` as plain text. Adding **`-e`** tells `echo` to interpret escape codes like `\n` (new line) and `\t` (tab):
```bash
$ echo -e "Name:\tAlice\nRole:\tAdmin"
Name:   Alice
Role:   Admin
```

---

## Reading Large Files & Logs (`less`, `head`, `tail`)

### `less` (Page-by-Page Viewer)
If you try to open a 500 MB log file in a normal text editor, your computer may freeze because editors load the **entire file into memory (RAM)** at once. **`less`** solves this by only loading the lines currently visible on your screen, making it instant even on massive files.

```bash
$ less /var/log/syslog
```
*(Tip: Linux `man` pages use `less` under the hood. An older tool called `more` does a similar job with fewer features—hence the classic joke: "less is more!")*

| Key Inside `less` | Action |
| :--- | :--- |
| **`Space`** / **`PgDn`** | Move forward one full page |
| **`b`** / **`PgUp`** | Move backward one full page |
| **`g`** / **`G`** | Jump to the very **top** (`g`) or **bottom** (`G`) of the file |
| **`/word`** | Search **forward** for `word` (`n` = next match, `N` = previous match) |
| **`?word`** | Search **backward** for `word` |
| **`q`** | Quit `less` and return to your prompt |

### `head` (View the Top of a File)
`head` prints the **first 10 lines** of a file by default. Use `-n <number>` to choose a different count.

```bash
$ head /etc/passwd             # First 10 lines
$ head -n 5 /etc/passwd        # First 5 lines
$ head -5 /etc/passwd          # Shorthand for first 5 lines
```
![Head](../assets/head.png)

### `tail` (View the Bottom & Watch Live Logs)
`tail` prints the **last 10 lines** of a file by default. This is essential for troubleshooting logs, because the newest errors are always at the bottom.

```bash
$ tail /var/log/syslog         # Last 10 lines
$ tail -n 20 /var/log/syslog   # Last 20 lines
```
![Tail](../assets/tail.png)


**Watching a File in Real Time (`tail -f` and `tail -F`):**
- **`tail -f logfile.log`**: Keeps the file open and prints new lines the instant they are written (press `CTRL-C` to stop).
- **`tail -F logfile.log`**: Better for production servers. If the system rotates (renames) the log file and creates a fresh one, `-F` automatically follows the new file instead of getting stuck on the old one.

---

## Reading Compressed Files Directly (`z*`, `bz*`, `xz*`)

If you run `cat` or `grep` on a compressed `.gz` file, you will just see unreadable gibberish. Instead of wasting time and disk space unzipping the file first, Linux includes **`z`-prefixed** tools that decompress the file in memory on the fly:

| Command | What It Does |
| :--- | :--- |
| **`zcat file.txt.gz`** | Prints the contents of a `.gz` file to the screen. |
| **`zless file.txt.gz`<br>or<br>`zmore file.txt.gz`** | Opens a `.gz` file in `less`/`more`. *(Also works on normal uncompressed files!)* |
| **`zgrep "error" file.log.gz`** | Searches for `"error"` inside a compressed `.gz` log. |
| **`zdiff file1.gz file2.gz`** | Compares two compressed files line by line. |

**Matching Tools for Other Compression Formats:**
| Action | `gzip` (`.gz`) | `bzip2` (`.bz2`) | `xz` (`.xz`) |
| :--- | :--- | :--- | :--- |
| Print | `zcat` | `bzcat` | `xzcat` |
| Page through | `zless` / `zmore` | `bzless` / `bzmore` | `xzless` / `xzmore` |
| Search | `zgrep` | `bzgrep` | `xzgrep` |
| Compare | `zdiff` | `bzdiff` | `xzdiff` |

---

## Automated Editing & Column Reports (`sed` and `awk`)

While languages like Python can also process text, **`sed`** and **`awk`** are much faster for quick command-line tasks and are **pre-installed on virtually every Linux server**, even minimal containers where Python may not exist.

### `sed` (Stream Editor)
![sed](../assets/sed.png)

`sed` reads text one line at a time, automatically finds and replaces (or deletes) text, and prints the updated result to the screen. **By default, `sed` does NOT modify your original file**—it only previews the changes.

**Basic Find-and-Replace Syntax:** `sed 's/old/new/g' filename`
- `s` = substitute (replace)
- `old` = the text to find
- `new` = the replacement text
- `g` = global (replace **every** match on the line, not just the first one)

```bash
# Replace "hate" with "love" in piped text
$ echo "I hate bugs" | sed 's/hate/love/'
I love bugs

# Replace ALL occurrences of "yes" with "no" in a config file (preview only)
$ sed 's/yes/no/g' config.txt

# Replace only on lines 1 through 3
$ sed '1,3s/yes/no/g' config.txt

# Delete all blank lines (d = delete)
$ sed '/^$/d' config.txt

# Use '|' instead of '/' when replacing file paths so it stays readable
$ sed 's|/usr/local/bin|/opt/bin|g' script.sh
```
![sed](../assets/sed-command.png)

> ⚠️ **Editing Files In-Place (`sed -i`):**
> Adding **`-i`** overwrites the original file permanently. To stay safe, pass a backup extension like **`-i.bak`**:
> ```bash
> $ sed -i.bak 's/old/new/g' config.txt
> ```
> This updates `config.txt` directly while saving a safety copy as `config.txt.bak`.

### `awk` (Column Extraction & Filtering)
`awk` is built for structured text arranged in rows and columns (like `/etc/passwd`, CSV files, or server logs).
- Every line is treated as a **row (record)**.
- Columns are numbered **`$1`**, **`$2`**, **`$3`**, etc. (**`$0`** means the entire line, **`$NF`** means the last column).
- By default, `awk` splits columns by **spaces/tabs**. Use **`-F`** to set a custom delimiter (like `-F:` for colons or `-F,` for commas).
- Use **`-v OFS="..."`** to set a custom **Output Field Separator** (the character `awk` puts between comma-separated fields in `print`; the default is a single space).

![awk](../assets/awk-operations.png)

```bash
# Print column 1 (username) and column 7 (shell) from /etc/passwd
$ awk -F: '{ print "User: " $1 " | Shell: " $7 }' /etc/passwd | head -3
User: root | Shell: /bin/bash
User: daemon | Shell: /usr/sbin/nologin
User: bin | Shell: /usr/sbin/nologin

# Filter rows: print only users whose UID (column 3) is 1000 or higher
$ awk -F: '$3 >= 1000 { print $1, $3 }' /etc/passwd
```

**Practical CSV Walkthrough (`people.csv`):**
```bash
# View the sample CSV file
$ cat people.csv
1,Aarav,28
2,Meera,34
3,Rohan,22
4,Ananya,41
5,Karthik,19
6,Diya,30
7,Vikram,45
8,Neha,26
9,Siddharth,37
10,Priya,24

# Print every full line ($0)
$ awk -F, '{print $0}' people.csv
1,Aarav,28
2,Meera,34
3,Rohan,22
4,Ananya,41
5,Karthik,19
6,Diya,30
7,Vikram,45
8,Neha,26
9,Siddharth,37
10,Priya,24

# Print only the 1st column (IDs)
$ awk -F, '{print $1}' people.csv
1
2
3
4
5
6
7
8
9
10

# Print columns 1 and 2 (separated by the default space)
$ awk -F, '{print $1, $2}' people.csv
1 Aarav
2 Meera
3 Rohan
4 Ananya
5 Karthik
6 Diya
7 Vikram
8 Neha
9 Siddharth
10 Priya

# Change the Output Field Separator (OFS) from a space to a colon (:)
$ awk -F, -v OFS=":" '{print $1, $2, $3}' people.csv
1:Aarav:28
2:Meera:34
3:Rohan:22
4:Ananya:41
5:Karthik:19
6:Diya:30
7:Vikram:45
8:Neha:26
9:Siddharth:37
10:Priya:24

# Format columns into custom readable sentences
$ awk -F, '{print $2 " is " $3 " yrs old"}' people.csv
Aarav is 28 yrs old
Meera is 34 yrs old
Rohan is 22 yrs old
Ananya is 41 yrs old
Karthik is 19 yrs old
Diya is 30 yrs old
Vikram is 45 yrs old
Neha is 26 yrs old
Siddharth is 37 yrs old
Priya is 24 yrs old
```

![awk operation](../assets/awk.png)

---

## Sorting & Removing Duplicates (`sort` and `uniq`)

### `sort` (Arranging Lines in Order)
`sort` takes all lines in a file (or piped output) and arranges them in order. By default, it sorts **alphabetically (ASCII order)** from A to Z, without modifying the original file.

**Sample file (`scores.txt`):**
```text
charlie 10
alice 2
bob 100
dave 25
```

**Why `-n` (Numeric Sort) Matters:**
If you sort numbers alphabetically, `"10"` and `"100"` come *before* `"2"` because `"1"` comes before `"2"`. Always use **`-n`** when sorting numbers!

```bash
# 1. Default alphabetical sort (by column 1)
$ sort scores.txt
alice 2
bob 100
charlie 10
dave 25

# 2. Sort by column 2 (-k 2) NUMERICALLY (-n) in REVERSE/descending order (-r)
$ sort -k 2 -n -r scores.txt
bob 100
dave 25
charlie 10
alice 2
```
![Sort](../assets/sort.png)

**Essential `sort` Flags:**
| Flag | Meaning | Example |
| :--- | :--- | :--- |
| **`-r`** | **Reverse** order (Z to A, or largest to smallest). | `sort -r names.txt` |
| **`-n`** | **Numeric** sort (treats `2` as smaller than `10`). | `sort -n numbers.txt` |
| **`-k <num>`** | Sort by a specific **column (key)**. | `sort -k 2 scores.txt` |
| **`-t <char>`** | Set a custom **column delimiter** (default is whitespace). | `sort -t: -k 3 -n /etc/passwd` |
| **`-f`** | **Ignore case** (`apple` and `Apple` treated equally). | `sort -f words.txt` |
| **`-u`** | **Unique** — sort and remove duplicate lines in one step. | `sort -u names.txt` |
| **`-h`** | **Human-readable** numbers (understands `K`, `M`, `G` file sizes). | `du -sh * \| sort -hr` |

![Sort flags](../assets/using-sort.png)

---

### `uniq` (Handling Duplicate Lines)
`uniq` removes or counts **duplicate lines** in a file.

> ⚠️ **The #1 Rule of `uniq`:**
> `uniq` **only checks lines that are directly next to each other (adjacent)**. If the same word appears on Line 1 and Line 5, `uniq` will NOT notice it unless you **`sort` the file first**!

**Sample file (`fruits.txt`):**
```text
apple
banana
apple
cherry
banana
apple
```

**Practical Examples:**
```bash
# Step 1: Sort first, then pipe into uniq to remove duplicates
$ sort fruits.txt | uniq
apple
banana
cherry

# Step 2: Count how many times each line appears (-c)
$ sort fruits.txt | uniq -c
      3 apple
      2 banana
      1 cherry

# Step 3: Show ONLY lines that appeared more than once (-d = duplicates)
$ sort fruits.txt | uniq -d
apple
banana

# Step 4: Show ONLY lines that appeared exactly once (-u = unique)
$ sort fruits.txt | uniq -u
cherry
```
*(Tip: Add `-i` to ignore uppercase/lowercase differences, e.g., `uniq -ic`.)*

![Uniq](../assets/uniq.png)

---

## Merging & Splitting Files (`paste`, `join`, `split`)

### `paste` (Stitching Files Side-by-Side)
`paste` combines two or more files **horizontally**—putting Line 1 of `file1` next to Line 1 of `file2`, separated by a **Tab** by default.

![Paste](../assets/paste.png)

**Sample files:**
```text
# ids.txt          # names.txt
101                Alice
102                Bob
103                Charlie
```

**Practical Examples:**
```bash
# 1. Default merge (separated by a Tab)
$ paste ids.txt names.txt
101     Alice
102     Bob
103     Charlie

# 2. Merge with a custom delimiter (-d) to create a CSV file
$ paste -d ',' ids.txt names.txt
101,Alice
102,Bob
103,Charlie

# 3. Serial mode (-s): turn a vertical list into a single horizontal line
$ paste -s -d ',' names.txt
Alice,Bob,Charlie
```
![Paste](../assets/using-paste.png)

---

### `join` (Database-Style Merging on a Common Column)
While `paste` blindly glues lines together by line number, **`join`** acts like a database JOIN: it looks for a **matching key column** (Column 1 by default) in both files and merges matching rows **without repeating the key column**.

![Join](../assets/join.png)


> ⚠️ **Important:** Both files **must be sorted** on the common column before running `join`!

**Sample files:**
```text
# users.txt              # cities.txt
101 Alice                101 London
102 Bob                  102 Tokyo
103 Charlie              103 Berlin
```

**Practical Example:**
```bash
$ join users.txt cities.txt
101 Alice London
102 Bob Tokyo
103 Charlie Berlin
```
*(Use `-t ','` if your files are comma-separated, and `-1 2 -2 1` if you want to join Column 2 of file 1 with Column 1 of file 2.)*

![Join](../assets/using-join.png)

---

### `split` (Breaking Large Files into Smaller Chunks)
![Split](../assets/split.png)

If a log file or backup archive is too big to open, email, or upload, **`split`** chops it into smaller, equal-sized pieces while leaving the original file untouched.

- **Default:** Splits every **1,000 lines**, naming the output files `xaa`, `xab`, `xac`, etc.

```bash
# 1. Split by line count (-l): 500 lines per file, prefixed with "log_part_"
$ split -l 500 server.log log_part_
# Creates: log_part_aa, log_part_ab, log_part_ac ...

# 2. Split by file size (-b): 10 MB per chunk, using numeric suffixes (-d)
$ split -b 10M -d backup.tar.gz part_
# Creates: part_00, part_01, part_02 ...

# 3. Reassemble the pieces back into the original file using cat
$ cat part_* > restored_backup.tar.gz
```

![Split](../assets/using-split.png)

---

## Regular Expressions (Regex) Basics 

**Regular expressions (Regex)** are special search patterns used inside `grep`, `sed`, `awk`, `vim`, and programming languages. They are **not** the same as Bash filename wildcards (`*.txt`).

| Symbol | Meaning | Example on `"the quick brown fox jumped over the lazy dog"` |
| :--- | :--- | :--- |
| **`.`** | Any **single** character | `a..` → matches `azy` |
| **`^`** | **Start** of a line | `^the` → matches `the` at the beginning |
| **`$`** | **End** of a line | `..$` → matches `og` at the end |
| **`*`** | Previous character **0 or more times** | `l.*y` → matches `lazy` |
| **`a\|b`** | **`a` OR `b`** | `b.\|j.` → matches `br` and `ju` |

*(Tip: When using `|` or `+` with `grep`, always add **`-E`** for Extended Regex: `grep -E "ERROR|CRITICAL" /var/log/syslog`.)*

*(Note: For deep-dive `grep` pipelines and file searching, see [File Searching and Filtering](./file-searching-and-filtering.md).)*

---

## Reading Text Inside Binary Files (`strings`)

Compiled programs, executables, and binary files cannot be read with `cat` or `grep`. **`strings`** scans any binary file and extracts all **human-readable text sequences** (4+ printable characters by default), which you can pipe straight into `grep`.

```bash
# Search for a word hidden inside a binary file
$ strings mystery_program | grep -i "version"

# Scan multiple binaries and print the filename (-f) for each match
$ strings -f /usr/bin/[h-k]* | grep GPL

# Only show strings that are at least 8 characters long (-n 8) to reduce noise
$ strings -n 8 unknown_binary | grep -iE "http|/etc/|error"
```
![Strings](../assets/strings.png)

---

## Essential Text Utilities (`tr`, `tee`, `wc`, `cut`)

### `tr` (Translate, Squeeze, or Delete Characters)
`tr` (short for **translate**) works **character-by-character** on text.

> ⚠️ **Important Beginner Rule:**
> `tr` **cannot** take a filename as an argument (`tr 'a-z' 'A-Z' file.txt` will fail!). It only reads from **standard input (`stdin`)**, so you must either **pipe (`|`)** text into it or redirect a file with **`<`**.

**Syntax:** `tr [options] 'SET1' 'SET2'`

**Practical Examples:**
```bash
# 1. Convert lowercase to uppercase (using a pipe)
$ echo "hello linux" | tr 'a-z' 'A-Z'
HELLO LINUX

# 2. Replace characters in a file (using < redirection)
$ tr '{}' '()' < input.txt > output.txt

# 3. Delete (-d) specific characters completely
$ echo "Phone: 555-123-4567" | tr -d '-'
Phone: 5551234567

# 4. Squeeze (-s) repeated characters into a single one (great for messy spaces!)
$ echo "too    many     spaces" | tr -s ' '
too many spaces

# 5. Complement + Delete (-cd): delete EVERYTHING EXCEPT digits
$ echo "Order ID: #48291!" | tr -cd '[:digit:]'
48291

# 6. Join all lines of a file into one space-separated line
$ tr -s '\n' ' ' < words.txt
```
*(Useful built-in character classes: `[:lower:]`, `[:upper:]`, `[:digit:]`, `[:space:]`, `[:print:]`.)*

![tr](../assets/tr.png)

---

### `tee` (Split Output to Screen AND File)
Normally, when you redirect a command to a file (`ls -l > list.txt`), your terminal stays blank. Named after a **T-shaped plumbing pipe**, **`tee`** sends the output in two directions at once:
1. Prints it live on your **screen**.
2. Saves a copy to a **file** on disk.

```bash
# 1. View output live AND save it to report.txt (overwrites report.txt)
$ ls -l | tee report.txt

# 2. Append (-a) to an existing log file instead of overwriting it
$ date | tee -a activity.log

# 3. Save the exact same output to multiple files at once
$ echo "Backup complete" | tee log1.txt log2.txt
```
![tee](../assets/tee.png)

> 🛡️ **SysAdmin Pro-Tip (Writing to `root`-Owned Files):**
> Running `sudo echo "127.0.0.1 app.local" >> /etc/hosts` fails with *Permission Denied* because your normal shell handles `>>` before `sudo` runs. Use **`sudo tee -a`** instead:
> ```bash
> $ echo "127.0.0.1 app.local" | sudo tee -a /etc/hosts
> ```

---

### `wc` (Word, Line, and Byte Counter)
`wc` (word count) counts **lines**, **words**, and **bytes** in a file or piped output—always printed in that exact order.

```bash
$ wc /etc/hosts
 12  34 256 /etc/hosts
# 12 lines | 34 words | 256 bytes
```

| Flag | What It Counts | Common Use Case |
| :--- | :--- | :--- |
| **`-l`** | **Lines** | Count how many users exist: `wc -l /etc/passwd` |
| **`-w`** | **Words** | Count words in a document: `wc -w essay.txt` |
| **`-c`** | **Bytes** | Check exact file size in bytes: `wc -c file.txt` |
| **`-m`** | **Characters** | Count characters accurately (including emojis/UTF-8). |

**Everyday Piping Examples:**
```bash
# Count how many files and folders are in the current directory
$ ls -1 | wc -l

# Count how many times "ERROR" appears in a log file
$ grep "ERROR" /var/log/syslog | wc -l
```

![wc](../assets/wc.png)

---

### `cut` (Slicing Out Specific Columns or Characters)
`cut` acts like a pair of scissors—it slices out only the specific **columns (fields)** or **character positions** you want from every line.

**Two Main Modes:**
1. **By Column/Field (`-d` delimiter + `-f` field number):**
  - Default delimiter is **Tab**. Use `-d` to specify a comma (`,`), colon (`:`), or space (` `).
2. **By Character Position (`-c`):**
  - Extracts exact character positions from the left (e.g., `-c 1-10`).

**Sample file (`employees.csv`):**
```text
101,Alice,Engineering,London
102,Bob,Marketing,Tokyo
103,Charlie,Security,Berlin
```

**Practical Examples:**
```bash
# 1. Extract only column 2 (Names) using comma as delimiter
$ cut -d ',' -f 2 employees.csv
Alice
Bob
Charlie

# 2. Extract columns 2 and 4 (Names and Cities)
$ cut -d ',' -f 2,4 employees.csv
Alice,London
Bob,Tokyo
Charlie,Berlin

# 3. Extract a range of columns (columns 2 through 4)
$ cut -d ',' -f 2-4 employees.csv
Alice,Engineering,London
Bob,Marketing,Tokyo
Charlie,Security,Berlin

# 4. Extract usernames (col 1) and shells (col 7) from /etc/passwd
$ cut -d ':' -f 1,7 /etc/passwd | head -3
root:/bin/bash
daemon:/usr/sbin/nologin
bin:/usr/sbin/nologin

# 5. Cut by exact character position (-c): grab the first 10 chars (permission bits)
$ ls -l | cut -c 1-10
drwxr-xr-x
-rw-r--r--
```

![Cut](../assets/cut.png)

> 💡 **Beginner Gotcha (`cut` vs. Multiple Spaces):**
> `cut -d ' '` treats *every single space* as a separate column. Because commands like `ls -l` use multiple spaces to line up text, `cut -d ' ' -f 3` can grab the wrong column! Fix this by squeezing spaces first with `tr -s ' '` (`ls -l | tr -s ' ' | cut -d ' ' -f 3`), or simply use `awk '{ print $3 }'`.

---

## Putting It All Together: Real-World Pipeline 

The real power of Linux comes from chaining these small tools together with pipes (`|`). For example, to find the **top 5 most common login shells** in `/etc/passwd`:

```bash
$ cut -d ':' -f 7 /etc/passwd | sort | uniq -c | sort -rn | head -n 5
```
1. **`cut -d ':' -f 7`**: Slices out only the 7th column (the shell path).
2. **`sort`**: Groups identical shells next to each other so `uniq` can read them.
3. **`uniq -c`**: Counts how many times each shell appears.
4. **`sort -rn`**: Sorts those counts numerically (`-n`) from highest to lowest (`-r`).
5. **`head -n 5`**: Displays only the top 5 results.