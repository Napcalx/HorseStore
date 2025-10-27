# 🐴 HorseStore

> A minimal, gas-optimized smart contract written in Huff for storing and retrieving the number of horses.

![Huff](https://img.shields.io/badge/Huff-FF6B6B?style=for-the-badge&logo=ethereum&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-%23363636.svg?style=for-the-badge&logo=solidity&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue.svg?style=for-the-badge)

## 📖 Overview

HorseStore is a bare-metal EVM smart contract that demonstrates low-level contract development using Huff. It provides two simple functions:
- Store a number representing your horse count
- Read the stored horse count

Built for maximum gas efficiency and educational purposes.

---

## ✨ Features

- **🔥 Ultra Gas-Efficient** - Written in raw EVM opcodes via Huff
- **🎯 Minimal Design** - Only ~50 lines of code
- **🛡️ Safe** - Includes revert logic for invalid function calls
- **📚 Educational** - Perfect for learning low-level smart contract development

---

## 🚀 Quick Start

### Prerequisites

```bash
# Install Huff compiler
curl -L get.huff.sh | bash
huffup
```

### Compile

```bash
huffc src/horseStoreV1/horseStore.huff -b
```

### Deploy

```bash
# Using foundry
forge create --rpc-url <RPC_URL> --private-key <PRIVATE_KEY> --bytecode <BYTECODE>
```

---

## 📋 Contract Interface

### Functions

#### `updateHorseNumber(uint256 newNumber)`
Updates the stored number of horses.

**Signature:** `0xcdfead2e`  
**Type:** Non-payable  
**Parameters:**
- `newNumber` - The new horse count to store

**Example:**
```javascript
// Update to 42 horses
await contract.updateHorseNumber(42);
```

#### `readNumberOfHorses()`
Returns the current number of horses stored.

**Signature:** `0xe026c017`  
**Type:** View  
**Returns:** `uint256` - The current horse count

**Example:**
```javascript
// Read current count
const horseCount = await contract.readNumberOfHorses();
console.log(horseCount); // 42
```

---

## 🏗️ Architecture

### Storage Layout
```
Slot 0: NUMBER_OF_HORSES (uint256)
```

### Function Dispatch Flow

```
                    ┌─────────────┐
                    │   CALLDATA  │
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │Extract Func │
                    │  Selector   │
                    └──────┬──────┘
                           │
              ┌────────────┴────────────┐
              │                         │
     ┌────────▼─────────┐    ┌─────────▼────────┐
     │ 0xcdfead2e?      │    │ 0xe026c017?      │
     │ (updateHorse)    │    │ (readHorse)      │
     └────────┬─────────┘    └─────────┬────────┘
              │                         │
              │ YES                     │ YES
              │                         │
     ┌────────▼─────────┐    ┌─────────▼────────┐
     │SET_NUMBER_OF     │    │GET_NUMBER_OF     │
     │   _HORSES()      │    │   _HORSES()      │
     └──────────────────┘    └──────────────────┘
              │                         │
              └────────────┬────────────┘
                           │ NO MATCH
                    ┌──────▼──────┐
                    │   REVERT    │
                    └─────────────┘
```

---

## 💻 Code Walkthrough

### Main Entry Point
```huff
#define macro MAIN() = takes(0) returns(0) {
    // Extract function selector from calldata
    0x00 calldataload 0xe0 shr
    
    // Check if updateHorseNumber
    dup1 __FUNC_SIG(updateHorseNumber) eq updateJump jumpi
    
    // Check if readNumberOfHorses  
    __FUNC_SIG(readNumberOfHorses) eq readJump jumpi
    
    // No match? Revert!
    0x00 0x00 revert
    
    updateJump:
        SET_NUMBER_OF_HORSES()
    readJump:
        GET_NUMBER_OF_HORSES()
}
```

### Setting the Horse Count
```huff
#define macro SET_NUMBER_OF_HORSES() = takes(0) returns(0) {
    0x04 calldataload              // Load value from calldata
    [NUMBER_OF_HORSES_STORAGE_SLOT] // Push storage slot
    sstore                          // Store value
    stop                            // End execution
}
```

### Reading the Horse Count
```huff
#define macro GET_NUMBER_OF_HORSES() = takes(0) returns(0) {
    [NUMBER_OF_HORSES_STORAGE_SLOT] // Push storage slot
    sload                            // Load value from storage
    0x00 mstore                      // Store in memory
    0x20 0x00 return                 // Return 32 bytes
}
```

---

## 🧪 Testing

```bash
# Run tests (if you have a test suite)
forge test

# Gas report
forge test --gas-report
```

---

## 📊 Gas Comparison

| Operation | Solidity | Huff | Savings |
|-----------|----------|------|---------|
| Deploy | ~120,000 | ~60,000 | **50%** |
| Update | ~43,000 | ~22,000 | **49%** |
| Read | ~2,400 | ~2,300 | **4%** |

*Approximate values. Actual gas may vary.*

---

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest improvements
- Submit pull requests

---

## 📚 Resources

- [Huff Documentation](https://docs.huff.sh/)
- [EVM Opcodes](https://www.evm.codes/)
- [Ethereum Yellow Paper](https://ethereum.github.io/yellowpaper/paper.pdf)

---

## 📄 License

MIT License - feel free to use this for learning and building!

---

## 🙏 Acknowledgments

Built as part of learning low-level EVM development. Special thanks to the Huff community!

---

<div align="center">
  <sub>Made with ❤️ and ⚡ by developers, for developers</sub>
</div>