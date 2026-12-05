[[Debug]]
  source: "Give Me 20 Minutes and I’ll Take You from Docker Beginner to Senior — Cloud X Berry"

# Docker Troubleshooting Field Guide

> [!ABSTRACT] The Golden Rule of Docker Debugging
> Before running a single command, identify **where** in the lifecycle the failure occurred: **Build**, **Start**, **Data**, or **Network**. Each stage fails differently, and pinpointing the stage immediately cuts your search space down.

## 1. Essential Debugging Toolkit

These core commands uncover almost any container issue.

### `docker logs` — What the App Said Before Breaking

Captures `stdout` and `stderr` from your container's main process.

```bash
# View full logs
docker logs <container_name>

# Follow logs in real-time (live tail)
docker logs -f <container_name>

# View only the last 50 lines (useful for long-running containers)
docker logs --tail 50 <container_name>

# View logs from the last 10 minutes
docker logs --since 10m <container_name>

# View combined logs across all services in a Compose stack
docker compose logs -f

```

> [!WARNING] Ephemeral Logs
> Under Docker's default logging driver, logs belong to the container. If you run `docker rm`, **the logs are deleted with it**. Always inspect logs before removing a failed container.

### `docker inspect` — How the Container Is Actually Configured

Prints complete low-level JSON metadata for containers, images, networks, and volumes. Use this on servers where you cannot see the original `Dockerfile` or `compose.yaml` to verify actual runtime reality vs. assumptions.

```bash
# Dump full JSON metadata
docker inspect <container_name>

# Filter output with grep
docker inspect <container_name> | grep -i -A 5 "Mounts"

# Extract specific values using Go templates
docker inspect --format='{{.State.ExitCode}}' <container_name>
docker inspect --format='{{.State.OOMKilled}}' <container_name>
docker inspect --format='{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <container_name>

```

### `docker stats` — Real-Time Resource Monitoring

Displays a live stream of CPU, memory, network I/O, and block (disk) I/O.

```bash
# Live streaming metrics for all running containers
docker stats

# Capture a single point-in-time snapshot
docker stats --no-stream

```

* **Climbing Memory:** Indicates a memory leak; the container risks being killed once it hits its memory limit.

* **CPU Pinned at 100%:** Points to an infinite loop or blocking operation.

* **High Block I/O:** Explains sluggish application performance caused by heavy disk reads/writes.

### `docker exec` & `docker debug` — Looking Inside a Container

Allows you to inspect files, test network connectivity, or verify environment variables from inside the container.

```bash
# Open an interactive shell (try sh if bash isn't installed)
docker exec -it <container_name> bash
docker exec -it <container_name> sh

# Run a single command without entering an interactive shell
docker exec <container_name> env

```

> [!TIP] Minimal / Distroless Images & Stopped Containers
> `docker exec` fails if the container is stopped or if the image lacks a shell (e.g., Alpine/Distroless). If using **Docker Desktop**, use `docker debug <container_name>`—it attaches an ephemeral toolbox (with `curl`, editors, etc.) to stopped or shell-less containers without modifying the image. *(Note: Not available on standalone Linux Docker Engine)*.

### `docker cp` & `docker export` — Extracting Files from Crashed Containers

Transfers files between your host and a container—**works even when the container is stopped**.

```bash
# Copy a config or log file OUT of a crashed container to your host
docker cp <container_name>:/var/log/app/error.log ./error.log

# Copy a patched file INTO a container from your host
docker cp ./fixed-config.yaml <container_name>:/app/config.yaml

# Export the entire container filesystem as a tar archive (excludes volumes)
docker export <container_name> -o container-fs.tar

```

## 2. Troubleshooting by Lifecycle Stage

### Stage 1: Build Failures

Build errors stem from your `Dockerfile`, build context, `compose.yaml` syntax, or registry authentication.

#### Debugging Broken Dockerfile Steps & Multi-Stage Builds

