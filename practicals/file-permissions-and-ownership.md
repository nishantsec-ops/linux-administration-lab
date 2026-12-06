
# Linux File Permissions and Ownership | RHEL 10

## Objective

To understand Linux file permissions and ownership and learn how to manage access using chmod and chown.

## Concepts Covered

Linux permissions control who can access files and directories.

There are three permission categories:

- User (Owner)
- Group
- Others

### Basic Permissions

| Permission | Symbol | Numeric Value |
|---|---|---:|
| Read | r | 4 |
| Write | w | 2 |
| Execute | x | 1 |

## Commands and Explanations

### 1. View File Permissions

```bash
ls -l testfile.txt
```

Displays file permissions, ownership, group and other file information.

### 2. Set Permissions to 755

```bash
chmod 755 testfile.txt
```

Permission breakdown:

- Owner: Read, Write, Execute (7)
- Group: Read, Execute (5)
- Others: Read, Execute (5)

### 3. Set Permissions to 644

```bash
chmod 644 testfile.txt
```

Permission breakdown:

- Owner: Read, Write (6)
- Group: Read (4)
- Others: Read (4)

### 4. Change File Ownership

```bash
sudo chown user1 testfile.txt
```

Changes the file owner to `user1`.

### 5. Verify Permissions and Ownership

```bash
ls -l testfile.txt
```

Displays the updated permissions and ownership.

## Understanding chmod and chown

- chmod: Changes file or directory permissions.
- chown: Changes file or directory ownership.

## Verification

Use `ls -l` to inspect the file permissions and ownership after making changes.

## Key Learning

Understanding Linux permissions and ownership helps administrators control access to files and directories.
