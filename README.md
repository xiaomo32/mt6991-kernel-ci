# MT6991 (一加 Ace 5 至尊版) 6.6.118 内核 CI —— 带 hybridswap 空指针守卫

把这一整个 `kernel-ci/` 目录推到你的 GitHub 仓库，在 Actions 里手动触发，就能得到
**可直接刷入的 Image / AnyKernel3 zip**，其中**已经内置了针对那次意外重启的修复**。

崩溃现场与完整分析见 `../手机重启原因-20260914.md`。

---

## 一、为什么修复要放进内核镜像里

那次重启的根因不在内核本体，而在**厂商模块** `oplus_bsp_hybridswap_zram`：

```c
/* vendor/oplus/kernel/mm/hybridswap_zram/hybridswap/hybridswap.c:2325 */
static void hybridswap_life_protect_ctrl_work(struct work_struct *work)
{
        struct hybridswap_stat *stat = hybridswap_get_stat_obj();   /* 可能是 NULL */
        if (tm.tm_hour > 2)
                atomic64_set(&stat->reclaimin_bytes_daily, 0);      /* NULL + 0x18 → Oops */
}
```

`hybridswap_global_setting_deinit()` 释放 `stat` 并置 NULL 时没有删掉那个 24 小时周期的
`lpc_timer`，于是定时器到期后 work 在 `stat == NULL` 下运行 → 内核 Oops → 看门狗重启。

这个模块在 `vendor_dlkm` 里，**内核镜像原本改不到它**。但你的内核配置里
`CONFIG_KPROBES=y` + `CONFIG_KALLSYMS_ALL=y`（已在设备上确认），所以可以在内核里放一个
kprobe 守卫，在**两个一天一次的冷路径**入口拦截：

| 被拦截函数 | stat == NULL 时的行为 |
|---|---|
| `hybridswap_life_protect_ctrl_work` | 直接把 pc 指回 LR，函数立即返回，绝不写 NULL+0x18 |
| `hybridswap_life_protect_ctrl_timer` | 直接返回，既不 `schedule_work` 也不再 `mod_timer`，悬挂定时器彻底停下 |

`stat` 正常时守卫完全不干预，行为与原生一致；被拦下的只有原本会 panic 的那一次。
等价于把补丁里的 `if (unlikely(!stat)) return;` 搬到了内核镜像里。

---

## 二、目录结构

```
kernel-ci/
├── .github/workflows/build-kernel.yml     # 完整构建流水线
├── kernel-patches/
│   └── 0001-hybridswap-lpc-null-guard.patch   # 新增 kernel/oplus_hybridswap_lpc_guard.c + kernel/Makefile 一行
└── vendor-patches/
    └── fix-hybridswap-null-deref.patch    # 治本方案：厂商模块源码补丁（需要能编 vendor_dlkm 时再用）
```

补丁已在官方 `kernel/Makefile` 上做过 `patch -p1 --dry-run` 验证，可干净应用。

## 三、工作流做什么

源码取 **OnePlus 官方仓库**（不是 cctv18 那个停在 6.6.89 的镜像）：

| 项目 | 值 |
|---|---|
| 仓库 | `OnePlusOSS/android_kernel_oneplus_mt6991` |
| 分支 | `oneplus/mt6991_b_16.0.0_oneplus_ace5_ultra`（Makefile = 6.6.118，与手机一致） |
| 工具链 | 官方 clang **r510928**（与手机 `/proc/version` 里的编译器一致） |

步骤：安装依赖与工具链 → 拉官方源码 → 打补丁（版本串 / 去 `-dirty` / 守卫）→ 可选内置 KernelSU
→ `make gki_defconfig all` → **校验守卫确实进了 vmlinux** → 可选注入 kpimg → 打包 AnyKernel3
→ 上传 Artifact（可选创建 Release）。

其中"校验"这一步会检查 `out/kernel/oplus_hybridswap_lpc_guard.o` 存在、且 `vmlinux` 里含
`hybridswap-lpc-guard` 字符串——守卫没进去就会直接失败，不会给你一个假的修复包。

