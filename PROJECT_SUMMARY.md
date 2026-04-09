# nRF Connect 项目摘要

**nRF Connect**（前身为 nRF Master Control Panel）是一款专为低功耗蓝牙（Bluetooth Smart）开发者设计的应用程序。它允许开发者扫描附近的 BLE 设备并与其进行通信。Android 版本的 nRF Connect 需要 Android 4.3 或更高版本。

## 主要功能特性

1. **设备扫描**：扫描范围内的蓝牙设备（Bluetooth Smart）。
2. **RSSI 数据展示**：以图表形式显示 RSSI（接收信号强度指示），并支持导出为 CSV 或 EXCEL 格式。
3. **数据包历史记录**：显示带有 RSSI、数据包变化以及广播间隔的详细数据包历史。
4. **多设备连接**：支持同时连接到多个设备。
5. **设备服务与特征信息**：展示设备的服务（Services）和特征（Characteristics）。
6. **读写特征**：支持对特征进行读取和写入操作。
7. **配置 GATT 服务器**：允许配置 GATT Server。
8. **外设模式**：支持 BLE 广播功能（仅限最新的 Android 5+ 设备）。
9. **日志记录**：将事件和数据包记录到 nRF Logger 应用中。
10. **设备固件升级 (DFU)**：支持基于 BLE 的无线固件升级。
11. **自动化测试**：支持执行包含测试套件的 XML 脚本来进行自动化测试。
12. **特征解析与 Eddystone 支持**：可以解析大多数蓝牙 SIG 采用的特征和部分专有特征；支持解析、解密 EID 和 Eddystone Config Service。

## 关键模块说明

- **DFU (设备固件升级)**: 支持对 nRF5 设备进行无线升级（Soft Device, Bootloader 或应用程序）。SDK 6.1 及以上支持“无按键（buttonless）”DFU 升级。SDK 7.0 及以上的 Bootloader 需要扩展初始化包（init packet）。自版本 3.0 起已支持 ZIP 格式的升级包分发。
- **自动化测试 (Automated testing)**: 允许运行 XML 脚本进行测试。开发者可以设定特定的参数键值对进行执行，通过复制测试模板和 `test.bat` 在 PC 上直接启动并运行测试。
- **宏 (Macros)**: 自 4.4.0 版本起，支持记录宏或从 XML 文件导入宏来自动化操作。

> 注：本项目不提供 nRF Connect 应用的源代码。
