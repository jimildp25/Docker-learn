# My Docker Fundamentals Lab Notes

A personal engineering log documenting my hands-on exploration of Docker images, container lifecycles, and background processes.

---

## 🏗️ 1. Docker Images & The Layered File System

An **Image** is a read-only, immutable template made of stacked filesystems. A **Container** is a running instance of that image with a 
thin **writable layer** added on top.

```text
┌─────────────────────────────────┐
│     Writable Container Layer    │ <-- (App writes, logs, temp data)
├─────────────────────────────────┤
│      Nginx Layer (Read Only)    │
├─────────────────────────────────┤
│     Alpine/Ubuntu (Base OS)     │ <-- (Shared immutable foundation)
└─────────────────────────────────┘
```

### Key Lab Observations
* **Size Differences**: Running `docker images` revealed that `alpine` is ~5MB while `ubuntu` is ~75MB. Alpine achieves this by replacing 
the massive core utilities with `busybox` and `musl`.
* **Image History & Layers**: Running `docker image history nginx` showed me that metadata commands like `ENV` or `EXPOSE` create `0B` 
layers, while file changes create layers with physical size.

---

## 🔄 2. Mastering the Container Lifecycle

Containers move through hidden states that can be tracked via `docker ps -a`. 

```text
           [ Create ]
               │
               ▼
   ┌───────────────────────┐
   │        Created        │
   └───────────────────────┘
               │  ▲
         Start │  │ Stop
               ▼  │
   ┌───────────────────────┐   Pause    ┌───────────────────────┐
   │        Running        │───────────>│        Paused         │
   └───────────────────────┘<───────────└───────────────────────┘
         │           │        Unpause
    Kill │           │ Process Ends
         ▼           ▼
   ┌───────────────────────┐
   │        Exited         │
   └───────────────────────┘
               │
               ▼
          [ Remove ]
```

### Commands Executed During This Lab:
```bash
# Lifecycle flow
docker create --name life-cycle-demo alpine sleep 100
docker start life-cycle-demo
docker pause life-cycle-demo
docker unpause life-cycle-demo
docker stop life-cycle-demo
docker restart life-cycle-demo
docker kill life-cycle-demo
docker rm life-cycle-demo
```

---

## 🛠️ 3. Operations & Inspection in Running Containers
```bash
# Running Nginx in background (detached mode)
docker run -d --name web-server nginx

# Tracking real-time logs (follow mode)
docker logs -f web-server

# Entering the container filesystem
docker exec -it web-server bash

# Extracting container network metadata directly
docker inspect --format='{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web-server
```

---

## ⚠️ Troubleshooting Log & Lessons Learned

### Issue Encountered: Unable to delete image due to conflict
When running `docker rmi ubuntu`, I hit the following error:
```text
Error response from daemon: conflict: unable to delete ubuntu:latest (must be forced) - container c24631817b02 is using its referenced 
image
```

### The Fix and Concept Learned:
I ran `docker ps -a` and discovered that stopped or broken containers (like a container named `infallible_mcnulty` that failed due to a 
typo command) still lock the base image on disk. To safely delete the image without using force, I had to prune the stale containers 
first:
```bash
docker container prune
docker rmi ubuntu
```

