
# Troubleshooting Case: SFTP Permission Denied | RHEL 10

## Problem
An SFTP user encountered a Permission Denied error while trying to access or transfer files.

## Possible Causes
- Incorrect file or directory permissions.
- Incorrect ownership.
- User does not have the required access.
- Parent directory permissions are restrictive.

## Diagnostic Commands

```bash
whoami
id
pwd
ls -ld /path/to/directory
ls -l /path/to/file
```

## Troubleshooting Approach

1. Identify the affected user.
2. Check user group membership.
3. Inspect directory and file permissions.
4. Verify file and directory ownership.
5. Apply the required permission changes, if authorised.
6. Test SFTP access again.

## Verification

Check permissions and ownership using:

```bash
ls -ld /path/to/directory
ls -l /path/to/file
```

## Conclusion

This case demonstrates a structured approach to investigating SFTP access issues using Linux permissions, ownership and user access checks.
