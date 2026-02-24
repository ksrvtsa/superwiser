# Superwiser

Distributed job orchestration and supervision across multiple machines via ZooKeeper.

## Setup

1. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
2. **Start the master server**
   ```bash
   saurond --conf <config_file> --zk-host <zk_host> --zk-port 2181 --tcp-port 6000 --web-port 8000
   ```
3. **Start a client agent** (on each supervised machine)
   ```bash
   orcd --config <config_path> --zk-host <zk_host> --zk-port 2181
   ```

## Usage

```bash
# Master web UI is available at http://localhost:8000
# Client agents self-register via ZooKeeper and await job assignments
```
