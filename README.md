# Deployment Guide

This repository uses a custom-named Docker Compose file (`{STACK_NAME.yaml`) to manage the services. Follow the instructions below to get the stack up and running.

---

## How to Start the Services

Since the file is not named the default `docker-compose.yaml`, you have two ways to run it:

### 1. Using the filename flag (Recommended)
You can point Docker directly to the specific file using the `-f` flag. This is the best method if you want to keep the original filenames.

```bash
docker-compose -f STACK_NAME.yaml up -d
```

### 2. Renaming to default
If you prefer using the shorter docker-compose up command, you can rename the file to the standard naming convention:

```bash
mv STACK_NAME.yaml docker-compose.yaml
docker-compose up -d
```

