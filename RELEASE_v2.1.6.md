# v2.1.6

这一版设备数量翻了一倍：17 台新设备、2 处修复，以及一处会影响所有手柄的去重逻辑。

## 新增设备

| 设备 | 类型 | 贡献者 |
|---|---|---|
| MCHOSE V7 Pro | 鼠标 | @Miku-H |
| MCHOSE G87 V3 | 键盘 | @zqw66 |
| ATK V75 | 键盘 | @EshonT |
| ATK 烈空 F1 Extreme | 鼠标 | @Fewfind |
| ATK X1 Ultimate | 鼠标 | @YU030X |
| KEYCHRON M6 | 鼠标 | @fushigi823 |
| SteelSeries Arctis Nova Pro X / Pro | 耳机 | @SKI-NIGHT |
| AUSDOM G03 Ultra | 鼠标 | @AliangHam |
| VALKYRIE VK M3 | 鼠标 | @dynamicoder98 |
| XINMENG M87 | 键盘 | @bfzds |
| SONY INZONE H5 | 耳机 | @Daieenbo |
| ZOWIE EC2-DW | 鼠标 | @Daieenbo |
| AULA SC580se | 鼠标 | @Tarrasques |
| EWEADN X87 | 键盘 | @Tarrasques |
| VGN V98 Pro | 键盘 | @SKI-NIGHT |
| LEADJOY Saber Plus | 手柄 | @SKI-NIGHT |
| FLYDIGI Vader 5 Pro | 手柄 | @zqw66 |
| RAPOO MK 系列组合接收器 | 鼠标 | @zqw66 |

适配器总数达到 41 个，覆盖 25 个品牌。

## 修复：XIBERIA T7 恒显示 100%

接收器有两个设备索引，回报的东西完全不同：

```
55 65 00 -> 55 65 00 64    索引 0 = 接收器供电口径，恒 100
55 65 01 -> 55 65 01 25    索引 1 = 耳机本体电池，37%
             └─ 数分钟后同一命令回 2A（42%），随真实电量变化
```

旧代码读索引 0，所以电量永远是 100%。改为索引 1，并只接受索引 1 的应答——接收器会主动推送其他索引的帧，不过滤的话仍会拿到 100。

## 修复：EWEADN A5 Pro 插线时状态错误

鼠标协议没有独立的充电标识位：充电时不返回电量，电量字段改成 `0xFF`。旧代码把它当有效值处理，卡片会出现「充电中」配一个空液面。

现在 `0xFF` 与 USB 连接都按充电处理，百分比留空，由卡片显示历史读数（灰色）。同时这类设备首次读取时就会建卡，不再被当成"没数据"跳过。

## 改进

- **XInput 去重**：通过 `XInputGetCapabilitiesEx`（序号 108）读取手柄槽位的 VID/PID，跳过已有专用适配的设备（LEADJOY、飞智）。之前飞智接收器会同时出现「XInput 满电」和「真实电量」两张卡。
- **ATK 型号表**：`373B` 下一个 PID 对应一个型号，改成表驱动后新增型号只需加一行，不再复制整套 Provider。
- **设备识别收紧**：新增的 Provider 全部按精确 PID 匹配，只有型号确实不可知时才退回类别名（如雷柏组合接收器显示为 `Mouse`）。

## 已知限制

- 迈丛 K99 v2 与 G75 Pro 共用 `3554:FA09`，G75 Pro 会显示为 K99 v2。
- ATK A9 Air 大师+ 与 VGN V98 Pro、ATK V75 共用 `320F:5088`，靠 UsagePage 区分，理论上仍可能误判。
- 雷柏 MK 系列组合接收器不报型号，卡片显示 `Mouse`。
- XINMENG M87 伪装成 `05AC:024F`（苹果键盘），需二次校验才能确认身份。
- XInput 手柄只能读四档电量。
- 从未上报过电量的设备在休眠时无法被唤醒查询。

## 致谢

这一版几乎全部由社区完成，感谢每一位在自己的硬件上抓包、验证并提交协议的人：

@Miku-H、@zqw66、@EshonT、@Fewfind、@YU030X、@fushigi823、@SKI-NIGHT、
@AliangHam、@dynamicoder98、@bfzds、@Daieenbo、@Tarrasques

其中 @fushigi823 的 KEYCHRON M6 附带完整测试脚本与协议文档，@bfzds 的 XINMENG M87 主动处理了接收器伪装 ID 的问题，@EshonT 的 ATK V75 记录了完整的插拔三态时序——这些细节让合并过程省了很多事。

以及此前版本中完成适配的 @yiwluoq、@Mor16rty、@whitzard0421、@koobzx、@ptaritsu、@Cantrarella、
@RealRayTan、@Yim-7、@CLR0512、@waitter-01、@HSOTrany80、@study-yang、@yuanmie、@LinWeiLong、@znc15、@WeiqiaoCode，
和分享雷蛇与狼蛛协议的 B 站网友 木兮丶念旧。

## 下载

`Voltide.exe`（8.4 MB，单文件，无需安装，无需管理员权限）
