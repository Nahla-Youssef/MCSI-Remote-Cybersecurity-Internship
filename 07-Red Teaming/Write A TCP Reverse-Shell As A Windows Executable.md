# Red Teaming: Write A TCP Reverse-Shell As A Windows Executable

---

## Objectives

The objective of this project is to develop a custom TCP Client-Server application that establishes communication between a Windows target machine and a Kali Linux controller machine.

The project demonstrates:

- TCP communication between two machines.
- TLS-encrypted communication.
- Shared-token client authentication.
- Target system information collection.
- File upload from the controller to the target.
- File download from the target to the controller.
- Chunk-based file transmission.
- SHA-256 file integrity verification.
- Audit logging of client connections and operations.

---

## Tools

| Tool | Purpose |
|---|---|
| Kali Linux | Controller machine |
| Windows 10 | Target machine |
| Python 3 | Client and server development |
| TCP Sockets | Network communication |
| SSL/TLS | Encrypted communication |
| SHA-256 | File integrity verification |
| OpenSSL | Certificate generation |
| PowerShell | Windows commands and evidence collection |
| Nano | Editing Python files |
| GitHub | Project documentation |

---

## Lab Configuration

| Component | Configuration |
|---|---|
| Controller | Kali Linux |
| Target | Windows 10 |
| Kali IP | `192.168.1.14` |
| Windows IP | `192.168.1.9` |
| TCP Port | `5000` |
| Transfer Chunk Size | `64 KB` |
| Authentication | Shared Token |
| Encryption | TLS 1.2 or higher |

---

## Steps

### Step 1 – Prepare the Lab Environment

Configure Kali Linux and Windows 10 on the same network.

Verify connectivity from Kali:

```bash
ping 192.168.1.9
```

Verify connectivity from Windows PowerShell:

```powershell
ping 192.168.1.14
```

Both machines successfully responded to the connectivity tests.

### Step 2 – Create the Project Structure

On Kali Linux:

```bash
mkdir -p ~/TCP-Remote-Administration-Lab

cd ~/TCP-Remote-Administration-Lab

mkdir -p client server certificates
mkdir -p test-files received-files logs evidence
```

On Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force -Path C:\TCP-Remote-Administration-Lab

cd C:\TCP-Remote-Administration-Lab

New-Item -ItemType Directory -Force -Path client,certificates,test-files,received-files,evidence
```

### Step 3 – Prepare the Python Environment

On Kali Linux:

```bash
cd ~/TCP-Remote-Administration-Lab

python3 -m venv venv

source venv/bin/activate

python3 --version
```

On Windows, verify Python:

```powershell
python --version
```

### Step 4 – Generate the TLS Certificate

On Kali Linux:

```bash
cd ~/TCP-Remote-Administration-Lab

openssl req -x509 -newkey rsa:2048 -nodes -days 365 `
-keyout certificates/server.key `
-out certificates/server.crt
```

The certificate and private key are used by the TLS server.

The public certificate must be copied to the Windows project directory:

```text
C:\TCP-Remote-Administration-Lab\certificates\server.crt
```

Keep the private key secure and do not upload it to GitHub.

### Step 5 – Develop the Server Component

Create the server file:

```bash
cd ~/TCP-Remote-Administration-Lab

nano server/server.py
```

```bash
  
#!/usr/bin/env python3

import argparse
import hashlib
import json
import socket
import ssl
import struct
from pathlib import Path

CHUNK = 64 * 1024
MAX_META = 1024 * 1024

ROOT = Path(__file__).resolve().parents[1]

UPLOADS = ROOT / "test-files"
DOWNLOADS = ROOT / "received-files"
LOG = ROOT / "logs" / "audit.log"


def log(message):
    LOG.parent.mkdir(parents=True, exist_ok=True)

    with LOG.open("a", encoding="utf-8") as f:
        f.write(message + "\n")

    print(message)


def send_json(sock, obj):
    data = json.dumps(obj).encode("utf-8")
    sock.sendall(struct.pack("!I", len(data)) + data)


def recv_exact(sock, n):
    parts = []
    left = n

    while left:
        chunk = sock.recv(min(CHUNK, left))

        if not chunk:
            raise ConnectionError("Connection closed during transfer")

        parts.append(chunk)
        left -= len(chunk)

    return b"".join(parts)


def recv_json(sock):
    size = struct.unpack("!I", recv_exact(sock, 4))[0]

    if size > MAX_META:
        raise ValueError("Metadata too large")

    return json.loads(recv_exact(sock, size).decode("utf-8"))


