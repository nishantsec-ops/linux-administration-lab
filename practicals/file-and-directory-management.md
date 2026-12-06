
# Linux File and Directory Management | RHEL 10

## Objective

To understand and practise basic file and directory management operations in RHEL 10.

## Concepts Covered

- Present working directory
- Listing files and directories
- Creating files and directories
- Copying files
- Moving files
- Viewing file contents
- Removing files

## Commands and Explanations

### 1. Display Current Directory

```bash
pwd
```

Displays the present working directory.

### 2. List Directory Contents

```bash
ls -l
```

Displays files and directories with detailed information.

### 3. Create a Directory

```bash
mkdir testdir
```

Creates a directory named `testdir`.

### 4. Create an Empty File

```bash
touch file1.txt
```

Creates an empty file named `file1.txt` if it does not exist.

### 5. Copy a File

```bash
cp file1.txt file2.txt
```

Creates a copy of `file1.txt` named `file2.txt`.

### 6. Move a File

```bash
mv file2.txt testdir/
```

Moves `file2.txt` into the `testdir` directory.

### 7. View File Contents

```bash
cat file1.txt
```

Displays the contents of `file1.txt`.

### 8. Remove a File

```bash
rm file1.txt
```

Removes the specified file.

## Verification

Use the following commands to inspect directory contents and confirm file operations:

```bash
pwd
ls -l
ls -l testdir/
```

## Key Learning

Linux command-line tools can be used to create, inspect, copy, move and remove files and directories.

