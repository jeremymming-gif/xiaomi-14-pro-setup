# AI Agent 执行方案：将通行密钥提供方切换为 Google

仅适用于实测设备：国行 Xiaomi 14 Pro `23116PN5BC`（`shennong`）、澎湃 OS 4 `OS4.0.2.0.XNBCNXM`、Android 用户 `0`。用户要求在这台设备配置时，按顺序执行。

本操作只切换 Android 选择的凭据提供方，不迁移已保存在小米通行密钥管理器中的密钥。小米说明国行系统默认使用小米管理器，且小米与 Google 管理器的数据互不相通。

## 检查

1. 运行 `adb devices -l`，确认只有一台已授权设备。若连接多台设备，明确选中目标序列号；不要在报告或仓库中公开序列号。
2. 核对设备：

   ```sh
   adb shell getprop ro.product.model
   adb shell getprop ro.product.device
   adb shell getprop ro.build.version.incremental
   adb shell getprop sys.boot_completed
   adb shell am get-current-user
   ```

   预期依次为 `23116PN5BC`、`shennong`、`OS4.0.2.0.XNBCNXM`、`1`、`0`。任一项不符就停止。

3. 确认小米和 Google 凭据提供方都已安装并可用。可先查询 Credential Provider 服务：

   ```sh
   adb shell cmd package query-services --components -a android.service.credentials.CredentialProviderService
   ```

   同时在系统「密码、密钥和账号」或凭据管理器设置中确认 Google 可选。实测组件为：

   ```text
   Xiaomi: com.miui.passwords/com.miui.passwords.credential.provider.XiaomiCredentialProviderService
   Google: com.google.android.gms/com.google.android.gms.auth.api.credentials.credman.service.PasswordAndPasskeyService
   ```

   若查询命令在该系统不可用，检查 `dumpsys package com.miui.passwords` 和 `dumpsys package com.google.android.gms` 中的服务声明，并由系统 UI 确认可用性。组件与预期不同、服务不存在或 Google 不可选时停止，不猜组件名。

4. 在系统凭据/通行密钥设置中将 Google 密码管理工具选为首选提供方。然后读取并记录这两个值：

   ```sh
   adb shell settings --user 0 get secure credential_service
   adb shell settings --user 0 get secure credential_service_primary
   ```

   `credential_service` 保存当前选择的凭据提供方组件（可为多个）；`credential_service_primary` 保存首选提供方。Android 源码说明见 [Settings.java](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/core/java/android/provider/Settings.java)。

   - 若两个值都已是上面的 Google 组件，跳过写入并进入验证。
   - 若两个值都仍是上面的 Xiaomi 组件，继续下一步。
   - 若值为空、混合、含其他组件或无法确认，停止。不要覆盖未知状态。

5. 把当前两个原值保存在本次本机执行上下文中，用于必要时回滚。不要把原值、设备序列号、账号、PIN、二维码、截图或命令输出写入仓库、公开日志或聊天记录。

## 配置和验证

只有在上一步确认两个原值都指向 Xiaomi 组件后，才执行以下两条写入：

```sh
adb shell settings --user 0 put secure credential_service com.google.android.gms/com.google.android.gms.auth.api.credentials.credman.service.PasswordAndPasskeyService
adb shell settings --user 0 put secure credential_service_primary com.google.android.gms/com.google.android.gms.auth.api.credentials.credman.service.PasswordAndPasskeyService
```

再读取两项设置，必须都精确等于 Google 组件。若任一写入报错或读回不符，按下文恢复两个原值并停止。

让用户在支持通行密钥的应用或网站发起一次创建流程。按以下层级分别报告，不要把前一层当作最终成功：

1. 两项设置都读回 Google：系统选择状态已切换。
2. 创建流程出现 Google 密码管理工具验证/PIN 页面：该流程已进入 Google 提供方。
3. 在 Google 密码管理工具中能找到新建的对应通行密钥：才确认最终创建和保存成功。

本次实测中 Telegram 创建流程进入了 Google PIN 页面；数字 PIN 输入失败，用户在 Mac Chrome 的 Google 密码管理工具中改为字母数字 PIN 后反馈流程成功。此为单次实测经验，不保证对其他账号或场景适用；不要自动重置 PIN，也不要把 Google 全部通行密钥重置作为排障步骤。官方 PIN 说明：[管理 Google 密码管理工具 PIN 码](https://support.google.com/chrome/answer/16608973?hl=zh-Hans)。

## 恢复

只有在执行本次操作且读回异常时，才将第 5 步保存的两个原值分别作为最后一个参数，执行 `adb shell settings --user 0 put secure credential_service 原值` 和 `adb shell settings --user 0 put secure credential_service_primary 原值`。替换为记录的完整原值后再执行，不要直接复制占位文字。读回确认两项均已恢复；否则停止并报告。不要用猜测值替代原值。

若之后设备重启，重新核对两项设置和目标应用流程；本机实测设置在普通重启后保留，但不要将其视为其他版本的保证。

## 适用范围与来源

- 小米关于中国大陆版系统管理器及数据不互通的说明：[小米澎湃 OS 通行密钥开发指南](https://dev.mi.com/xiaomihyperos/documentation/detail?pId=1939)
- Android 凭据提供方概念：[Credential Manager](https://developer.android.com/identity/sign-in/credential-provider)
- 设备、版本、组件及流程结果均来自一台实机；此方案未验证其他机型/系统版本，也未据此断言 Telegram 中的最终密钥已确认保存。
