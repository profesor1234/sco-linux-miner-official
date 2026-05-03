# Scorbits (SCO) Linux CPU Miner

Linux x86-64 CPU miner for Scorbits coin.

## Usage

```bash
chmod +x miner

# Solo mining
./miner --address SCO.............. --node http://51.91.122.48:8080 --threads 16

# Pool mining
./miner --address SCO................ --pool stratum+tcp://pool.scorbits.com:3333 --threads 16
```
