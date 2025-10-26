# 🌱 LiskGarden Smart Contract

**LiskGarden** adalah game sederhana berbasis smart contract yang mensimulasikan proses menanam, menyiram, dan memanen tanaman menggunakan **Ethereum smart contract** di jaringan **Lisk Sepolia Testnet**.

Kontrak ini mengajarkan konsep **state management**, **event-driven logic**, dan **basic game mechanics** di Solidity.

---

## 🧩 Smart Contract Overview

| Detail | Informasi |
|--------|------------|
| **Nama Kontrak** | `LiskGarden` |
| **Compiler Version** | Solidity `^0.8.30` |
| **License** | MIT |
| **Network** | Lisk Sepolia Testnet |
| **Alamat Kontrak** | [0xEeB2EbC6eB271430eCfd95adeda638DD1E0B0fcf](https://sepolia-blockscout.lisk.com/address/0xEeB2EbC6eB271430eCfd95adeda638DD1E0B0fcf?tab=contract) |
| **Owner** | Alamat peng-deploy kontrak |
| **Harga Tanam (PLANT_PRICE)** | `1 wei` *(untuk testing)* |
| **Reward Panen (HARVEST_REWARD)** | `3 wei` *(untuk testing)* |

---

## 🌿 Fitur Utama

### 1. **Planting (Menanam)**
Menanam benih baru dengan membayar sejumlah `PLANT_PRICE` ether.

```solidity
function plantSeed() external payable returns (uint256)
