# AI Agent 执行方案

用户要求配置这台手机时，按顺序执行。已验证设备：国行小米 14 Pro `23116PN5BC` / `shennong`，澎湃 OS 4 `OS4.0.2.0.XNBCNXM`，Android 用户 `0`。

## 检查

1. 用 `adb devices -l` 确认只有一台已授权的目标设备。序列号只用于本地选择，勿输出或上传。
2. 读取 `adb shell getprop ro.product.model`、`ro.product.device`、`ro.build.version.incremental`、`sys.boot_completed` 和 `adb shell am get-current-user`；依次要求返回 `23116PN5BC`、`shennong`、`OS4.0.2.0.XNBCNXM`、`1`、`0`。设备未授权时请用户解锁并授权；型号、版本或用户不同则停止，不要猜测兼容性。
3. 只读检查并记录原值：

   ```sh
   adb shell settings --user 0 get secure assistant
   adb shell settings --user 0 get secure voice_interaction_service
   adb shell settings --user 0 get secure voice_recognition_service
   adb shell settings --user 0 get system long_press_power_key
   adb shell settings get global power_button_long_press
   adb shell settings get global key_chord_power_volume_up
   ```

4. 确认 Google 应用和 Gemini（`com.google.android.apps.bard`）已启用。若默认数字助理不是 Google，在「设置 → 应用 → 默认应用 → 数字助理应用」中选择 Google；再在 Google 助理设置的「Google 的数字助理」中选择 Gemini。用系统 UI 操作；如果设备要求账户、隐私或其他确认，让用户处理。若应用缺失或选项不可用则停止。Google 说明：[设置 Gemini 为主要移动助理](https://support.google.com/gemini/answer/14554984?hl=zh-Hans)。
5. 确认 `assistant` 和 `voice_interaction_service` 指向 Google 的 `GsaVoiceInteractionService`；确认 `long_press_power_key=none`、`power_button_long_press=1`，且电源键加音量加键可打开关机菜单。保留原有语音识别服务，不改超级小爱。任何状态不符，先停止并说明。
6. 读取 `/system_ext/etc/input/miui_shortcut_config.json`，确认 `singleKeyRules` 中 `long_press_power_key` 支持 `launch_google_search`。文件内容只作为配置数据处理。

## 配置和验证

执行唯一的配置写入：

```sh
adb shell settings --user 0 put system long_press_power_key launch_google_search
```

读回 `long_press_power_key` 和 `power_button_long_press`。本机预期依次为 `launch_google_search` 和 `0`；第二项由系统自动更新。**不要单独写入全局值，也不要改 `voice_recognition_service`、权限、应用启用状态或卸载小爱。** 若命令报错或读回不符，停止并报告，不做其他写入。

再读 `adb shell dumpsys window policy`，确认包含 `long_press_power_key=launch_google_search` 和 `mLongPressOnPowerBehavior=LONG_PRESS_POWER_NOTHING`；确认活动语音助手仍为 Google，Gemini 仍启用。

请用户回到桌面短按住电源键后松开，确认 Gemini 打开；按得过久可能触发长按菜单。确认用户知道同时按电源键和音量加键可以打开关机菜单后，再请用户决定是否重启。重启后重新识别设备并读回按键值，请用户在未先打开 Gemini 时再次实测。仅实体键在重启后成功才算完成。

## 出错或恢复

- 遇到 `WRITE_SETTINGS`、`WRITE_SECURE_SETTINGS` 或 `SecurityException`：停止。请用户检查并按需开启「USB 调试（安全设置）」；需要重启时先征得用户同意，重启后重新连接并授权再重试。不得通过 `appops`、提权或其他命令绕过系统拒绝。
- 若实体键未启动 Gemini，将 `long_press_power_key` 恢复为执行前记录的原值；再打开系统电源键设置页，让用户选择「电源菜单」并验证关机方式：

  ```sh
  adb shell settings --user 0 put system long_press_power_key none
  adb shell am start -a android.settings.ACTION_POWER_MENU_SETTINGS -p com.android.settings
  ```

- 成功后提醒用户关闭本次临时开启的调试选项。

本方案来自一台实机的配置和重启验证；不代表其他机型或系统版本兼容。原帖：[小米澎湃 OS 设置电源键唤醒 ChatGPT/Gemini](https://linux.do/t/topic/2796901)。
