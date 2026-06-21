---
name: nodejs-keccak256
description: 防止JavaScript和TypeScript中的Ethereum哈希错误。Node的SHA3-256是NIST SHA3，而非Ethereum Keccak-256，后者会静默地破坏选择器、签名、存储槽和地址推导。
origin: ECC direct-port adaptation
version: "1.0.0"
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Node.js Keccak-256

Ethereum使用Keccak-256，而非Node的`crypto.createHash('sha3-256')`所公开的NIST标准化SHA3变体。

## 使用时机

- 计算Ethereum函数选择器（function selector）和事件主题（event topic）
- 在JS/TS中构建EIP-712、签名（signature）、Merkle证明或存储槽（storage slot）辅助函数
- 审查直接使用Node的crypto对Ethereum数据进行哈希的代码

## 工作原理

两种算法对相同输入产生不同输出，而Node不会发出警告。

```javascript
import crypto from 'crypto';
import { keccak256, toUtf8Bytes } from 'ethers';

const data = 'hello';
const nistSha3 = crypto.createHash('sha3-256').update(data).digest('hex');
const keccak = keccak256(toUtf8Bytes(data)).slice(2);

console.log(nistSha3 === keccak); // false
```

## 示例

### ethers v6

```typescript
import { keccak256, toUtf8Bytes, solidityPackedKeccak256, id } from 'ethers';

const hash = keccak256(new Uint8Array([0x01, 0x02]));
const hash2 = keccak256(toUtf8Bytes('hello'));
const topic = id('Transfer(address,address,uint256)');
const packed = solidityPackedKeccak256(
  ['address', 'uint256'],
  ['0x742d35Cc6634C0532925a3b8D4C9B569890FaC1c', 100n],
);
```

### viem

```typescript
import { keccak256, toBytes } from 'viem';

const hash = keccak256(toBytes('hello'));
```

### web3.js

```javascript
const hash = web3.utils.keccak256('hello');
const packed = web3.utils.soliditySha3(
  { type: 'address', value: '0x742d35Cc6634C0532925a3b8D4C9B569890FaC1c' },
  { type: 'uint256', value: '100' },
);
```

### 常见模式

```typescript
import { id, keccak256, AbiCoder } from 'ethers';

const selector = id('transfer(address,uint256)').slice(0, 10);
const typeHash = keccak256(toUtf8Bytes('Transfer(address from,address to,uint256 value)'));

function getMappingSlot(key: string, mappingSlot: number): string {
  return keccak256(
    AbiCoder.defaultAbiCoder().encode(['address', 'uint256'], [key, mappingSlot]),
  );
}
```

### 从公钥推导地址

```typescript
import { keccak256 } from 'ethers';

function pubkeyToAddress(pubkeyBytes: Uint8Array): string {
  const hash = keccak256(pubkeyBytes.slice(1));
  return '0x' + hash.slice(-40);
}
```

### 代码库审计

```bash
grep -rn "createHash.*sha3" --include="*.ts" --include="*.js" --exclude-dir=node_modules .
grep -rn "keccak256" --include="*.ts" --include="*.js" . | grep -v node_modules
```

## 规则

在Ethereum上下文中，绝对不要使用`crypto.createHash('sha3-256')`。请使用`ethers`、`viem`、`web3`或其他明确提供Keccak实现中的Keccak相关辅助函数。
