# OverTheWire Bandit – Level 1

## Objective

The objective of Bandit Level 1 is to retrieve the password for the next level.

After logging in as `bandit1`, I needed to locate and read a file in my home directory. The challenge was that the file was named `-`, rather than having a conventional filename.

## 1. Connecting to the server

I connected to the Bandit server using SSH:

```bash
ssh bandit1@bandit.labs.overthewire.org -p 2220
```

Once connected, I navigated to the home directory:

```bash
cd /home/bandit1
```

I listed the directory contents:

```bash
ls
```

The output showed:

```text
-
```

This meant the file was literally named `-`.

## 2. Understanding the problem

My first instinct was to use `cat` to read the file, as `cat` is used to display file contents.

However, using:

```bash
cat -
```

does not read a file named `-`.

This is because many Linux commands interpret a standalone `-` as standard input (stdin), rather than as a filename.

I also experimented with quotation marks:

```bash
cat "-"
```

But quotation marks alone do not change how `cat` interprets the filename.

I tried other options, including `-i`, `-p` and `--p`, but these were not valid options for `cat`.

## 3. The solution

The important thing I learned was that I could use a relative path to distinguish the filename from a command-line option or special argument.

I ran:

```bash
cat ./-
```

This successfully displayed the file contents and revealed the password for Bandit Level 2.

## 4. Key concepts learned

**`cat`**

Displays the contents of a file.

**`ls`**

Lists files and directories in the current directory.

**Standard input (stdin)**

A standalone `-` is commonly interpreted by Unix commands as a reference to standard input.

**Relative paths**

`./` refers to the current working directory.

Therefore:

```bash
./-
```

means the file named `-` in the current directory.

**Quoting filenames**

Quotation marks protect filenames containing spaces or special shell characters, but they do not necessarily override how a command interprets its arguments.

## 5. What I learned

This challenge taught me that knowing a command is not enough; understanding how it interprets its arguments is equally important.

I initially assumed that putting quotation marks around `-` would make Linux recognise it as a filename. The key was understanding the difference between a filename and a special argument.

A useful technique to remember is:

```bash
cat ./filename
```

This can also help when dealing with filenames beginning with a hyphen.

**Status: Completed – Bandit Level 1.**

*Note: The actual password is deliberately excluded from this write-up. Keep challenge credentials out of public GitHub repositories.*
