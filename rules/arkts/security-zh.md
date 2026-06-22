---
paths:
  - "**/*.ets"
  - "**/*.ts"
  - "**/module.json5"
translated_from: security.md
translated_at: 2026-06-22
---

# HarmonyOS / ArkTS 安全

> 本文档在 [common/security.md](../common/security.md) 的基础上，补充 HarmonyOS 特有的安全实践。

## 权限管理

### 在 module.json5 中声明权限

所有需要权限的系统 API 调用都必须声明权限：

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

在调用系统 API 之前，请确认：

- [ ] 已在 `module.json5` 中声明权限
- [ ] 在资源文件中定义了权限原因字符串（针对面向用户的权限）
- [ ] 对敏感权限（相机、位置等）已实现运行时权限请求
- [ ] API 调用前进行权限检查，并在被拒绝时有优雅的降级处理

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

- **绝不**在 `.ets`/`.ts` 源文件中硬编码 API 密钥、令牌或密码
- 对非敏感配置使用 HarmonyOS Preferences API
- 对敏感凭据使用 HarmonyOS Keystore
- 环境特定配置应通过构建配置文件管理

```typescript
// 错误：硬编码密钥
const API_KEY: string = 'sk-xxxxxxxxxxxx';

// 正确：从构建配置文件获取（非敏感）
import { BuildProfile } from 'BuildProfile';
const endpoint = BuildProfile.API_ENDPOINT;

// 正确：使用 HUKS 加密/解密数据，不暴露密钥材料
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

- 在处理所有用户输入之前进行验证
- 在 UI 中显示数据之前进行清理以防止注入攻击
- 在导航之前验证深层链接参数

```typescript
// 导航前验证
function handleDeepLink(uri: string): void {
  const allowedPaths: string[] = ['detail', 'settings', 'profile'];
  const parsed = new URL(uri);
  const path = parsed.pathname.replace('/', '');

  if (!allowedPaths.includes(path)) {
    hilog.warn(0x0000, 'DeepLink', '无效的深层链接路径: %{public}s', path);
    return;
  }

  navPathStack.pushPath({ name: path });
}
```

## 网络安全

- 始终使用 HTTPS 进行网络请求
- 验证服务器证书
- 实现请求超时和重试策略
- 切勿在网络请求/响应日志中记录敏感数据（令牌、用户凭据）

## 数据存储安全

- 对敏感的本地数据使用加密首选项
- 不再需要时，从内存中清除敏感数据
- 实现合理的数据生命周期管理
- 在选择存储机制时考虑数据分类（公开、内部、机密）

## 依赖安全

- 仅使用可信来源（官方 ohpm 仓库）的依赖
- 在 `oh-package.json5` 中验证依赖版本
- 定期检查第三方库中已知的安全漏洞
- 锁定依赖版本以避免意外更新
