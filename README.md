# Shelby Protocol — Performance Benchmarks on Apple M4 Pro

## Overview
Real-world performance benchmarks of Shelby Protocol's decentralized blob storage, measured on Apple M4 Pro (macOS). All uploads are on-chain on shelbynet with verifiable Aptos transactions.

## Hardware
- **Machine:** MacBook Pro, Apple M4 Pro
- **OS:** macOS
- **Network:** Home broadband, Almaty, Kazakhstan
- **Shelby CLI:** v0.0.29
- **Date:** May 15, 2026

## Results

### Upload latency by file size

| File size | Upload time | Total time |
|-----------|------------|------------|
| 0.3 KB    | 5.97s      | —          |
| 0.5 KB    | 7.97s      | —          |
| 10 KB     | 8.14s      | 8.56s      |
| 100 KB    | 10.88s     | 11.30s     |
| 1 MB      | 8.24s      | 8.67s      |

### Download latency
- **3 files downloaded in 1.2s total**

## Key findings
1. Upload latency is relatively flat across small files (0.3KB–1MB), suggesting a fixed overhead of ~6–8s per transaction regardless of file size
2. The 100KB file took longest (10.88s) — possibly due to network variance rather than file size
3. Download is significantly faster than upload (~1.2s for all files)
4. All uploads verified on-chain via Aptos Explorer

## On-chain verification
- Explorer: https://explorer.shelby.xyz/shelbynet/account/0xaad2c3dc70720e00265a24281c3b2be72ed6fa04dfd267df2faca8b0e9d1d8c9

## Transaction hashes
| File | Aptos TX |
|------|----------|
| manifest.json | 0x3cff8525... |
| README.md | 0x507af9e8... |
| dataset.csv | 0x569452fb... |
| test-10kb.bin | 0xf8a95a60... |
| test-100kb.bin | 0xcd21373e... |
| test-1mb.bin | 0xec667df1... |

## How to reproduce
```bash
npm install -g @shelby-protocol/cli
shelby init
shelby faucet
dd if=/dev/urandom of=test-10kb.bin bs=1024 count=10
time shelby upload test-10kb.bin benchmarks/test-10kb.bin -e "in 30 days" --assume-yes
```

## Author
**Jaseke** — Early Access participant, May 2026
