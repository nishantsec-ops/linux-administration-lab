
# Linux User and Group Management

## Objective
To perform basic user and group administration in a RHEL 10 environment.

## Tasks Performed
- Created Linux users.
- Created groups.
- Added users to groups.
- Verified user and group information.

## Commands Used

```bash
sudo groupadd sales
sudo useradd user1
sudo usermod -aG sales user1
id user1
getent group sales
```

## Verification
The `id` command was used to verify the user's group membership.

The `getent group` command was used to check group information.

## Practical Evidence

![User and Group Management](../screenshots/user-group-verification.png)

## Result
User and group administration commands were practised and verified in the RHEL 10 lab environment.