def safe_file(root, name):
    if not name or Path(name).name != name or name in {".", ".."}:
        raise ValueError("Use a filename only (no directories)")

    root.mkdir(parents=True, exist_ok=True)

    return root / name


def stream_send(sock, path):
    size = path.stat().st_size
    digest = hashlib.sha256()

    with path.open("rb") as f:
        remaining = size

        while remaining:
            data = f.read(min(CHUNK, remaining))

            if not data:
                raise IOError("Unexpected end of file")

            sock.sendall(data)
            digest.update(data)
            remaining -= len(data)

    return size, digest.hexdigest()


def stream_receive(sock, path, size):
    digest = hashlib.sha256()
    remaining = size

    with path.open("wb") as f:
        while remaining:
            data = recv_exact(sock, min(CHUNK, remaining))
            f.write(data)
            digest.update(data)
            remaining -= len(data)

    return digest.hexdigest()


def handle(sock):
    while True:
        print(
            "\nCommands: help | info | hostname | os | "
            "whoami | ipconfig | dir | "
            "upload <local-filename> | "
            "download <target-filename> | quit"
        )

        line = input("controller> ").strip()

        if not line:
            continue

        parts = line.split(maxsplit=1)
        action = parts[0].lower()

        if action == "help":
            print("""
Available commands:

  info       - Display target information
  hostname   - Display target hostname
  os         - Display operating system

  whoami     - Display Windows user identity
  ipconfig   - Display Windows network configuration
  dir        - List files in the designated target folder

  upload     - Upload a file to the target
  download   - Download a file from the target

  quit       - Close the session
""")
            continue

        if action == "quit":
            send_json(sock, {"action": "quit"})
            log("Controller ended session")
            return False

        if action in {"info", "hostname", "os"}:
            send_json(sock, {"action": action})

            result = recv_json(sock)

            print(json.dumps(result, indent=2))

            log(
                f"Diagnostic request: {action}; "
                f"result status={result.get('status')}"
            )

            continue

        if action in {"whoami", "ipconfig", "dir"}:
            send_json(
                sock,
                {
                    "action": "run_diagnostic",
                    "command": action
                }
            )

            result = recv_json(sock)

            print("\n========== DIAGNOSTIC RESULT ==========")
            print("Command:", result.get("command"))
            print("Status:", result.get("status"))
            print("Return Code:", result.get("returncode"))

            print("\n--- STDOUT ---")
            print(result.get("stdout") or "(No output)")

            print("\n--- STDERR ---")
            print(result.get("stderr") or "(No errors)")

            print("=======================================")

            log(
                f"Diagnostic command: {action}; "
                f"status={result.get('status')}; "
                f"returncode={result.get('returncode')}"
            )

            continue

        if action == "upload" and len(parts) == 2:
            local = Path(parts[1]).expanduser().resolve()

            if not local.is_file():
                print("File not found.")
                continue

            name = local.name

            send_json(
                sock,
                {
                    "action": "upload",
                    "name": name,
                    "size": local.stat().st_size
                }
            )

            reply = recv_json(sock)

            if reply.get("status") != "ready":
                print(reply)
                continue

            size, digest = stream_send(sock, local)

            result = recv_json(sock)

            print(json.dumps(result, indent=2))

            log(
                f"Upload {name}: {size} bytes; "
                f"sha256={digest}; target={result.get('status')}"
            )

            continue

        if action == "download" and len(parts) == 2:
            name = parts[1].strip()

            try:
                destination = safe_file(DOWNLOADS, name)

            except ValueError as e:
                print(e)
                continue

            send_json(
                sock,
                {
                    "action": "download",
                    "name": name
                }
            )

            meta = recv_json(sock)

            if meta.get("status") != "ready":
                print(meta)
                continue

            size = int(meta["size"])

            digest = stream_receive(sock, destination, size)

            result = recv_json(sock)

            ok = digest == meta.get("sha256") == result.get("sha256")

            print(f"Saved: {destination}")
            print(
                f"Bytes: {size}; "
                f"SHA-256: {digest}; "
                f"verified: {ok}"
            )

            log(
                f"Download {name}: {size} bytes; "
                f"verified={ok}"
            )

            continue

        print("Unsupported command. Type help to see available commands.")


