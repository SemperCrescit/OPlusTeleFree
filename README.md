# 解除欧加真系统长焦限制模块

一个 KernelSU / Magisk 模块，用于解除 OPPO、一加、realme（欧加真）手机对
第三方相机的长焦镜头限制。

## 作用

欧加真系统默认只允许官方相机调用长焦镜头，第三方相机（包括谷歌相机、
GCam 移植版、各类扫码/拍照 App）在切换镜头时只能看到主摄和超广角，
长焦被系统屏蔽。

刷入本模块后：

- 任意包名的第三方相机都能枚举并使用长焦镜头
- 谷歌相机可以正常调用长焦，恢复完整焦段
- 不修改系统分区，不替换相机 App，重启后自动生效

## 原理

开机早期（post-fs-data 阶段）读取系统相机配置文件
`/odm/etc/camera/CameraHWConfiguration.config`，把其中
`[OemRequestAvailableCapabilities]` 段里限制第三方调用的
`SystemCamera` 改为全部开放，再用 bind mount 覆盖回原位置。

原文件本身不被修改，属于无痕方式；模块卸载并重启后即完全恢复原状。

## 要求

- 已 Root：KernelSU / Magisk
- 系统内存在 `/odm/etc/camera/CameraHWConfiguration.config`
  （ColorOS / OxygenOS / realme UI 的欧加真机型一般都有）
- 长焦镜头本身可用（硬件正常）

## 安装

1. 在 KernelSU / Magisk 管理器中刷入本模块的 zip
2. 重启手机
3. 打开谷歌相机，切换到长焦焦段验证

## 卸载

在管理器中移除模块并重启即可，无残留。

## 说明

- 只改相机能力配置，不涉及联网、不上传数据、不含任何二进制程序
- 系统相机（官方相机 App）不受影响
- 模块 id 保持 `camera_enhancement` 不变，可直接覆盖升级旧版本
- 系统升级后如配置路径或格式变化，模块可能失效，届时需重新适配