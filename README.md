<div align="center">

# 🎯 AutoAttend

### 基于人脸识别的智能考勤系统

![Qt](https://img.shields.io/badge/Qt-5.x-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-4.5.2-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![C++](https://img.shields.io/badge/C++-11-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![SeetaFace](https://img.shields.io/badge/SeetaFace-2.x-FF6F00?style=for-the-badge&logo=data&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

<br/>

**🚀 一套完整的人脸识别考勤解决方案，支持人脸注册、实时识别、自动打卡、数据查询**

[功能特性](#-功能特性) • [系统架构](#-系统架构) • [项目结构](#-项目结构) • [环境配置](#-环境配置) • [编译运行](#-编译运行) • [使用说明](#-使用说明)

---

</div>

## ✨ 功能特性

<table>
<tr>
<td width="50%">

### 🖥️ 服务端 (AttendanceServer)

- ✅ **员工注册** — 支持拍照 / 上传照片注册人脸
- ✅ **实时识别** — 接收客户端人脸图片并进行比对
- ✅ **自动考勤** — 识别成功后自动写入考勤记录
- ✅ **数据管理** — 员工信息与考勤记录查询
- ✅ **多线程处理** — 人脸识别在独立线程执行，不阻塞 UI

</td>
<td width="50%">

### 📱 客户端 (FaceAttendance)

- ✅ **摄像头采集** — 实时捕获摄像头画面
- ✅ **人脸检测** — 基于 Haar 级联分类器实时检测人脸
- ✅ **智能发送** — 检测到人脸后自动发送至服务器识别
- ✅ **结果展示** — 实时显示识别结果（工号、姓名、部门、时间）
- ✅ **断线重连** — 自动检测连接状态，断线后定时重连

</td>
</tr>
</table>

---

## 🏗️ 系统架构

```
┌─────────────────────────────────────────────────────────────────┐
│                        系统整体架构                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌──────────────┐    TCP (Port 9999)    ┌──────────────────┐   │
│   │              │ ───────────────────► │                  │   │
│   │   客户端      │    人脸图片数据       │     服务端        │   │
│   │ FaceAttendance│ ◄─────────────────── │ AttendanceServer │   │
│   │              │    JSON 识别结果       │                  │   │
│   └──────┬───────┘                      └────────┬─────────┘   │
│          │                                       │             │
│          ▼                                       ▼             │
│   ┌──────────────┐                      ┌──────────────────┐   │
│   │   OpenCV     │                      │   SeetaFace 引擎  │   │
│   │ Haar 人脸检测 │                      │  人脸注册 & 识别   │   │
│   └──────────────┘                      └────────┬─────────┘   │
│                                                  │             │
│                                                  ▼             │
│                                          ┌──────────────────┐   │
│                                          │     MySQL 数据库   │   │
│                                          │  employee / attendance │
│                                          └──────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 📡 通信流程

```
客户端                                服务端
  │                                     │
  │  1. 摄像头采集帧                     │
  │  2. Haar 检测人脸区域                │
  │  3. 编码为 JPG 发送 ───────────────► │
  │                                     │  4. 解码图片
  │                                     │  5. SeetaFace 人脸识别
  │                                     │  6. 查询数据库匹配员工
  │                                     │  7. 写入考勤记录
  │  8. 显示考勤结果 ◄────────────────  │
  │     (JSON: 工号/姓名/部门/时间)       │
  │                                     │
```

---

## 📂 项目结构

```
AutoAttend/
├── 📄 README.md
│
└── 📁 AutoAttend1.0/
    │
    ├── 📁 AttendanceServer/          # 🖥️ 服务端程序
    │   ├── main.cpp                  #   程序入口
    │   ├── attendancewin.h/cpp/ui    #   主窗口 - 考勤监控
    │   ├── registerwin.h/cpp/ui      #   员工注册窗口
    │   ├── selectwin.h/cpp/ui        #   数据查询窗口
    │   ├── qfaceobject.h/cpp         #   人脸识别引擎封装
    │   └── AttendanceServer.pro      #   Qt 工程文件
    │
    ├── 📁 FaceAttendance/            # 📱 客户端程序
    │   ├── main.cpp                  #   程序入口
    │   ├── faceattendence.h/cpp/ui   #   人脸考勤主界面
    │   ├── image.qrc                 #   资源文件
    │   └── FaceAttendance.pro        #   Qt 工程文件
    │
    ├── 📁 SeetaFace/                 # 🧠 人脸识别库
    │   ├── bin/                      #   DLL 动态库
    │   │   ├── libSeetaFaceDetector.dll
    │   │   ├── libSeetaFaceLandmarker.dll
    │   │   ├── libSeetaFaceRecognizer.dll
    │   │   ├── libSeetaFaceTracker.dll
    │   │   ├── libSeetaNet.dll
    │   │   └── libSeetaQualityAssessor.dll
    │   └── lib/                      #   链接库文件
    │
    ├── 📁 opencv452/                 # 📷 OpenCV 库
    │   └── ...
    │
    └── 📁 TCP_UDP网络工具/            # 🔧 网络调试辅助工具
        └── TCP_UDPNetwork.exe
```

---

## ⚙️ 环境配置

### 依赖项

| 依赖 | 版本 | 说明 |
|:---:|:---:|:---|
| **Qt** | 5.x | GUI 框架，需包含 `core gui network sql` 模块 |
| **OpenCV** | 4.5.2 | 计算机视觉库，用于图像处理和人脸检测 |
| **SeetaFace** | 2.x | 开源人脸识别引擎，用于人脸注册和比对 |
| **MySQL** | - | 数据库存储员工信息和考勤记录 |
| **MinGW** | 64-bit | C++ 编译器 |

### 数据库配置

需要创建 MySQL 数据库，包含以下两张表：

```sql
-- 员工信息表
CREATE TABLE employee (
    employeeID  INT PRIMARY KEY AUTO_INCREMENT,
    name        VARCHAR(50)    NOT NULL,
    sex         VARCHAR(4),
    birthday    VARCHAR(20),
    address     VARCHAR(200),
    phone       VARCHAR(20),
    faceID      BIGINT,                    -- SeetaFace 注册返回的人脸 ID
    headfile    VARCHAR(200)               -- 头像文件路径
);

-- 考勤记录表
CREATE TABLE attendance (
    id          INT PRIMARY KEY AUTO_INCREMENT,
    employeeID  INT            NOT NULL,
    attime      TIMESTAMP      DEFAULT CURRENT_TIMESTAMP
);
```

---

## 🔨 编译运行

### 1. 配置 `.pro` 文件

修改 `AttendanceServer.pro` 和 `FaceAttendance.pro` 中的路径，指向你的本地依赖目录：

```qmake
# OpenCV 路径
LIBS += <你的OpenCV路径>/lib/libopencv*
INCLUDEPATH += <你的OpenCV路径>/include

# SeetaFace 路径
LIBS += <你的SeetaFace路径>/lib/libSeeta*
INCLUDEPATH += <你的SeetaFace路径>/include
```

### 2. 编译

```bash
# 服务端
cd AutoAttend1.0/AttendanceServer
qmake AttendanceServer.pro
make

# 客户端
cd AutoAttend1.0/FaceAttendance
qmake FaceAttendance.pro
make
```

### 3. 运行

1. 确保 MySQL 服务已启动
2. 将 SeetaFace 的 `model/` 目录和 OpenCV 的 Haar 分类器 XML 放置到正确路径
3. 先启动 **服务端** `AttendanceServer`
4. 再启动 **客户端** `FaceAttendance`

---

## 📖 使用说明

### 员工注册

1. 打开服务端，进入 **注册页面**
2. 填写员工信息（姓名、性别、生日、地址、电话）
3. 点击 **打开摄像头** 拍照，或点击 **添加照片** 上传已有照片
4. 点击 **注册** 完成人脸录入

### 考勤打卡

1. 启动客户端，程序自动连接服务端
2. 摄像头实时采集画面，检测到人脸后自动发送至服务端
3. 服务端识别成功后返回员工信息，客户端显示考勤结果

### 数据查询

1. 在服务端进入 **查询页面**
2. 选择查询 **员工信息** 或 **考勤记录**
3. 点击查询，结果以表格形式展示

---

## 🛠️ 技术要点

| 技术点 | 说明 |
|:---|:---|
| **TCP Socket 通信** | 基于 `QTcpServer` / `QTcpSocket` 实现客户端-服务端通信 |
| **多线程人脸识别** | `QFaceObject` 运行在独立 `QThread` 中，避免阻塞主线程 |
| **Haar 级联分类器** | 使用 OpenCV 的 `haarcascade_frontalface_alt2.xml` 进行人脸检测 |
| **SeetaFace 引擎** | 人脸注册 (`Register`) 和识别 (`Query`)，相似度阈值 0.7 |
| **JSON 数据交换** | 识别结果以 JSON 格式传输：`{employeeID, name, department, time}` |
| **断线重连机制** | 客户端每 5 秒尝试重连，连接成功后停止定时器 |

---

<div align="center">

### 🌟 如果这个项目对你有帮助，请点个 Star 支持一下！

<br/>

**Made with ❤️ by [LyjNova0529](https://github.com/LyjNova0529)**

</div>
