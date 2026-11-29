## AWS Systems Manager (SSM) – Session Manager

### 1. Start SSM Session

Connect to an EC2 instance using AWS Systems Manager Session Manager without SSH.

```bash
aws ssm start-session \
  --target i-0753beff7e5dd0be7 \
  --region ap-southeast-1
```

### 2. Check SSM Agent Status

Check whether the SSM Agent service is running.

```bash
sudo systemctl status snap.amazon-ssm-agent.amazon-ssm-agent.service
```

### 3. Check SSM Agent Installation

Check the installed SSM Agent package and version.

```bash
snap list amazon-ssm-agent
```

### 4. Check SSM Agent Process

Check whether the SSM Agent process is running.

```bash
ps aux | grep ssm
```

### Summary

| Command | Purpose |
|---|---|
| `aws ssm start-session` | Connect to EC2 using Session Manager |
| `systemctl status` | Check SSM Agent service status |
| `snap list` | Check SSM Agent installation and version |
| `ps aux \| grep ssm` | Check running SSM Agent processes |