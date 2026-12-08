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

Paste the server Python implementation into the file.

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

Paste the client Python implementation into the file and save it.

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

[View My Solution:](https://youtu.be/Aa-QhNwAhF0)

---
