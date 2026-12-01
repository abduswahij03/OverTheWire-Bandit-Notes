# Bandit Level 3 – Hidden files

## Objective

The objective of this level was to find a file containing the password for the next level.

The file was located inside a directory called `inhere`.

This level introduced me to:

- Navigating directories.
- Listing hidden files.
- Understanding relative file paths.
- Reading files with unusual filenames.

## 1. Connecting to Bandit Level 3

I connected using SSH:

```bash
ssh bandit3@bandit.labs.overthewire.org -p 2220
```

After entering the password from Level 2, I successfully logged in.

## 2. Exploring the home directory

I initially used:

```bash
ls
```

Output:

```text
inhere
```

I also tried:

```bash
la
```

This displayed the directory contents as well. On this system, `la` is an alias for a command that lists hidden files too.

I then used:

```bash
ls -a
```

This displayed:

```text
.
..
.bash_logout
.bashrc
.profile
inhere
```

### Understanding `ls -a`

- `ls` lists files and directories.
- `ls -a` lists all entries, including hidden files.
- Files beginning with a single `.` are normally hidden from ordinary `ls` output.
- `.` represents the current directory.
- `..` represents the parent directory.

## 3. Entering the directory

I tried:

```bash
cat inhere
```

This returned:

```text
cat: inhere: Is a directory
```

This happened because `cat` reads file contents, not directory contents.

I needed to enter the directory instead:

```bash
cd inhere
```

Then I checked its contents:

```bash
ls
```

Nothing appeared.

I realised I needed to include hidden entries:

```bash
ls -a
```

Output:

```text
.
..
...Hiding-From-You
```

I had found the file.

## 4. Understanding the unusual filename

The filename was:

```text
...Hiding-From-You
```

I initially tried:

```bash
cat .../Hiding-From-You
```

This failed because Linux interpreted `...` as a directory name. There was no directory called `...`.

I then tried adding quotation marks:

```bash
cat .../"Hiding-From-You"
```

This also failed because I was still referencing the wrong path.

Eventually, I understood that the three dots were actually part of the filename itself.

## 5. Reading the file

I used:

```bash
cat ./"...Hiding-From-You"
```

This worked and displayed the password for the next level.

### Why did this work?

- `./` refers to the current directory.
- Double quotation marks group the filename into one argument.
- The three dots are part of the actual filename, not a directory path.

## 6. What I learned

| Command | Purpose |
|---|---|
| `ls` | Lists files and directories. |
| `ls -a` | Lists all entries, including hidden files. |
| `cd` | Changes the current directory. |
| `cat` | Displays file contents. |
| `./` | Refers to the current directory. |

I also learned that a filename beginning with three dots is not automatically a hidden file. In Linux, hidden filenames conventionally begin with a single dot.

## 7. Key takeaway

This level was much quicker than the previous ones because I could apply concepts I had already learned.

I understood how to navigate directories, inspect their contents and deal with unusual filenames.

Rather than guessing commands, I used the output of each command to work out my next step.

---

**Status: Completed – Bandit Level 3**

*Note: The actual password is deliberately excluded from this write-up. Keep challenge credentials out of public GitHub repositories.*
