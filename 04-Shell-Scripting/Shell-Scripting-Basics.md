# Shell Scripting Basics

Shell scripting automates command-line tasks. The examples below use Bash.

## 1. Create and run a script

Create a file:

```bash
nano hello.sh
```

Add:

```bash
#!/bin/bash
echo "Hello, Linux!"
```

Run it:

```bash
chmod +x hello.sh
./hello.sh
```

The first line is called the shebang. It tells the operating system which interpreter should run the script.

You can also run it with:

```bash
bash hello.sh
```

## 2. Variables

```bash
name="Yogesh"
echo "Hello, $name"
```

Do not put spaces around the equals sign when assigning a shell variable.

## 3. Read user input

```bash
#!/bin/bash
read -r -p "Enter your name: " name
echo "Welcome, $name"
```

## 4. Conditions

```bash
#!/bin/bash
read -r -p "Enter a number: " number

if [ "$number" -gt 10 ]; then
  echo "Greater than 10"
else
  echo "10 or less"
fi
```

Common numeric operators: `-eq` equal, `-ne` not equal, `-gt` greater than, `-lt` less than, `-ge` greater than or equal, `-le` less than or equal.

For strings, common tests include `=`, `!=` and `-z` (empty string).

## 5. Loops

For loop:

```bash
for name in Linux Git Docker; do
  echo "$name"
done
```

While loop:

```bash
count=1
while [ "$count" -le 3 ]; do
  echo "$count"
  count=$((count + 1))
done
```

## 6. Script arguments

```bash
#!/bin/bash
echo "Script name: $0"
echo "First argument: $1"
echo "Number of arguments: $#"
echo "All arguments: $@"
```

Run with `bash args.sh hello world`.

## 7. Exit status

A command's exit status is available in `$?`. Usually, 0 means success and a non-zero value means failure.

```bash
mkdir test-folder
if [ "$?" -eq 0 ]; then
  echo "Directory created"
else
  echo "Directory creation failed"
fi
```

A clearer pattern is to check the command directly:

```bash
if mkdir test-folder; then
  echo "Directory created"
else
  echo "Could not create directory"
fi
```

## 8. Functions

```bash
greet() {
  echo "Hello, $1"
}

greet "Yogesh"
```

Functions help reuse logic and keep scripts organised.

## 9. Useful automation patterns

Check whether a service is active:

```bash
#!/bin/bash
if systemctl is-active --quiet ssh; then
  echo "SSH service is running"
else
  echo "SSH service is not running"
fi
```

Create a timestamped backup copy:

```bash
#!/bin/bash
source_file="/var/log/syslog"
backup_file="$HOME/syslog-$(date +%Y%m%d-%H%M%S).bak"

if [ -f "$source_file" ]; then
  cp "$source_file" "$backup_file"
  echo "Backup saved to $backup_file"
else
  echo "Source file not found: $source_file" >&2
  exit 1
fi
```

## 10. Safer scripting habits

- Quote variables: use `"$file"` to handle spaces safely.
- Use absolute paths for scheduled jobs.
- Check that files and directories exist before operating on them.
- Print useful error messages to standard error with `>&2`.
- Use meaningful exit codes.
- Test scripts with non-production data first.
- Consider `set -euo pipefail` for scripts where its behaviour is understood; it can make scripts exit on certain errors or unset variables, but it does not replace proper error handling.

## Interview revision

**Q: What is a shebang?**  
A: The first line of a script that specifies the interpreter, for example `#!/bin/bash`.

**Q: How do you make a script executable?**  
A: Use `chmod +x script.sh`, then run `./script.sh`.

**Q: What does `$?` contain?**  
A: The exit status of the most recently executed command.

**Q: Difference between `$1` and `$@`?**  
A: `$1` is the first positional argument; `$@` represents all positional arguments.

---
