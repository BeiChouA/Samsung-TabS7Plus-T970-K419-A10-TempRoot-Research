# Methodology & Safety Rules / 方法论与安全规则

## §5 防翻车规则（动手前必读）

> 这里**不记录历史踩坑**，只写「做什么之前必须检查什么 / 绝不能做什么」。每条都是违反过的代价。

### 5.1 通道与 slide（最致命）

1. **用错 slide 建通道 = 必崩**（`kernel_panic,fatal_exception`）。建通道前必须 `init_cred.usage==4` 复核。
2. **`kbig` 通道类型不匹配会静默返回伪造值** —— 比报错危险得多。任何"读到合理值"都要交叉验证（第二来源 / 已知常量）。
3. **判地址对错必须先把 link/runtime 对齐**：`运行时 VA = link + slide`；`.text` 的 VA 随 slide 平移。
4. **tracefs 取 slide 会彻底失效**，改用 `/proc/iomem` 的 `Kernel code` 行（`slide = pa_text - 0xA0080000`）；两条都要交叉。
5. **重启后必须重新点火 + 重取 slide**（概念性要求；具体例程未随本档案提供）。

### 5.2 写内核内存

6. **改用户 PTE 前，真打用的 VA 必须"从未被访问过"**（新 4KB 槽、PTE 槽为 0、直填完整 PTE）。否则 TLB 旧翻译会赢，得**假阴性**。
7. **不许盲探未声明的物理地址**（`0x9FF00000` / `0xAB000000` 等）。"读失败" ≠ "安全"；只准读 DT 声明过的 DRAM 保留区。
8. **写任何符号地址进内核结构前，先断言 `!= 0` 且在核内映射区**；读数失败就中止。（一次 `None` 写成 0 ⇒ NULL 调用 ⇒ 复位）
9. **写 `ro=1` 的页表页 = 立即硬复位**，连 noop 写原值也一样。
10. **`/proc/self/maps` 里 `per-cpu` 区写不进去**（kbig 报 OK 但不生效）。
11. **`bigread` 第三参是字节数不是字数**；单命令上限 **4096 B**。
12. **`mem_map` 不是 vmemmap 基址**；`PG_reserved` 是 **bit12**；`ro_bitmap` 覆盖范围**不是**整个内核镜像。

### 5.3 函数调用与结构体

13. **JOPP 魔数必须匹配**：`[func-4] == 0x00BE7BAD`，不匹配 ⇒ `deadc0de` 崩。
14. **伪 tasklet 的 `state` 必须预置 bit0=1**，否则必 BUG。
15. **同一结构体不能既当 `callback_head` 又当 tasklet** ⇒ 必崩。
16. **`task_work_add()` = 写 `task_works` + 置 `TIF_NOTIFY_RESUME(0x4)`**；少一半回调永远不跑。
17. **判"函数是否存在"必须用 ELF symtab**（`symbols.txt`，含 static），**不能用 kallsyms**（只有全局符号）。
18. **`__dma_update_pte` 实际用 4 个参数**（不是 2 个）；调它必须给对。
19. **触发信号不许用 `SIGUSR1`**（默认动作是杀进程），用会被忽略的信号或直接置标志。

### 5.4 编译与环境

20. **WSL 编译不可靠**（`CreateVm/ERROR_NO_SYSTEM_RESOURCES`）⇒ 用本地 **zig**：`zig cc -target aarch64-linux-musl -O2 -static`，产物实测可跑。
21. **`io.open(..., newline='\n')` 会把文件清成 0 字节** —— 改文件前先备份。
22. **`od` 不存在**；读块设备用 `dd | base64`。
23. **`/data/local/tmp` 下很多文件被 SELinux 拒读**（`ls` 一片 denied）；需要 root 读的走 `root_cmd`，不用 `adb shell`。
24. **`kptr_restrict = 4`（三星定制）**，且 **root 可写、shell 不可写**；写 0 后 kallsyms 出真地址，重启自动恢复 4。
25. **`/sys/kernel/slab/...`、`/proc/kallsyms` 的地址要 root 读**；`/sys/kernel/slab/*/objects` 给的是 total 不是 active，不能判单次分配。

### 5.5 设备与 I/O（红线相关）

26. **在活的 Android 上阻断 `/data` I/O 必然触发 100s 硬件看门狗复位**（`remount,ro` / 占满 tag 池都算）。撑时钟改用**只读原始块循环**（`dd if=/dev/block/sda31 of=/dev/null`，必须 root）。
27. **千万别把 `/data/local/tmp` 挂成 tmpfs**（代价 1 次重启）。
28. **别用 `--keep-busy` 猛写 `/data`**：硬复位留下脏元数据 → f2fs `PANIC_ON_BUG` 放大成 bootloop（踩过红线）。
29. **门铃前做最后一刻落点复核**：`target_pa` 线性别名前 16B 必须仍是 `0xAA`，否则拒绝点火。
30. **`/cache` 的 LBA 单位**：`sda31/start` 是 512B 扇区，CDB 要的是 **UFS 逻辑块**（本机 4KB）；运行时读 `logical_block_size` 换算，读不到就停。

### 5.6 判据本身要可靠

31. **"页面变了"会被"页被复用"骗**；`slabinfo objects` 会被 churn 骗。判据要先自证。
32. **日志判据看内容不看文件名**（`ignite_run_*.log` 可能是 miss）。
33. **pstore 只有两类**：`console-ramoops-0` **明文可读**（`adb exec-out cat`，shell 即可）/ `dmesg-ramoops-0` 才是 `.enc.z` 加密。每次实弹后 30 秒内抢现场。
34. **复位后先读 pstore 分清 oops vs hypervisor 静默复位**，再决定下一步。

---