def main():
    parser = argparse.ArgumentParser()

    parser.add_argument("--host", default="0.0.0.0")
    parser.add_argument("--port", type=int, default=5000)

    parser.add_argument(
        "--cert",
        default=str(ROOT / "certificates" / "server.crt")
    )

    parser.add_argument(
        "--key",
        default=str(ROOT / "certificates" / "server.key")
    )

    parser.add_argument(
        "--token",
        required=True,
        help="Shared lab token; use a long random value"
    )

    args = parser.parse_args()

    UPLOADS.mkdir(parents=True, exist_ok=True)
    DOWNLOADS.mkdir(parents=True, exist_ok=True)

    context = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
    context.minimum_version = ssl.TLSVersion.TLSv1_2

    context.load_cert_chain(args.cert, args.key)

    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as listener:
        listener.setsockopt(
            socket.SOL_SOCKET,
            socket.SO_REUSEADDR,
            1
        )

        listener.bind((args.host, args.port))
        listener.listen(1)

        print(
            f"Listening on {args.host}:{args.port}; "
            "waiting for the lab client..."
        )

        raw, address = listener.accept()

        log(f"TCP client connected from {address}")

        with context.wrap_socket(raw, server_side=True) as conn:
            hello = recv_json(conn)

            if (
                hello.get("action") != "authenticate"
                or hello.get("token") != args.token
            ):
                send_json(conn, {"status": "denied"})
                log(f"Authentication denied for {address}")
                return

            send_json(conn, {"status": "authenticated"})

            log(
                f"Authenticated lab client: "
                f"{hello.get('hostname', 'unknown')}"
            )

            keep_running = handle(conn)

            if not keep_running:
                return


if __name__ == "__main__":
    main()


```
Save using:

- `Ctrl + O`
- `Enter`
- `Ctrl + X`

The server implementation includes:

- TCP socket creation and listening.
- TLS communication.
- Shared-token authentication.
- Diagnostic requests.
- File upload and download handling.
- SHA-256 verification.
- Audit logging.

### Step 6 – Develop the Client Component

On Windows PowerShell:

```powershell
cd C:\TCP-Remote-Administration-Lab

New-Item -ItemType Directory -Force -Path client

notepad .\client\client.py
```

```powershell
  
#!/usr/bin/env python3

import argparse
import getpass
import hashlib
import json
import platform
import socket
import ssl
import struct
import subprocess
from pathlib import Path

CHUNK = 64 * 1024
MAX_META = 1024 * 1024

ROOT = Path(__file__).resolve().parents[1]
INBOX = ROOT / "received-files"
OUTBOX = ROOT / "test-files"


def send_json(sock, obj):
    data = json.dumps(obj).encode("utf-8")
    sock.sendall(struct.pack("!I", len(data)) + data)


def recv_exact(sock, n):
    parts = []
    remaining = n

    while remaining:
        data = sock.recv(min(CHUNK, remaining))

        if not data:
            raise ConnectionError("Connection closed unexpectedly")

        parts.append(data)
        remaining -= len(data)

    return b"".join(parts)


def recv_json(sock):
    size = struct.unpack("!I", recv_exact(sock, 4))[0]

    if size > MAX_META:
        raise ValueError("Metadata too large")

    return json.loads(
        recv_exact(sock, size).decode("utf-8")
    )


def safe_file(root, name):
    if not name or Path(name).name != name or name in {".", ".."}:
        raise ValueError("Filename only; paths are not accepted")

    root.mkdir(parents=True, exist_ok=True)
    return root / name


def sha256_file(path):
    digest = hashlib.sha256()

    with path.open("rb") as file:
        for data in iter(lambda: file.read(CHUNK), b""):
            digest.update(data)

    return digest.hexdigest()


def stream_receive(sock, path, size):
    digest = hashlib.sha256()
    remaining = size

    with path.open("wb") as file:
        while remaining:
            data = recv_exact(sock, min(CHUNK, remaining))
            file.write(data)
            digest.update(data)
            remaining -= len(data)

    return digest.hexdigest()


def stream_send(sock, path):
    size = path.stat().st_size
    digest = hashlib.sha256()

    with path.open("rb") as file:
        remaining = size

        while remaining:
            data = file.read(min(CHUNK, remaining))

            if not data:
                raise IOError("Unexpected end of file")

            sock.sendall(data)
            digest.update(data)
            remaining -= len(data)

    return size, digest.hexdigest()


def diagnostics(action):
    if action == "info":
        return {
            "status": "ok",
            "hostname": socket.gethostname(),
            "username": getpass.getuser(),
            "os": platform.system(),
            "os_release": platform.release(),
            "os_version": platform.version(),
            "architecture": platform.machine(),
            "python": platform.python_version()
        }

    if action == "hostname":
        return {
            "status": "ok",
            "hostname": socket.gethostname()
        }

    if action == "os":
        return {
            "status": "ok",
            "os": platform.system(),
            "release": platform.release(),
            "version": platform.version()
        }

    return {
        "status": "error",
        "message": "Unsupported diagnostic"
    }


