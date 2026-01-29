

# Gigabyte Z490M Gaming X黑苹果EFI

## 配置

```code
主板:	Gigabyte Z490M Gaming X	 
内存:	Kingston DDR4 3200 16G x 4
cpu:  Intel(R) Core(TM) i7-10700 CPU @ 2.90GHz	 
硬盘:	京东京造 KP系列 2T
显卡: ASUS TUF3-RX 5700 XT-O8G-GAMING OC
声卡：Realtek ALC S1220A	 
网卡:	Intel I219-V  MAC:18:c0:4d:a9:a8:31
     Aquantia AQC107-B0 万兆网卡
     苹果拆机943602CDP 蓝牙4.2 MAC:A8:BE:27:CB:99:22
电源:	美商海盗船RM650X 
显示器: 冠捷AOC-U2790B/U2790R3B-4K-UHD 各一台
散热风扇: 冰曼MT880大双塔
BIOS:F23 Smbios：IMac 20,2
```

## BIOS F23

Step 1: Default - Save - Reboot

Step 2: setting

| 项目                                | 路径                                     | 是否开启                                                     |
| ----------------------------------- | ---------------------------------------- | ------------------------------------------------------------ |
| X.M.P                               | Tweaker                                  | Profile1  就是VT-x 3200Mhz                                   |
| Hyper-Threading                     | Tweaker\Advanced CPU Settings\           | 允许                                                         |
| VT-d                                | Tweaker\Advanced CPU Settings\           | 取决于OC中DisableioMapper的值Yes--Enable                     |
| VT-x                                | Tweaker\Advanced CPU Settings\           | 允许                                                         |
| Execute Disable Bit                 |                                          | 允许，未发现该设置                                           |
| Internal Graphics                   | Settings\IO Ports\                       | 允许                                                         |
| Above 4G decoding                   | Settings\IO Ports\                       | 允许(该项为有效后Z490主板必须选上Re-size BAR Support为 Disabled) |
| Serial Port                         | Settings\IO Ports\Super IO Configuration | 不允许                                                       |
| EHCI/XHCI Hand-off                  | Settings\IO Ports\USB configuration      | 允许                                                         |
| SATA Controllerl                    | Settings\IO Ports\ SATA and RST          | 允许                                                         |
| SATA Mode                           | Settings\IO Ports\ SATA and RST          | `AHCI`                                                       |
| Intel SGX                           | Settings\Miscellaneous\                  | 不允许                                                       |
| Intel Platform Trust Technology PTT | Settings\Miscellaneous\                  | 不允许. 必须                                                 |
| Security Device Support             | Settings\Miscellaneous\Trusted Computing | 不允许                                                       |
| OS type (Windows 10 Feautres)       | Boot\                                    | Ohter OS                                                     |
| Fast Boot                           | Boot\                                    | 不允许. 必须 否则影响睡眠                                    |
| CSM                                 | Boot\                                    | 不允许. 必须                                                 |
| CFG Lock                            | Boot\                                    | 不允许. 必须                                                 |
| Security Option                     | Boot\                                    | System                                                       |
| Secure Boot Enable                  | Boot\Secure Boot                         | 不允许                                                       |
| Secure Boot Mode                    | Boot\Secure Boot                         | Custom                                                       |
|                                     |                                          |                                                              |
| 重启再次进入之后                    |                                          |                                                              |
| DVMT Pre-Allocated(iGPU Memory)     | Settings\IO Ports\                       | 256 MB                                                       |
| DVMT Total Gfx Mem                  | Settings\IO Ports\                       | MAX                                                          |
|                                     |                                          |                                                              |

## **工作环境**

| 操作系统：     | macOS 15.3                                                |
| -------------- | --------------------------------------------------------- |
| 引导工具：     | OpenCore 1.0.3                                            |
| 配置工具：     | OpenCore_Configurator：2.77.1.0                           |
| SMBIOS：       | IMac 20,2  i7-10700K 及更高版本（即 8 核及更高版本）      |
| 平台-id/设备id | 0x9BC50003 /  0x9BC58086  iGPU 仅用于计算任务而不驱动显示 |

## 使用的Kext