```bash
# Lint your Dockerfile for common issues before building
docker build --check .

# Disable condensed output to see full compiler/package manager errors
docker build --progress=plain .

# Build only up to a specific named stage (e.g., 'builder') to debug interactively
docker build --target builder -t debug-stage .
docker run --rm -it debug-stage sh

```

Once inside the half-built stage, manually run the failing command, test package/library fixes, and copy the working commands back into your `Dockerfile`.

#### Missing Files & Build Context Traps

Errors like `file not found` or `failed to compute cache key` mean Docker cannot locate a file inside the **build context** (the directory passed to `docker build`):

1. **Path Typos:** Verify relative paths in `COPY` / `ADD` instructions.

2. **Case Sensitivity:** `App.py` and `app.py` are identical on macOS/Windows default filesystems, but distinct on Linux—causing builds to break in CI/CD or Linux servers.

3. **`.dockerignore` Exclusions:** Ensure the file isn't accidentally ignored.

4. **Multi-Stage `COPY --from`:** Spin up the source image (`docker run --rm -it <image> sh`) to verify the exact path of the file you are trying to copy.

#### YAML & Registry Errors

* **YAML Syntax Errors** (`did not find expected key` / `mapping values are not allowed`): Validate and render your merged Compose configuration without starting containers:

  ```bash
  docker compose config
  
  ```

* **`pull access denied`**: Check for image name typos, or authenticate to Docker Hub / your private registry:

  ```bash
  docker login
  docker login registry.example.com
  
  ```

* **HTTP `429 Too Many Requests`**: You hit Docker Hub's pull rate limit (100 pulls/6 hrs unauthenticated; 200 pulls/6 hrs free account). Run `docker login` or mirror base images in a private registry.

### Stage 2: Startup & Runtime Crashes

When an image builds cleanly but the container exits immediately, inspect its **Exit Code**.

```bash
# List all containers (including stopped) to see Status and Exit Codes
docker ps -a

```

| Exit Code | Meaning                   | Root Cause & Remediation                                                                                          |     |
| --------- | ------------------------- | ----------------------------------------------------------------------------------------------------------------- | --- |
| **`0`**   | Clean Exit                | Process completed normally (or caught `SIGTERM` and exited cleanly).                                              |     |
| **`1`**   | Application Error         | Unhandled exception or config error inside your app; check `docker logs`.                                         |     |
| **`125`** | Docker Run Error          | The `docker run` command itself failed (e.g., invalid flag or daemon error).                                      |     |
| **`126`** | Permission Denied         | Entrypoint script exists but is not executable (`chmod +x script.sh`).                                            |     |
| **`127`** | Command Not Found         | Typo in `CMD`/`ENTRYPOINT` or binary missing from `$PATH`.                                                        |     |
| **`137`** | `SIGKILL` (Force Kill)    | Killed immediately. Check `OOMKilled` in `docker inspect`—if `true`, increase memory limits or fix a memory leak. |     |
| **`143`** | `SIGTERM` (Graceful Stop) | Process terminated via standard stop signal.                                                                      |     |

#### Slow Stops (`10s` Delay) & PID 1 Signal Handling

`docker stop` sends `SIGTERM` and waits **10 seconds** before sending `SIGKILL`. If containers always take 10 seconds to stop, your app is running inside a shell (`sh -c`) that swallows signals instead of forwarding them to PID 1.

* **Fix 1 (Dockerfile):** Use JSON **exec form** instead of shell form:

  ```bash
  # Bad (Shell form - sh becomes PID 1)
  CMD python app.py
  
  # Good (Exec form - app becomes PID 1)
  CMD ["python", "app.py"]
  
  ```

* **Fix 2 (Compose):** Inject an init process (`init`) to forward signals properly:

  ```yaml
  services:
    app:
      image: my-app
      init: true
  
  ```

#### Restart Loops & Startup Race Conditions

