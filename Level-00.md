# OverTheWire Bandit – Level 0

## Objective

The first challenge was to connect to the OverTheWire Bandit server using SSH and retrieve the password needed to access the next level.

This was my first practical experience using SSH from a Linux terminal.

## 1. Connecting through SSH

I started by attempting to connect using:

```bash
ssh -p 2220 bandit0@bandit.labs.overthewire.org
```

The command contains three important parts:

- `ssh` – starts a Secure Shell connection.
- `-p 2220` – specifies the port to connect through.
- `bandit0@bandit.labs.overthewire.org` – specifies the username and remote server.

I initially struggled with the connection and received several permission-denied messages.

I also experimented with different command arrangements, which helped me understand that the order and meaning of SSH arguments matter.

## 2. Understanding SSH ports

One mistake I made was attempting to connect without specifying port 2220.

For example:

```bash
ssh bandit1@bandit.labs.overthewire.org
```

This attempted to use the default SSH port, 22.

The server returned a message explaining that port 22 was not intended for the Bandit game.

The correct connection format was:

```bash
ssh -p 2220 username@bandit.labs.overthewire.org
```

**Key takeaway:** SSH normally uses port 22 by default, but a server can be configured to listen on a different port.

## 3. Understanding the remote environment

After accessing the Bandit environment, I experimented with navigating the filesystem.

I used:

```bash
cd /home
```

Then:

```bash
cd bandit1
```

And:

```bash
ls
```

This displayed a file named `-`.

I also experimented with commands such as:

```bash
man cat
man cd
help cd
```

An interesting discovery was that `cd` did not have a manual entry.

However, using:

```bash
help cd
```

displayed its documentation.

This introduced me to the difference between shell built-in commands and external programs.

## 4. Shell built-ins versus external commands

I discovered that not every command works in the same way.

For example:

- `cd` is a shell built-in command.
- `cat` is an external utility.
- `help` provides information about shell built-ins.
- `man` displays manual pages for commands and utilities.

This helped me understand why `man cd` did not work in my terminal, while `help cd` did.

## 5. Retrieving the password

After navigating back to my home directory, I found a file called `readme`.

I used:

```bash
ls
```

Then:

```bash
cat readme
```

The file displayed a welcome message and the password required for the next level.

## 6. Key concepts learned

**SSH:** A protocol used to securely access remote machines.

**Ports:** Numbers used to identify services running on a machine. Bandit uses port 2220 rather than the default SSH port 22.

**`cd`:** Changes the current working directory.

**`ls`:** Lists files and directories.

**`cat`:** Displays file contents.

**`man`:** Opens manual pages.

**`help`:** Displays information about shell built-in commands.

**Shell built-ins:** Commands implemented directly by the shell rather than separate executable programs.

## 7. What I learned

This challenge introduced me to remote access through SSH and basic Linux navigation.

Initially, I struggled with the SSH syntax and misunderstood how ports were specified. I also learned that commands such as `cd` are built into the shell and therefore have their own help documentation.

Although this was an introductory challenge, it gave me a foundation for understanding how to interact with remote Linux systems through a terminal.

**Status: Completed – Bandit Level 0.**