| 驱动名称（必备）                                             | 版本 | 用途                                                         |
| ------------------------------------------------------------ | ---- | ------------------------------------------------------------ |
| [Lilu.kext](https://github.com/acidanthera/Lilu)             |      | 为 AppleALC、WhateverGreen、VirtualSMC 和其他 kexts 所需的驱动打补丁，优先级最高，黑苹果必须。 |
| [VirtualSMC.kext](https://github.com/acidanthera/VirtualSMC) |      | 模拟真实 mac 上的 SMC 芯片，没有这个 macOS 将无法启动。      |
| [WhateverGreen.kext](https://github.com/acidanthera/WhateverGreen) |      | 用于图形修补、DRM 修复、主板 ID 检查、帧缓冲区修复等；所有 GPU 都受益于这个 kext。 |
| [AppleALC.kext](https://github.com/acidanthera/AppleALC)     |      | 用于 AppleHDA 修补，允许支持大多数板载声音控制器。           |
| [IntelMausi.kext](https://github.com/acidanthera/IntelMausi) |      | 官方支持 Intel 的 82578、82579、I217、I218 和 I219 网络控制器。 |
| USBMap.kext                                                  |      | 自己定制的usb端口映射                                        |
| [SMCProcessor.kext](https://github.com/acidanthera/VirtualSMC/tree/master/Sensors) |      | 用于监控 CPU 温度，不适用于基于 AMD CPU 的系统。             |
| [SMCSuperIO.kext](https://github.com/acidanthera/VirtualSMC/tree/master/Sensors) |      | 用于监控风扇速度，不适用于基于 AMD CPU 的系统。              |

## 博通无线网卡驱动

| 驱动名称                                                     | 版本 | 用途                                      |
| ------------------------------------------------------------ | ---- | ----------------------------------------- |
| [AirportBrcmFixup](https://github.com/acidanthera/AirportBrcmFixup) |      | 修复博通网卡的无线连接问题                |
| [BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM)  |      | 注入博通网卡数据                          |
| [HibernationFixup](https://github.com/acidanthera/HibernationFixup) |      | 修复网卡带来的休眠问题                    |
| [BlueToolFixup.kext][ https://github.com/acidanthera/BrcmPatchRAM/] |      | 博通网卡自带的蓝牙驱动                    |
| [BrcmFirmwareData.kext](https://github.com/acidanthera/BrcmPatchRAM) |      | 注入博通网卡数据                          |
| [AMFIPass.kext](https://github.com/LoveJessyChen/AMFIPass-Kext) |      | 博通无线网卡驱动工具,取代amfi=0x80参数    |
| [IOSkywalkFamily.kext](https://github.com/dortania/OpenCore-Legacy-Patcher/tree/e21efa975c0cf228cb36e81a974bc6b4c27c7807/payloads/Kexts/Wifi) |      | 支持博通（Broadcom）系列的Wi-Fi和蓝牙模块 |
| [IO80211FamilyLegacy.kext](https://github.com/dortania/OpenCore-Legacy-Patcher/tree/e21efa975c0cf228cb36e81a974bc6b4c27c7807/payloads/Kexts/Wifi) |      | 支持博通（Broadcom）系列的Wi-Fi和蓝牙模块 |
|                                                              |      |                                           |

## 第三方设备驱动

Aquantia AQC107 万兆网卡在15下需要打补丁。

| 驱动名称（特有）                                  | 版本 | 用途                                                        |
| ------------------------------------------------- | ---- | ----------------------------------------------------------- |
| [NVMeFix](https://github.com/acidanthera/NVMeFix) |      | 用于修复非 Apple NVMe 上的电源管理和初始化。/15版后不再适用 |
| RadeonSensor.kext                                 |      | 读取 GPU 温度                                               |
| SMCRadeonGPU.kext                                 |      | 将 GPU 温度导出到 VirtualSMC                                |
|                                                   |      |                                                             |
|                                                   |      |                                                             |

## 使用的UEFI Drivers

| 名称                | 版本 | 用途                 |
| ------------------- | ---- | -------------------- |
| OpenRuntime.efi     |      | 内存运用等必要的插件 |
| OpenCanopy.efi      |      | 加载第三方开机主题   |
| OpenHfsPlus.efi     |      | HFS格式文件系统      |
| AudioDxe.efi        |      | 开机声音效果         |
| OpenNtfsDxe.efi     |      | 识别NTFS分区         |
| ResetNvramEntry.efi |      | 重置NVRAM            |
| CrScreenshotDxe.efi |      | 按 F10 保存截图      |

## 使用的TOOLS

| 工具名称        | 版本或参数 | 用途                            |
| --------------- | ---------- | ------------------------------- |
| OpenShell.efi   |            | 提供一个shell外壳，供命令行使用 |
| CleanNvram.efi  |            | 清空Nvram                       |
| ResetSystem.efi |            | 重置系统，参数：shutdown关机    |
|                 |            |                                 |



## 我的三码

| System product name  | iMac20,2                             |
| -------------------- | ------------------------------------ |
| System serial number |   |
| System UUID          |  |
| MLB                  |  |
| BoardID              |  |
| Rom（MAC）           |  |
| Apple ID             |  |



## 功能测试

- [x] Intel UHD 630 iGPU
- [x] ALC1200 Internal Speakers
- [x] ALC1200 HDMI Audio Output
- [x] All USB Ports 
- [x] Wi-Fi and Bluetooth BCM943602CDP Module
- [x] Intel (11)I219-V LAN
- [x] NVRAM
- [x] Windows boot from OpenCore



## 配置工具参考网站

[Acidanthera](https://github.com/acidanthera) 

[OpenCore Configurator](https://mackie100projects.altervista.org/category/opencore-configurator-changelog/)   /   [OCAuxiliaryTools](https://github.com/ic005k/OCAuxiliaryTools)  /  [PLIST Editor](https://apps.apple.com/us/app/plist-editor/id1157491961?mt=12)  /  [ProperTree](https://github.com/corpnewt/ProperTree)



[OCLP-Mod](https://github.com/laobamac/OCLP-Mod)   /   [OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher)



[USBInjectAll](https://bitbucket.org/RehabMan/os-x-usb-inject-all/downloads)

[USBToolBox](https://github.com/USBToolBox/tool)  /  [USBMap](https://github.com/corpnewt/USBMap) 



[Hackintool](https://github.com/headkaze/Hackintool)  /  [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 



[SSDTTime](https://github.com/corpnewt/SSDTTime)  /  [MaciASL](https://github.com/acidanthera/MaciASL)







