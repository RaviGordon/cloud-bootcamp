# Exercise: File Permissions

## Introduction

Understanding and managing file permissions in Linux is a critical skill for system administration, security, and effective file management.

This exercise will guide you through a series of tasks to manipulate file permissions for a file named `class_notes.txt` using both numeric and symbolic permission notation.

## Tasks

**Objective:** Ensure that everyone can read `class_notes.txt`, but no one can write to or execute it.

### Task 1: Making `class_notes.txt` Readable by Everyone

**Check current permissions:**

```bash
ls -l class_notes.txt
```

![Check current permissions](Images/check-1.png)

**Change the file permissions to read-only for all users using numeric mode:**

```bash
chmod 444 class_notes.txt
```

![Read-only permissions](Images/readable.png)

**Verify permissions:**

```bash
ls -l class_notes.txt
```

![Verify permissions](Images/verify-1.png)

### Task 2: Allowing the Owner to Write

**Objective:** Permit the file owner to edit `class_notes.txt`, while keeping it readable by everyone.

**Check current permissions:**

```bash
ls -l class_notes.txt
```

![Check current permissions](Images/check-2.png)

**Apply the numeric mode command to modify the permissions:**

```bash
chmod 644 class_notes.txt
```

![Owner write permissions](Images/owner-write.png)

**Verify changes:**

```bash
ls -l class_notes.txt
```

![Verify permissions](Images/verify-2.png)

### Task 3: Making `class_notes.txt` Executable by the Owner

**Objective:** Allow the owner to execute `class_notes.txt` as a script.

![Owner execute permissions](Images/owner-execute.png)

### Task 4: Adding Execute Permissions for the Group

**Objective:** Add execute permissions for the group to `class_notes.txt`.

You can use the following symbolic mode command:

```bash
chmod g+x class_notes.txt
```

### Task 5: Revoking Write Access from the Group

**Objective:** Ensure the group cannot modify `class_notes.txt`.

![Revoking group write permissions](Images/revoke.png)

## Adding Class Notes for File Permissions

![Adding class notes using Nano](Images/nano.png)

### Showing the Contents of `class_notes.txt`

![Contents of class_notes.txt](Images/class-notes-1.png)

## Understanding File Permissions

### Numeric Mode

In numeric mode, permissions are represented by three digits:

- First digit: Owner permissions
- Second digit: Group permissions
- Third digit: Others permissions

Each digit is calculated by adding:

- `4` for read permission
- `2` for write permission
- `1` for execute permission

**Examples:**

- `644` = Owner can read and write (6), Group can read (4), Others can read (4).
- `755` = Owner can read, write, and execute (7), Group can read and execute (5), Others can read and execute (5).

### Symbolic Mode

In symbolic mode, permissions are modified using symbols:

| Symbol | Meaning |
|---|---|
| `u` | User/Owner |
| `g` | Group |
| `o` | Others |
| `a` | All |

**Operators:**

| Operator | Meaning |
|---|---|
| `+` | Add permission |
| `-` | Remove permission |
| `=` | Set exact permission |

**Examples:**

- `u+x`: Add execute permission for the owner.
- `g-w`: Remove write permission from the group.
- `a=r`: Set read-only permission for all.

## What This Exercise Teaches You

- **Permission Management:** How to modify file permissions using both numeric and symbolic notation.
- **Security Principles:** Understanding the importance of appropriate access controls.
- **File System Operations:** Practical experience with common file permission commands.
- **Verification Practices:** The importance of verifying changes after making modifications.