## 四、用法

```sh
# 1) 把这个目录推到你的仓库
mkdir -p ~/my-kernel-ci && cp -r kernel-ci/* kernel-ci/.github ~/my-kernel-ci/
cd ~/my-kernel-ci && git init && git add -A && git commit -m "kernel ci with hybridswap guard"
git remote add origin git@github.com:<你的账号>/<你的仓库>.git && git push -u origin main

# 2) GitHub → Actions → "MT6991 6.6.118 内核构建" → Run workflow
#    guard_enable = true（默认）
#    ksu_type     = 按需（none / resukisu / ksunext / ksu）
#    kpm_enable   = 想用 KPatch-Next 就开
#    make_release = true 则直接出 Release 下载链接

# 3) 下载 AK3_*.zip，用你现有方式刷入（内核刷写器 / 恢复模式）
```

### 刷完怎么确认守卫生效

```sh
su -c 'dmesg | grep hybridswap-lpc-guard'
#  hybridswap-lpc-guard: hooked hybridswap_life_protect_ctrl_work
#  hybridswap-lpc-guard: hooked hybridswap_life_protect_ctrl_timer
#  hybridswap-lpc-guard: ready (work=1 timer=1)
```

出现这三行即生效。之后即使模块再次进入 `stat == NULL` 的状态，也只会静默跳过，不会重启。

## 五、需要你注意的地方（重要）

1. **我没有实际跑过这条流水线**。容器里跑不了完整内核编译，我验证到的是：YAML 可解析、
   所有 `run:` 片段通过 `bash -n`、补丁能干净应用到官方 `kernel/Makefile`、守卫代码的
   符号与配置依赖在设备上已确认存在。首次运行请盯日志。
2. **工具链用法**：工作流用下载的官方 clang 配 `LLVM=1`。若报
   `aarch64-linux-gnu-*` 找不到或工具缺失，可改回原 builder 的写法
   （`apt install llvm-18` 后把 `LLVM=1` 换成 `LLVM=-18 CC=clang LD=ld.lld HOSTCC=clang HOSTLD=ld.lld`，
   并补 `CROSS_COMPILE_ARM32=arm-linux-gnueabihf-`）。
3. **版本串必须保持一致**：脚本已强制 `CONFIG_LOCALVERSION="-android15-8-g29d86c5fc9dd-abogki428889875-4k"`
   且 `CONFIG_LOCALVERSION_AUTO=n`。改掉它可能影响 vendor 模块与 KMI 校验。
4. **AnyKernel3** 用的是 cctv18 的 fork（已适配欧加真机型）。你若用自己的刷写包，
   把 `Image` 替换进去即可，产物完全一样。
5. **守卫的开关**：依赖 `CONFIG_KPROBES=y`。若该配置被关，守卫会编译成只打一条警告的空实现，
   不会导致构建失败——同样地也就没有保护。
6. **只拦冷路径**：两个被 hook 的函数都是 24 小时一次，性能影响可忽略。
   `hybridswap_reach_life_protect()` 同样存在未判空的隐患但可能在热路径上，因此**故意没有 hook**；
   要彻底解决请用 `vendor-patches/fix-hybridswap-null-deref.patch` 重编该模块。
7. **刷机有风险**：先备份当前 `boot`/`vendor_boot`。守卫不会改变 `stat` 正常时的任何行为，
   但它确实改动了内核镜像，建议先保留一份原镜像以便回滚。

## 六、备选部署方式

| 方式 | 产物 | 说明 |
|---|---|---|
| 本流水线（推荐） | AnyKernel3 zip / Image | 走你现有刷机流程，一次到位 |
| `../kpm-hybridswap-fix/` | `.kpm` | 不刷机，运行时挂钩；需要内核已集成 kpimg |
| `vendor-patches/` | 厂商模块补丁 | 治本，但需要能构建 `vendor_dlkm`（`CONFIG_MODVERSIONS=y` 使得单独重编该模块需要兄弟模块的 CRC，较麻烦） |
