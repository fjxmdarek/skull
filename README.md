# scull：Linux 字符设备驱动练习 / scull: A Linux Character Driver Exercise

## 中文

这是我学习 Linux 内核开发时写的第一个驱动：参照《Linux Device Drivers》（LDD3）第 3 章实现的 `scull`（Simple Character Utility for Loading Localities）字符设备驱动。目标平台是 SSD2351 开发板的内核。

驱动会注册 4 个设备 `/dev/scull0` ~ `/dev/scull3`（动态分配主设备号），每个设备把数据存放在内核内存中由 quantum / qset 组成的链表里，实现了 `open`、`release`、`read`、`write`、`llseek`，并用信号量做互斥。

### 文件说明

| 文件 | 内容 |
| --- | --- |
| `scull.h` | 设备结构体 `scull_dev`、`scull_qset` 及函数声明 |
| `scull_mod.c` | 全局参数与 `file_operations` 表 |
| `scull_dev_register.c` | 模块加载/卸载，设备号申请与 cdev 注册 |
| `scull_open_release.c` | `open` / `release` / `llseek` |
| `scull_read_write.c` | `read` / `write` 及 quantum 链表管理 |
| `scull_load.sh` | 加载模块并创建 `/dev/scull0-3` 设备节点 |
| `model.h` | 版本信息记录（未参与编译） |

### 编译与使用

```sh
# 修改 Makefile 中的 KDIR 指向你的内核源码目录
make
sudo ./scull_load.sh        # 或 make run
echo hello > /dev/scull0
cat /dev/scull0
sudo rmmod scull
```

> 已知问题：`scull.h` 中 `SCULL_QUANTUM` 为 0，`scull_qset` 也未初始化（为 0），读写时会出现除零错误。按 LDD3 的默认值应分别设为 4000 和 1000。

## English

This is the first driver I wrote while learning Linux kernel development: a `scull` (Simple Character Utility for Loading Localities) character driver based on Chapter 3 of *Linux Device Drivers* (LDD3). It targets the kernel of an SSD2351 board.

The module registers four devices, `/dev/scull0` to `/dev/scull3`, with a dynamically allocated major number. Each device keeps its data in kernel memory as a linked list of quantum sets. The driver implements `open`, `release`, `read`, `write` and `llseek`, and a semaphore provides mutual exclusion.

### Files

- `scull.h` – the `scull_dev` and `scull_qset` structures and function declarations
- `scull_mod.c` – global parameters and the `file_operations` table
- `scull_dev_register.c` – module init/exit, device-number allocation and cdev registration
- `scull_open_release.c` – `open`, `release` and `llseek`
- `scull_read_write.c` – `read`, `write` and quantum-list management
- `scull_load.sh` – loads the module and creates the `/dev/scull0-3` nodes
- `model.h` – version notes (not compiled)

### Build and use

Set `KDIR` in the `Makefile` to your kernel source tree, then run:

```sh
make
sudo ./scull_load.sh        # or: make run
echo hello > /dev/scull0
cat /dev/scull0
sudo rmmod scull
```

> Known issue: `SCULL_QUANTUM` in `scull.h` is 0 and `scull_qset` is left uninitialized (also 0), so reads and writes divide by zero. The LDD3 defaults are 4000 and 1000 respectively.