def run_diagnostic(command):
    allowed_commands = {
        "whoami": ["whoami"],
        "ipconfig": ["ipconfig"]
    }

    try:
        if command == "dir":
            OUTBOX.mkdir(parents=True, exist_ok=True)

            entries = []

            for item in sorted(OUTBOX.iterdir()):
                kind = "DIR" if item.is_dir() else "FILE"
                entries.append(f"{kind:5} {item.name}")

            output = (
                "\n".join(entries)
                if entries
                else "Directory is empty."
            )

            return {
                "status": "ok",
                "command": "dir",
                "stdout": output[:20000],
                "stderr": "",
                "returncode": 0
            }

        if command not in allowed_commands:
            return {
                "status": "error",
                "command": command,
                "stdout": "",
                "stderr": "Command is not allowed.",
                "returncode": 1
            }

        result = subprocess.run(
            allowed_commands[command],
            shell=False,
            capture_output=True,
            text=True,
            timeout=15,
            check=False
        )

        return {
            "status": "ok" if result.returncode == 0 else "error",
            "command": command,
            "stdout": result.stdout[:20000],
            "stderr": result.stderr[:20000],
            "returncode": result.returncode
        }

    except subprocess.TimeoutExpired:
        return {
            "status": "error",
            "command": command,
            "stdout": "",
            "stderr": "Diagnostic operation timed out.",
            "returncode": 124
        }

    except Exception as error:
        return {
            "status": "error",
            "command": command,
            "stdout": "",
            "stderr": str(error)[:20000],
            "returncode": 1
        }


def main():
    parser = argparse.ArgumentParser()

    parser.add_argument(
        "--server",
        required=True,
        help="Kali IP address"
    )

    parser.add_argument(
        "--port",
        type=int,
        default=5000
    )

    parser.add_argument(
        "--token",
        required=True,
        help="Same lab token as server"
    )

    parser.add_argument(
        "--ca",
        default=str(ROOT / "certificates" / "server.crt")
    )

    args = parser.parse_args()

    INBOX.mkdir(parents=True, exist_ok=True)
    OUTBOX.mkdir(parents=True, exist_ok=True)

    context = ssl.create_default_context(cafile=args.ca)
    context.minimum_version = ssl.TLSVersion.TLSv1_2
    context.check_hostname = False

    try:
        print("[*] Connecting to Kali controller...")

        with socket.create_connection(
            (args.server, args.port),
            timeout=15
        ) as raw:

            with context.wrap_socket(
                raw,
                server_hostname="TCP-Lab-Server"
            ) as conn:

                conn.settimeout(None)

                send_json(conn, {
                    "action": "authenticate",
                    "token": args.token,
                    "hostname": socket.gethostname()
                })

                auth = recv_json(conn)

                if auth.get("status") != "authenticated":
                    raise SystemExit(
                        "Controller authentication failed"
                    )

                print("[+] Authenticated TLS connection")
                print("[+] Waiting for controller requests")

                while True:
                    request = recv_json(conn)
                    action = request.get("action")

                    if action == "quit":
                        print("[+] Controller closed the session")
                        break

                    if action in {"info", "hostname", "os"}:
                        send_json(conn, diagnostics(action))
                        continue

                    if action == "run_diagnostic":
                        command = request.get("command", "")
                        result = run_diagnostic(command)

                        send_json(conn, result)
                        continue

                    if action == "upload":
                        try:
                            name = request["name"]
                            size = int(request["size"])

                            if size < 0:
                                raise ValueError("Invalid file size")

                            destination = safe_file(INBOX, name)

                            send_json(conn, {"status": "ready"})

                            digest = stream_receive(
                                conn,
                                destination,
                                size
                            )

                            send_json(conn, {
                                "status": "ok",
                                "filename": name,
                                "size": size,
                                "sha256": digest
                            })

                            print(
                                f"[+] Received {name} ({size} bytes)"
                            )

                        except Exception as error:
                            send_json(conn, {
                                "status": "error",
                                "message": str(error)
                            })

                        continue

                    if action == "download":
                        try:
                            name = request["name"]
                            source = safe_file(OUTBOX, name)

                            if not source.is_file():
                                send_json(conn, {
                                    "status": "error",
                                    "message": "File not found"
                                })
                                continue

                            size = source.stat().st_size
                            digest = sha256_file(source)

                            send_json(conn, {
                                "status": "ready",
                                "size": size,
                                "sha256": digest
                            })

                            sent_size, sent_digest = stream_send(
                                conn,
                                source
                            )

                            send_json(conn, {
                                "status": "ok",
                                "size": sent_size,
                                "sha256": sent_digest
                            })

                            print(
                                f"[+] Sent {name} ({sent_size} bytes)"
                            )

                        except Exception as error:
                            send_json(conn, {
                                "status": "error",
                                "message": str(error)
                            })

                        continue

                    send_json(conn, {
                        "status": "error",
                        "message": "Unsupported action"
                    })

    except (OSError, ssl.SSLError, ConnectionError) as error:
        print(f"[-] Connection error: {error}")

    except KeyboardInterrupt:
        print("\n[*] Client stopped by user")


