---
paths:
  - "**/*.ets"
  - "**/*.ts"
  - "**/module.json5"
translated_from: security.md
translated_at: 2026-06-21
---

# HarmonyOS / ArkTS 安全

> 本文是对 [common/security.md](../common/security.md) 的扩展，补充了 HarmonyOS 特有的安全实践。

## 权限管理

### 在 module.json5 中声明权限

所有需要使用系统 API 的权限都必须在 `module.json5` 中声明：

```json5
{
  "module": {
    "requestPermissions": [
      {
        "name": "ohos.permission.INTERNET",
        "reason": "$string:internet_permission_reason",
        "usedScene": {
          "abilities": ["EntryAbility"],
          "when": "always"
        }
      }
    ]
  }
}
```

### 权限检查清单

在调用系统 API 之前，请确认以下事项：

- [ ] 权限已在 `module.json5` 中声明
- [ ] 权限理由字符串已在资源文件中定义（针对面向用户的权限）
- [ ] 对敏感权限（如相机、位置信息等）已实现运行时权限请求
- [ ] 在调用 API 前已检查权限，并在拒绝时提供合适的降级处理

### 运行时权限请求

```typescript
import { abilityAccessCtrl, bundleManager, Permissions } from '@kit.AbilityKit';

async function checkAndRequestPermission(permission: Permissions): Promise<boolean> {
  const atManager = abilityAccessCtrl.createAtManager();
  const bundleInfo = await bundleManager.getBundleInfoForSelf(
    bundleManager.BundleFlag.GET_BUNDLE_INFO_WITH_APPLICATION
  );
  const tokenId = bundleInfo.appInfo.accessTokenId;
  const grantStatus = await atManager.checkAccessToken(tokenId, permission);

  if (grantStatus === abilityAccessCtrl.GrantStatus.PERMISSION_GRANTED) {
    return true;
  }

  const result = await atManager.requestPermissionsFromUser(getContext(), [permission]);
  return result.authResults[0] === abilityAccessCtrl.GrantStatus.PERMISSION_GRANTED;
}
```

## 密钥管理

- **绝对不要**将 API 密钥、令牌、密码硬编码到 `.ets`/`.ts` 源文件中
- 对低敏感度的配置，使用 HarmonyOS Preferences API
- 对高敏感度的凭据，使用 HarmonyOS 密钥库 (Keystore)
- 环境特定配置通过构建配置文件管理

```typescript
// 错误做法：硬编码密钥
const API_KEY: string = 'sk-xxxxxxxxxxxx';

// 正确做法：从构建配置获取（不含敏感信息）
import { BuildProfile } from 'BuildProfile';
const endpoint = BuildProfile.API_ENDPOINT;

// 正确做法：使用 HUKS 加密/解密数据，不暴露密钥材料
import { huks } from '@kit.UniversalKeystoreKit';
async function decryptWithKeystore(alias: string, nonce: Uint8Array, aad: Uint8Array, cipherData: Uint8Array): Promise<Uint8Array> {
  const options: huks.HuksOptions = {
    properties: [
      { tag: huks.HuksTag.HUKS_TAG_ALGORITHM, value: huks.HuksKeyAlg.HUKS_ALG_AES },
      { tag: huks.HuksTag.HUKS_TAG_PURPOSE, value: huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_DECRYPT },
      { tag: huks.HuksTag.HUKS_TAG_BLOCK_MODE, value: huks.HuksCipherMode.HUKS_MODE_GCM },
      { tag: huks.HuksTag.HUKS_TAG_PADDING, value: huks.HuksKeyPadding.HUKS_PADDING_NONE },
      { tag: huks.HuksTag.HUKS_TAG_NONCE, value: nonce },
      { tag: huks.HuksTag.HUKS_TAG_ASSOCIATED_DATA, value: aad }
    ],
    inData: cipherData
  };
  const handle = await huks.initSession(alias, options);
  const result = await huks.finishSession(handle.handle, options);
  return result.outData;
}
```

## 输入验证

- 在处理前验证所有用户输入
- 在显示到 UI 前对数据进行清理，防止注入攻击
- 在导航前验证深度链接 (Deep Link) 参数

```typescript
// 导航前进行验证
function handleDeepLink(uri: string): void {
  const allowedPaths: string[] = ['detail', 'settings', 'profile'];
  const parsed = new URL(uri);
  const path = parsed.pathname.replace('/', '');

  if (!allowedPaths.includes(path)) {
    hilog.warn(0x0000, 'DeepLink', 'Invalid deep link path: %{public}s', path);
    return;
  }

  navPathStack.pushPath({ name: path });
}
```

## 网络安全

- 网络请求始终使用 HTTPS
- 验证服务器证书
- 实现请求超时和重试策略
- 不在网络请求/响应日志中记录敏感数据（如令牌、用户凭据）

## 数据存储安全

- 对敏感的本地数据使用加密首选项 (Encrypted Preferences)
- 不再需要的敏感数据应及时从内存中清除
- 实现适当的数据生命周期管理
- 在选择存储机制时考虑数据分类（公开、内部、敏感）

## 依赖安全

- 仅使用来自可信来源（官方 ohpm 仓库）的依赖
- 检查 `oh-package.json5` 中的依赖版本
- 定期检查第三方库的已知漏洞
- 锁定依赖版本，避免意外更新
