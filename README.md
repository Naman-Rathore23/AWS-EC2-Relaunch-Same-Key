# Project 8: Terminate & Relaunch EC2 with Same Key Pair

## Objective
Terminate an existing EC2 instance and launch a new one using the same key pair for SSH connection.

---

## Steps
1. Terminate old EC2 instance.
2. Launch a new EC2 instance (Amazon Linux 2023, t2.micro).
3. Select the **same key pair** created earlier.
4. Assign public IP and allow SSH in Security Group.
5. Connect to the new instance via SSH.

---

## Screenshots
- Old instance terminated

![](./AWS-EC2-Relaunch-Same-Key/Screenshots/Old-Instance-Terminated.png)

- New instance running

![](./AWS-EC2-Relaunch-Same-Key/Screenshots/New-Instance-Running.png)

- SSH connected successfully

![](./AWS-EC2-Relaunch-Same-Key/Screenshots/SSH-Connected.png)


---

## Key Learnings
- How to reuse an existing key pair
- Difference between terminated and newly launched instance
- Managing SSH connections after relaunch
