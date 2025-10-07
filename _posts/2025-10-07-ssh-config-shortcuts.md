---
layout: post
title: "SSH Config File Shortcuts"
date: 2025-10-07 14:30:00 +1000
categories: linux ssh networking
tags: [ssh, productivity, linux]
---


Disclaimer: This is a test article, written by AI. The goal is to test my Jekyll deployment.

Stop typing long SSH commands! Use your `~/.ssh/config` file to create shortcuts.

## The Problem

Typing this every time is tedious:
```bash
ssh -i ~/.ssh/mykey.pem user@my-long-server-name.example.com -p 2222
```

## The Solution

Add this to `~/.ssh/config`:

```
Host myserver
    HostName my-long-server-name.example.com
    User user
    Port 2222
    IdentityFile ~/.ssh/mykey.pem
```

Now just type:
```bash
ssh myserver
```

## Bonus Tips

**Multiple servers with similar config:**
```
Host *.example.com
    User admin
    IdentityFile ~/.ssh/work_key.pem
```

**Jump host/bastion:**
```
Host internal-server
    HostName 10.0.1.50
    ProxyJump bastion.example.com
```

**Keep connections alive:**
```
Host *
    ServerAliveInterval 60
    ServerAliveCountMax 3
```

This keeps your SSH sessions from timing out during inactivity.

## Permission Reminder

Don't forget:
```bash
chmod 600 ~/.ssh/config
```

Your SSH client will complain if the permissions are too open!