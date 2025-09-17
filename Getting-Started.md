# Getting Started

## Requirements
- Python 3.9+  
- `requests`, `tqdm` (already included in requirements.txt)  
- Access to a WebDAV server (e.g. Nextcloud)

## Installation

### Using Release Binaries
Download the latest binary from [Releases](https://github.com/Keyz078/nftp/releases).

For Linux (amd64):
```bash
wget https://github.com/Keyz078/nftp/releases/download/vX.Y.Z/nftp-amd64
chmod +x nftp-amd64
./nftp-amd64
```

For Linux (arm64):
```bash
wget https://github.com/Keyz078/nftp/releases/download/vX.Y.Z/nftp-linux-arm64
chmod +x nftp-arm64
./nftp-arm64
```

From Source
```bash
git clone https://github.com/Keyz078/nftp.git
cd nftp
pip install -r requirements.txt
python3 nftp.py
```

Run
```bash
nftp
```