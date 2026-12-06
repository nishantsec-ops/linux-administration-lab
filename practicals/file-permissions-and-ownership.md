
# Linux File Permissions and Ownership | RHEL 10

## Objective
To understand and manage Linux file permissions and ownership.

## Concepts

Linux permissions are divided into three categories:

- User (Owner)
- Group
- Others

The three basic permissions are:

- Read (r) = 4
- Write (w) = 2
- Execute (x) = 1

## Commands Used

### 1. View permissions
```bash
ls -l
```

### 2. Change permissions
```bash
chmod 755 testfile.txt
```

### 3. Set read and write permissions
```bash
chmod 644 testfile.txt
```

### 4. Change file ownership
```bash
sudo chown user1 testfile.txt
```

### 5. Verify permissions
```bash
ls -l testfile.txt
```

## Understanding Permission Values

| Permission | Meaning |
|---|---|
| 755 | Owner: rwx, Group: r-x, Others: r-x |
| 644 | Owner: rw-, Group: r--, Others: r-- |

## Verification

The `ls -l` command displays file permissions and ownership.

## Result

Practised Linux file permission management using chmod and ownership management using chown.
