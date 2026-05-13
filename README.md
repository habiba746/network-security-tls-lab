# TLS Client-Server Lab Documentation
## Network Security Course 

---

## Overview
This lab demonstrates a simple HTTPS web application using TLS initialized 
with OpenSSL. It covers certificate generation, TLS client/server 
communication, traffic capture with Wireshark, and traffic decryption 
using session keys.

---

## Environment Setup
- **Host Machine:** MacBook with UTM
- **Server VM:** Debian Linux (hostname: HabibaS)
- **Client VM:** Debian Linux (hostname: habiba-server)
- **Network Mode:** Bridged
- **Server IP:** 192.168.1.56
- **Client IP:** 192.168.1.55

---

## Phase 1: Certificate Generation Using OpenSSL

### Step 1 — Check OpenSSL Version
On both VMs:
\```bash
openssl version
\```

### Step 2 — Create Folder Structure (SERVER VM)
\```bash
mkdir -p ~/pki/ca
mkdir -p ~/pki/server
mkdir -p ~/pki/client
mkdir -p ~/pki/certs
\```

### Step 3 — Generate Root CA Private Key (SERVER VM)
\```bash
openssl genrsa -aes256 -out ~/pki/ca/ca.key 4096
\```
- Uses AES-256 encryption to protect the key
- 4096-bit RSA key for strong security
- PEM passphrase protects the key file

### Step 4 — Generate Root CA Certificate (SERVER VM)
\```bash
openssl req -new -x509 -days 3650 \
  -key ~/pki/ca/ca.key \
  -out ~/pki/ca/ca.crt \
  -subj "/C=EG/ST=Alexandria/L=Alexandria/O=MyRootCA/CN=MyRootCA"
\```
- Self-signed certificate valid for 10 years
- Acts as the trust anchor for both client and server

### Step 5 — Generate Server Certificate (SERVER VM)
\```bash
# Generate server private key
openssl genrsa -out ~/pki/server/server.key 2048

# Create SAN config file
cat > ~/pki/server/server_ext.cnf << EOF
[req]
distinguished_name = req_distinguished_name
req_extensions = v3_req
prompt = no
[req_distinguished_name]
CN = server.local
[v3_req]
subjectAltName = @alt_names
[alt_names]
DNS.1 = server.local
IP.1 = 192.168.1.56
EOF

# Create CSR
openssl req -new \
  -key ~/pki/server/server.key \
  -out ~/pki/server/server.csr \
  -subj "/C=EG/ST=Alexandria/L=Alexandria/O=MyServer/CN=server.local"

# Sign with CA
openssl x509 -req -days 365 \
  -in ~/pki/server/server.csr \
  -CA ~/pki/ca/ca.crt \
  -CAkey ~/pki/ca/ca.key \
  -CAcreateserial \
  -out ~/pki/certs/server.crt \
  -extfile ~/pki/server/server_ext.cnf \
  -extensions v3_req
\```

### Step 6 — Generate Client Certificate (SERVER VM)
\```bash
openssl genrsa -out ~/pki/client/client.key 2048

openssl req -new \
  -key ~/pki/client/client.key \
  -out ~/pki/client/client.csr \
  -subj "/C=EG/ST=Alexandria/L=Alexandria/O=MyClient/CN=client.local"

openssl x509 -req -days 365 \
  -in ~/pki/client/client.csr \
  -CA ~/pki/ca/ca.crt \
  -CAkey ~/pki/ca/ca.key \
  -CAcreateserial \
  -out ~/pki/certs/client.crt
\```

### Step 7 — Verify Certificates
\```bash
openssl verify -CAfile ~/pki/ca/ca.crt ~/pki/certs/server.crt
openssl verify -CAfile ~/pki/ca/ca.crt ~/pki/certs/client.crt
\```

### Step 8 — Secure Private Keys
\```bash
chmod 400 ~/pki/ca/ca.key
chmod 400 ~/pki/server/server.key
chmod 400 ~/pki/client/client.key
chmod 444 ~/pki/ca/ca.crt
chmod 444 ~/pki/certs/server.crt
chmod 444 ~/pki/certs/client.crt
\```

### Step 9 — Transfer Files to Client VM
\```bash
scp /home/habiba/pki/ca/ca.crt habiba@192.168.1.55:/home/habiba/pki/ca/
scp /home/habiba/pki/certs/client.crt habiba@192.168.1.55:/home/habiba/pki/certs/
scp /home/habiba/pki/client/client.key habiba@192.168.1.55:/home/habiba/pki/client/
\```

---

## Phase 2: TLS Client/Server Application

### Server Application (server_app.py) — SERVER VM
- Python HTTPS server on port 4443
- Uses server.crt and server.key
- Requires client certificate (Mutual TLS)
- Minimum TLS version: TLS 1.2
- Returns simple HTML page on GET request

\```bash
python3 ~/server_app.py
\```

### Client Application (client_app.py) — CLIENT VM
- Connects to https://192.168.1.56:4443
- Uses client.crt and client.key
- Verifies server certificate against CA
- Logs TLS session keys for decryption

\```bash
python3 ~/client_app.py
\```

### Connection Results
- TLS Version: TLSv1.3
- Cipher Suite: TLS_AES_256_GCM_SHA384
- Key Size: 256 bits
- Response: HTTP 200 OK with HTML page

---

## Phase 3: Capture TLS Traffic with Wireshark

### Capture Using tshark
\```bash
sudo tshark -i enp0s1 \
  -f "host 192.168.1.56 and port 4443" \
  -w /tmp/tls_client_server_urIDs.pcap
\```

### Captured Packets Include:
1. TCP 3-way handshake (SYN, SYN-ACK, ACK)
2. TLS ClientHello
3. TLS ServerHello + Certificate
4. TLS Certificate Verify + Finished
5. Encrypted Application Data (HTTP)
6. TCP FIN (connection close)

---

## Phase 4: Decrypt TLS Traffic Using Session Key

### Enable TLS Key Logging
\```bash
# Set in Python code directly
context.keylog_filename = "/home/habiba/tls_keys.log"
\```

### Decrypt Using tshark
\```bash
tshark -r ~/tls_client_server_urIDs.pcap \
  -o "tls.keylog_file:/home/habiba/tls_keys.log" \
  -w ~/tls_decrypted_client_server_urIDs.pcap
\```

### Decrypt in Wireshark
1. Open Wireshark
2. Go to Edit → Preferences → Protocols → TLS
3. Set Pre-Master-Secret log filename to /home/habiba/tls_keys.log
4. Apply filter: http
5. View plain GET request and 200 OK response

---

## Phase 5: TLS Process Explanation

### Cipher Suite: TLS_AES_256_GCM_SHA384
| Component | Value | Purpose |
|---|---|---|
| Protocol | TLS | Transport Layer Security |
| Algorithm | AES-256 | Symmetric encryption |
| Mode | GCM | Authenticated encryption |
| Hash | SHA-384 | Message authentication |

### TLS 1.3 Handshake Steps
1. TCP connection established
2. ClientHello — client sends supported ciphers
3. ServerHello — server selects cipher, sends certificate
4. Server requests client certificate (mutual TLS)
5. Client sends certificate and proof of private key
6. Keys derived — encrypted tunnel established
7. HTTP GET request sent (encrypted)
8. HTTP 200 OK response received (encrypted)

### Certificate Chain
\```
Root CA (ca.crt) — self-signed, 4096-bit RSA
├── Server Certificate (server.crt) — 2048-bit RSA
└── Client Certificate (client.crt) — 2048-bit RSA
\```

### Private Key Security
- chmod 400 — read only by owner
- CA key protected with AES-256 passphrase
- Keys never transmitted unencrypted

---

## Output Files
| File | Description |
|---|---|
| tls_client_server_urIDs.pcap | Encrypted TLS capture |
| tls_decrypted_client_server_urIDs.pcap | Decrypted traffic |
| tls_keys.log | TLS session keys |
