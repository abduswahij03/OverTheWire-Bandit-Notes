# OverTheWire Bandit – Level 5 → Level 6

## Objective

Find the file that meets all the following conditions:

- Human-readable.
- Exactly 1,033 bytes in size.
- Not executable.

The file could be located inside one of the directories within `~/inhere`.

## 1. Exploring the directories

I started by listing the contents of the `inhere` directory:

```bash
ls
```

This showed 20 directories, named `maybehere00` through `maybehere19`.

I then started inspecting the directories and their contents individually:

```bash
ls maybehere00
ls maybehere01
```

I also used:

```bash
ls -l
```

The `-l` option displays a long listing, including file permissions, ownership and file sizes in bytes.

### Understanding permissions

The permissions shown by `ls -l` are split into three groups:

- Owner permissions.
- Group permissions.
- Other users' permissions.

The symbols mean:

| Symbol | Meaning |
|---|---|
| `r` | Read |
| `w` | Write |
| `x` | Execute |
| `-` | Permission not granted |

For example:

```text
-rw-r--r--
```

This means the owner can read and write, while the group and other users can only read.

I initially spent time trying to understand how to identify whether a file was executable.

## 2. Understanding the `test` command

I experimented with:

```bash
test ./file1
```

However, this did not check whether the file was executable. It simply tested whether the supplied string was non-empty.

I also tried:

```bash
test -X ./file1
```

This failed because uppercase `-X` is not the correct test operator.

The correct operator for checking whether a file is executable is:

```bash
test -x ./file1
```

The important distinction is that `-x` checks execute permission, rather than whether the file merely exists.

## 3. Confusing `size` with `find -size`

One of my biggest points of confusion was the size requirement.

I tried commands such as:

```bash
size maybehere1
size ./-file1
```

I also looked at the `size` manual.

The problem was that I was confusing two different things:

- `size` is a separate command used to display information about sections in executable and object files.
- `-size` is a search condition belonging to the `find` command.

The challenge was asking me to find a file based on its size, so `find -size` was the relevant feature.

### Understanding `find`

The general structure is:

```bash
find [starting-point] [expression]
```

For example:

```bash
find . -size 1033c
```

Breaking this down:

- `find` searches for files and directories.
- `.` means start searching from the current directory.
- `-size` tells `find` to filter results by size.
- `1033c` means exactly 1,033 bytes.

The `c` suffix means bytes.

Other size suffixes include:

- `k` – kilobytes.
- `M` – megabytes.
- `G` – gigabytes.

You can also use prefixes:

- `+` means greater than the specified size.
- `-` means less than the specified size.

For the `c` suffix, the byte count is exact.

## 4. Learning to use manual pages

I tried different variations of the `man` command while looking for information.

I learned that:

```bash
man find
```

opens the manual page for `find`.

I initially misunderstood how to search within manual pages.

Once inside a manual page, I can search for a term by typing:

```text
/size
```

Then press Enter.

Useful navigation keys:

- `n` – next match.
- `N` – previous match.
- `q` – quit the manual page.

This is useful because manual pages can contain a lot of information, and searching for a particular option is often quicker than reading everything.

## 5. My first search attempt

At one point, I entered:

```bash
cd maybehere01
```

Then tried:

```bash
find . -size 1033c
```

It returned nothing.

The reason was that I had restricted the search to the current directory, `maybehere01`.

The target file was elsewhere.

This taught me that the starting point matters when using `find`.

If I want to search all the directories underneath `inhere`, I should run the command from `inhere` itself.

## 6. Using `less` and experimenting with a pipeline

I also experimented with:

```bash
ls ... | less
```

I was learning how to inspect longer output and navigate through it.

I then tried:

```bash
ls ... | less | find . -size 1033c
```

This eventually returned:

```text
./maybehere07/.file2
```

An important thing I learned afterwards was that this pipeline did not work in the way I initially imagined.

`find` does not use the output from `less` as its search location. It independently searches the current directory because I supplied `.` to it.

In other words, the `find` command was doing the actual search, not filtering the output of `less`.

This was a useful lesson about pipes (`|`): they pass one command's standard output into another command's standard input, but the next command must actually be designed to use that input.

## 7. Reading the discovered file

Once I had the path, I used:

```bash
cat ./maybehere07/.file2
```

This displayed the contents of the file and gave me the password for the next level.

I am deliberately not including the password in these notes.

## Questions and mistakes I learned from

**Why did `find . -size 1033c` return nothing?**

Because I was inside `maybehere01`. The command only searched from that directory downwards, rather than searching all of `inhere`.

**Why couldn't I use `size` to find the file?**

Because `size` and `find -size` are different. The latter is a search predicate used by `find`.

**Does `test ./file1` check whether a file is executable?**

No. Use `test -x ./file1` to check execute permission.

**Why did `test -X` fail?**

Because the correct operator is lowercase `-x`, not uppercase `-X`.

**What does `.` mean in `find .`?**

It means the current working directory. It tells `find` where to begin searching.

**Why did the pipeline return a result?**

Because `find` independently searched the current directory. It wasn't actually processing the output of `less`.

**What does the `c` mean in `1033c`?**

It specifies bytes, allowing an exact byte-size search.

## Lessons learned

- Read the challenge instructions carefully and keep the conditions in mind.
- I initially forgot that I needed a file exactly 1,033 bytes in size. I later started thinking the file needed to be smaller than 1,033 instead. This reminded me why reading and referring back to the instructions matters.
- Searching from the correct directory is important.
- `find` can search through multiple subdirectories without manually opening each one.
- `ls -l` helps inspect permissions and file sizes.
- `test -x` checks whether a file is executable.
- `man` pages are useful, and searching inside them makes finding specific options easier.
- `less` helps navigate long output.
- A pipe passes output between commands, but the receiving command must actually use that input.
- Similar-looking command names and options can have completely different purposes.

## Key takeaway

This level taught me that Linux is not just about memorising commands. It is about understanding what each command does, what directory it operates in, and how its options change its behaviour.

I initially tried to solve the challenge by manually inspecting directories and experimenting with commands I did not fully understand. Eventually, I learned that `find` could search recursively using specific conditions.

The biggest lesson was to slow down, read the requirements properly, and understand the commands rather than just trying random variations.

**Status: Completed – Bandit Level 5**

*Note: The actual password is deliberately excluded from this write-up. Keep challenge credentials out of public GitHub repositories.*
