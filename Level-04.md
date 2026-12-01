# Bandit Level 4 – Human-readable files

## Objective

The objective of this level was to find the password for the next level.

The password was stored in one of the files inside the `inhere` directory.

There were ten files, and most of them contained data that wasn't human-readable.

This level introduced me to:

- The `file` command.
- Identifying file types.
- ASCII text and binary data.
- Using command history with the Up Arrow.
- Working with filenames beginning with hyphens.

## 1. Connecting to Bandit Level 4

I connected using SSH:

```bash
ssh bandit4@bandit.labs.overthewire.org -p 2220
```

After logging in, I listed the home directory:

```bash
ls
```

Output:

```text
inhere
```

I entered the directory:

```bash
cd inhere
```

Then listed its contents:

```bash
ls
```

Output:

```text
-file00  -file01  -file02  -file03  -file04
-file05  -file06  -file07  -file08  -file09
```

There were ten files to investigate.

## 2. Investigating the files

I initially tried:

```bash
cat ./file00
```

This failed because the actual filename was `-file00`, not `file00`.

I corrected this by using:

```bash
cat ./"-file00"
```

This worked, but displayed strange characters.

I repeated the process with other files and noticed that most produced unreadable output.

This made me realise that not every file contains ordinary text.

## 3. Discovering the `file` command

I wanted to find a way to identify what type of data each file contained without opening them individually.

I initially tried:

```bash
type ./-file07
```

This failed:

```text
-bash: type: ./-file07: not found
```

I learned that `type` is a Bash command used to identify commands, aliases, functions and built-ins. It isn't designed to identify the type of an ordinary file.

I then tried:

```bash
file ./-file07
```

Output:

```text
./-file07: ASCII text
```

This was different from the previous files, which produced unreadable characters when opened with `cat`.

I also tested another file:

```bash
file ./-file02
```

Output:

```text
./-file02: Non-ISO extended-ASCII text, with NEL line terminators, with escape sequences
```

This showed me that the `file` command can provide information about a file's contents and format.

## 4. Understanding ASCII and binary data

### ASCII text

ASCII is a character encoding that represents text using numerical values.

For example, ordinary English letters, numbers and punctuation can be represented using ASCII.

When a file contains readable ASCII text, commands such as `cat` can display its contents normally.

### Binary data

Binary files contain data that isn't necessarily intended to be displayed as ordinary text.

When using `cat` on these files, the terminal may display strange symbols or unreadable characters.

This helped explain why some of the files looked completely different when I opened them.

## 5. Learning the Up Arrow

Another useful thing I learned during this level was the Up Arrow key.

Instead of typing the same command repeatedly, I could press the Up Arrow to retrieve a previous command.

For example, after running:

```bash
cat ./"-file00"
```

I could press the Up Arrow, edit the filename and run the command again.

This made experimenting with multiple files much quicker.

It also introduced me to command-line history, which is useful when working in a terminal.

## 6. What I learned

| Command / Key | Purpose |
|---|---|
| `ls` | Lists files and directories. |
| `cd` | Changes directory. |
| `cat` | Displays file contents. |
| `file` | Identifies a file's type and format. |
| `type` | Identifies commands, aliases and shell functions. |
| `./` | Refers to the current directory. |
| Up Arrow | Retrieves previously entered commands. |

## 7. Key takeaway

This level taught me that files can contain different types of data, and that I shouldn't assume everything is readable text.

I also learned to use `file` to investigate files before trying to read their contents.

The Up Arrow was another small but useful discovery because it made repeating commands much easier.

**Status: Completed – Bandit Level 4**

*Note: The actual password is deliberately excluded from this write-up. Keep challenge credentials out of public GitHub repositories.*
