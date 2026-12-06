
# Troubleshooting Case: SFTP Permission Denied | RHEL 10

## Problem

An SFTP user encountered a Permission Denied error while attempting to access or transfer files.

## Possible Causes

- Incorrect file or directory permissions.
- Incorrect file or directory ownership.
- Missing user or group access.
- Restrictive parent directory permissions.
- SSH or SFTP configuration restrictions.

## Diagnostic Commands

### 1. Identify Current User

```bash
whoami
```

Displays the username of the currently logged-in user.

### 2. Check User and Group Information

```bash
id
```

Displays the user's UID, primary group and supplementary group memberships.

### 3. Check Current Working Directory

```bash
pwd
```

Displays the current working directory.

### 4. Inspect Directory Permissions and Ownership

```bash
ls -ld /path/to/directory
```

Displays permissions, ownership and other details of the specified directory.

### 5. Inspect File Permissions and Ownership

```bash
ls -l /path/to/file
```

Displays file permissions, ownership and other details.

Replace `/path/to/directory` and `/path/to/file` with the actual paths.

## Troubleshooting Approach

1. Identify the affected SFTP user.
2. Check the user's UID and group memberships.
3. Inspect the permissions of the target directory.
4. Check the file and directory ownership.
5. Review parent directory permissions.
6. Check relevant SSH/SFTP configuration restrictions if filesystem permissions appear correct.
7. Apply necessary permission or ownership changes only after identifying the cause and confirming authorisation.
8. Test SFTP access again.

## Verification

Inspect file and directory permissions:

```bash
ls -ld /path/to/directory
ls -l /path/to/file
```

Verify that the affected user has the required access to the target location.

## Conclusion

This case documents a structured approach to investigating SFTP access issues by examining Linux permissions, ownership, user groups and relevant access restrictions.
