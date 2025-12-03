---
title: 使用 Rust 对植物大战僵尸进行修改
lang: zh
tags:
    - Rust
    - 内存
    - Hook
---

借助 Hook 技术实现植物生产大阳光和点击生成僵尸。

pvz 修改器一般使用 C/C++ 写的，得益于这两种语言和内存的直接交互，写起来很轻松。不过我这次想用 Rust 试试看。

<!-- more -->

## 关于本文

!!!attention

    本文内容涉及对 植物大战僵尸 游戏程序的逆向工程与修改
    而该行为显然违反 EULA 

    本文分享的全部内容全部源于本人个人学习、技术研究、以及对游戏底层机制的探索

    本文展示的所有代码旨在展示技术概念

    本文不鼓励或支持任何破坏公平竞争或侵犯他人权益的行为

    **不要** 将本文内容用于商业目的、制作或发布非法修改/破解版本、破坏他人游戏体验、或影响竞技公平性的行为

    阅读、学习或尝试使用本文所述技术产生的一切后果与法律责任，均由读者自行承担

## 准备工作

这次选择在启动时就带着我的 DLL 运行，相比 `CreateRemoteThread` 不用专门申请一块内存放我的代码，而且可以比程序初始化还早进行注入。

pvz 版本使用 v1.0.0.1051，这个版本在网上有许多逆向的信息，包括一份[很完整的函数表](https://func.dyj333.cn/)和里面[数据结构的偏移表](https://wiki.pvz1.com/doku.php?id=%E6%8A%80%E6%9C%AF:%E5%86%85%E5%AD%98%E5%9F%BA%E5%9D%80)。

### 创建项目

使用 `cargo` 创建这个项目，顺便配置一些设置

```cmd
cargo new pvz_mod --lib
```

### 配置项目信息

导出为 pvz 可以用的 DLL，在 `Cargo.toml` 加上 `lib` 字段，顺便配置一些之后会用到的库

```toml
[lib]
crate-type = ["cdylib"]

[dependencies]
# 简化错误处理
anyhow = "1.0.100"
# 这是一个我在 C++ 里很喜欢用的钩子库
# 本尊: https://github.com/TsudaKageyu/minhook
# rust wrapper: https://github.com/Jakobzs/minhook
minhook = "0.8.0"
# 和 Windows.h 交互使用宽字符
widestring = "1.2.1"
# 使用 Windows 函数
windows = { 
    version = "0.62.2", 
    features = [
        "Win32_Foundation",
        "Win32_System_SystemServices",
        "Win32_UI_WindowsAndMessaging"
    ] 
}
```

因为 pvz 是32位的，所以也得编译成32位的程序来使用。需要带上 `--target i686-pc-windows-msvc`

但我懒得每次都打这一长串，所以配置一下 `.cargo/config.toml`

```toml
[build]
target = "i686-pc-windows-msvc"
```

### 实现调用约定

为了让 DLL 可以主动下钩子，需要一个 DLL 的主函数来让系统知道加载的时候需要执行它

根据 Windows 的约定，我们需要一个导出为 `DllMain` 的函数

```Rust
use std::ffi::c_void;
use windows::{
    Win32::{
        Foundation::HINSTANCE, 
        System::SystemServices::{
            DLL_PROCESS_ATTACH, 
            DLL_PROCESS_DETACH, 
            DLL_THREAD_ATTACH, 
            DLL_THREAD_DETACH
        }
    }, 
    core::BOOL
};

// 告诉编译器不要改变命名
#[unsafe(no_mangle)]
#[allow(non_snake_case)]
pub extern "system" fn DllMain(
    // 自己的句柄
    hinstDLL: HINSTANCE, 
    // 这个函数被调用的原因
    fdwReason: u32, 
    // 一般用不着
    lpReserved: *mut c_void
) -> BOOL {
    match fdwReason {
        DLL_PROCESS_ATTACH => {
            // 之后将在这里编写 dll 被加载时进行的操作
        },
        DLL_PROCESS_DETACH => {

        },
        DLL_THREAD_ATTACH => {

        },
        DLL_THREAD_DETACH => {

        },

        _ => unreachable!()
    }

    BOOL::from(true)
}
```

## 相传螃蟹以前是下钩子的



