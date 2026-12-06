
# Linux User and Group Management | RHEL 10

## Objective

To understand Linux user and group administration and manage supplementary group membership in a RHEL 10 environment.

## Concepts Covered

- Linux user management
- Linux group management
- User and group identification
- Supplementary group membership

## Commands and Explanations

### 1. Create a Group

```bash
sudo groupadd sales
```

Creates a new group named `sales`.

### 2. Create a User

```bash
sudo useradd user1
```

Creates a new Linux user named `user1`.

### 3. Add User to a Supplementary Group

```bash
sudo usermod -aG sales user1
```

Adds `user1` to the supplementary group `sales`.

- `-a` : Appends the group without removing existing supplementary groups.
- `-G` : Specifies supplementary groups.

### 4. Verify User Information

```bash
id user1
```

Displays the user's UID, primary GID and supplementary groups.

### 5. Verify Group Information

```bash
getent group sales
```

Displays information about the `sales` group, including its listed members.

## Verification

The following commands can be used to verify user creation and group membership:

```bash
id user1
getent group sales
```

## Expected Outcome

The user should be listed as a member of the `sales` supplementary group.

## Key Learning

Understanding how Linux users and groups work is important for managing access and permissions in a Linux system.
