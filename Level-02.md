# Bandit Level 2 – Spaces in filenames

## Objective

The objective of this level was to retrieve the password for the next level.

The password was stored in a file whose name contained spaces:

```text
--spaces in this filename--
```

This introduced two Linux concepts I needed to understand:

- How the shell handles spaces in filenames.
- How to deal with filenames that begin with hyphens (`-`).

## 1. Connecting to Bandit Level 2

I connected using SSH:

```bash
ssh bandit2@bandit.labs.overthewire.org -p 2220
```

After entering the password obtained from Level 1, I successfully logged in.

## 2. Identifying the file

I used `ls` to list the files in the home directory:

```bash
ls
```

Output:

```text
--spaces in this filename--
```

I could see the file, but its name presented two potential problems:

1. It contained spaces.
2. Its name started with two hyphens.

## 3. My initial attempts

### Attempt 1: Using the filename directly

```bash
cat ./--spaces in this filename--
```

This failed because the shell interpreted each space as a separator between arguments.

Instead of treating the filename as one argument, it effectively treated it as several separate arguments:

```text
./--spaces
in
this
filename--
```

This helped me understand that Linux commands receive arguments separately, and spaces normally separate those arguments.

### Attempt 2: Trying to escape the filename

I experimented with backslashes:

```bash
cat --spaces\ in\ this\ filename--
```

Although the backslashes escaped the spaces, the filename still began with `--`. This meant the command could interpret it as an option rather than a filename.

I learned that escaping spaces and preventing a filename from being interpreted as an option are two separate issues.

### Attempt 3: Experimenting with quotation marks

I also tried different combinations of parentheses, quotation marks and paths.

Some failed because parentheses have special meaning in Bash, while others failed because I was using backslashes inside double quotation marks.

An important distinction I learned:

- Backslashes outside quotation marks can escape spaces.
- Double quotation marks group a filename into one argument.
- Backslashes inside double quotation marks are not needed to escape ordinary spaces.

## 4. Understanding the solution

I eventually used:

```bash
cat ./"--spaces in this filename--"
```

This worked!

There are two important things happening here.

**First: `./`**

The `./` means the file is located in the current working directory.

It also means the resulting path starts with `./` rather than `-`, avoiding the problem of the filename being mistaken for an option.

**Second: Double quotation marks**

The quotation marks tell the shell to treat the filename, including all its spaces, as one argument.

Without quotation marks, the shell would split the filename at each space.

## 5. What I learned

| Concept | What it means |
| ------- | ------------- |
| `cat` | Reads and displays file contents. |
| `ls` | Lists files and directories. |
| `./` | Refers to the current directory. |
| `"` | Groups text into a single shell argument. |
| `\` | Escapes special characters, including spaces. |
| `-` | Often introduces command-line options. |

Another useful technique I discovered is the `--` separator.

For example:

```bash
cat -- "--spaces in this filename--"
```

The `--` tells the command that option processing has ended. Anything after it is treated as an argument rather than an option.

## 6. Key takeaway

This level taught me that filenames are not always straightforward to work with.

When dealing with spaces, I need to understand how the shell separates arguments.

When dealing with filenames beginning with hyphens, I need to understand how commands distinguish filenames from options.

Most importantly, I learned not to immediately look for the answer. Experimenting with commands, reading error messages and understanding why something fails is part of learning Linux.

---

**Status: Completed – Bandit Level 2**

*Note: The actual password is deliberately excluded from this write-up. Keep challenge credentials out of public GitHub repositories.*