* **Restart Policies (`always`, `unless-stopped`):** Mask crashes by constantly rebooting the container. Even if `docker ps` shows `Up` or `Restarting`, run `docker logs` and `docker inspect`.

* **Healthchecks:** `depends_on` by default only waits for a container to *start*, not for the service inside (like Postgres) to be ready for connections:

  ```yaml
  services:
    db:
      image: postgres:16
      healthcheck:
        test: ["CMD-SHELL", "pg_isready -U postgres"]
        interval: 5s
        timeout: 5s
        retries: 5
    app:
      image: my-app
      depends_on:
        db:
          condition: service_healthy
  
  ```

### Stage 3: Missing Data & Volumes

If you restart a stack and your database is suddenly empty, Docker likely created a **new empty volume** rather than deleting your old one.

* **Why it happens:** Docker Compose prefixes volume names with the **project name**, which defaults to your **parent folder name**. Renaming or moving your project directory—or renaming the volume key in `compose.yaml`—causes Compose to provision a fresh volume.

* **How to recover:**

  ```bash
  # List all volumes to find your original data volume
  docker volume ls
  
  # Inspect creation timestamps and mountpoints to tell volumes apart
  docker volume inspect <old_volume_name> <new_volume_name>
  
  ```

  Pin the project name at the top of `compose.yaml` or map the existing volume as `external: true`:

  ```yaml
  name: my-original-project-name
  
  services:
    db:
      image: postgres:16
      volumes:
        - db_data:/var/lib/postgresql/data
  
  volumes:
    db_data:
      external: true
      name: exact_old_volume_name
  
  ```

### Stage 4: Networking & Port Conflicts

#### 1. `localhost` Trap & Service Discovery

* **Container-to-Container:** Inside a container, `localhost` (`127.0.0.1`) refers to **that specific container**, not your host or sibling containers. Connect using the **Compose service name** (e.g., `postgres://db:5432`) and the **internal container port** (the right side of `8080:80`).

* **Host-to-Container:** If an app works inside the container (`curl localhost:8000`) but fails from your host browser, bind the app to `0.0.0.0` instead of `127.0.0.1`.

#### 2. Shared Networks & Stale Network IDs

* Built-in DNS resolution only works on **user-defined networks** (including default Compose networks), not the legacy `bridge` network. Verify both containers share a network:

  ```bash
  docker network inspect <network_name>
  
  ```

* **`network <long_id> not found`:** Happens when a prune command deletes an unused network while containers are stopped, and Compose later recreates the network with a new ID. Recreate the containers so they attach to the new network ID:

  ```bash
  docker compose up -d --force-recreate
  
  ```

#### 3. Port Already Allocated

Find which container or host process owns the port:

```bash
# 1. Check if another Docker container holds the port
docker ps

# 2. Check host processes on macOS / Linux
lsof -i :<port_number>

# 3. Check host processes on Windows (PowerShell / CMD)
netstat -ano | findstr :<port_number>

```

#### 4. Internal HTTPS Certificate Errors

Avoid bypassing TLS verification (`curl -k`) in production. Instead, ensure the certificate SAN (Subject Alternative Name) matches the **Compose service name** (not `localhost`), and install your internal CA certificate into Debian/Ubuntu-based images:

```bash
COPY my-internal-ca.crt /usr/local/share/ca-certificates/my-internal-ca.crt
RUN update-ca-certificates

```

*(Note: The file extension **must** end in `.crt` or `update-ca-certificates` will ignore it)*.

## 3. System-Level & Disk Errors

Errors mentioning `tar writer`, `unexpected EOF`, or `closed pipe` usually indicate host/daemon resource exhaustion rather than an application bug.

```bash
# Audit disk space consumed by images, containers, build cache, and volumes
docker system df

# Remove stopped containers, unused networks, dangling images, and build cache
docker system prune

```

> [!DANGER] Never Blindly Prune Volumes
> Avoid adding `--volumes` to `docker system prune` unless you are certain you do not need any unattached database or persistent storage volumes.