if __name__ == "__main__":
    main()

```

The client implementation includes:

- TCP connection to the controller.
- TLS communication.
- Authentication.
- Target information collection.
- File upload and download handling.
- Chunk-based file transmission.
- SHA-256 calculation.

### Step 7 – Validate the Python Files

On Kali Linux:

```bash
cd ~/TCP-Remote-Administration-Lab

python3 -m py_compile server/server.py
```

On Windows PowerShell:

```powershell
cd C:\TCP-Remote-Administration-Lab

python -m py_compile client/client.py
```

No syntax errors should be reported.

### Step 8 – Configure Authentication

Generate a strong random token on Kali:

```bash
python3 -c "import secrets; print(secrets.token_urlsafe(32))"
```

Use the same token when starting the server and client.

Do not publish the token in the GitHub repository.

### Step 9 – Start the Server

On Kali Linux:

```bash
cd ~/TCP-Remote-Administration-Lab

source venv/bin/activate

python3 server/server.py \
--host 0.0.0.0 \
--port 5000 \
--token "YOUR_SHARED_TOKEN"
```

The server starts listening on TCP port 5000.

### Step 10 – Start the Client

On Windows PowerShell:

```powershell
cd C:\TCP-Remote-Administration-Lab

python .\client\client.py `
--server 192.168.1.14 `
--port 5000 `
--token "YOUR_SHARED_TOKEN"
```

The client connects to the Kali controller.

The TLS connection and shared-token authentication were successfully verified.

### Step 11 – Test Target Information Collection

From the controller interface, execute:

```text
help
info
hostname
os
whoami
ipconfig
dir
```

The following information was retrieved:

- Target hostname.
- Windows username.
- Operating system.
- Windows release and version.
- System architecture.
- Python version.

### Step 12 – Test File Upload and Download

**File Upload**

On Kali Linux:

```bash
cd ~/TCP-Remote-Administration-Lab

echo "File uploaded from Kali Controller" > test-files/upload-test.txt
```

From the controller interface:

```text
upload test-files/upload-test.txt
```

The file was successfully transferred to the Windows target.

Verify the received file on Windows:

```powershell
Get-Content C:\TCP-Remote-Administration-Lab\received-files\upload-test.txt
```

**File Download**

On Windows PowerShell:

```powershell
cd C:\TCP-Remote-Administration-Lab

Set-Content test-files\download-test.txt "File downloaded from Windows Target"
```

From the controller interface:

```text
download download-test.txt
```

Verify the downloaded file on Kali:

```bash
cd ~/TCP-Remote-Administration-Lab

cat received-files/download-test.txt
```

Both file transfer operations completed successfully.

### Step 13 – Validate Large File Transfer and File Integrity

A large file transfer test was performed using a 100 MB test file.

The transfer implementation uses 64 KB chunks.

The audit log confirmed:

```text
Upload large-test.bin: 104857600 bytes
```

SHA-256 hashes were calculated to verify file integrity.

The download validation result was:

```text
verified=True
```

Windows evidence files were generated using PowerShell:

```powershell
cd C:\TCP-Remote-Administration-Lab

New-Item -ItemType Directory -Force -Path evidence

hostname | Out-File evidence\target-information.txt

systeminfo | Out-File evidence\system-info.txt

Get-FileHash received-files\upload-test.txt -Algorithm SHA256 |
Out-File evidence\integrity-results.txt
```

### Step 14 – Review Audit Logs and Evidence

On Kali Linux:

```bash
cd ~/TCP-Remote-Administration-Lab

ls -lah logs

cat logs/audit.log
```

The audit log recorded:

- TCP client connections.
- Successful authentication.
- Diagnostic requests.
- File upload operations.
- File download operations.
- File sizes and SHA-256 information.

On Windows PowerShell:

```powershell
cd C:\TCP-Remote-Administration-Lab

Get-ChildItem evidence
```

The following evidence files were confirmed:

```text
target-information.txt
system-info.txt
integrity-results.txt
```

---

## My Solution:

[View My Solution:](https://youtu.be/Y58mukcUaUQ)

---
