# patches/（当前为空）

2027-01-01：按"参考机 system.zip 能正常解密"的事实，把 fscrypt 相关补丁全部撤回，
让 TWRP 走原版 crypto/fscrypt 代码（`retrieveKey` → `exportWrappedStorageKey` →
`installKey`），HAL 顺序改由 `sw5100-recovery-launcher.sh` 串行负责。

撤回的补丁：
- 0001 keymaster 4.1 直连枚举（参考机用 @4.0 原生枚举）
- 0002 decrypt flow 改写
- 0003 hw-wrapped key 自定义取 blob（`retrieveKeyHwWrapped`）
- 0004 keymaster wait
- 0005 prepare vendor / hals（改挂 /mnt/vendor_src）
- 0006 诊断 errno（依赖 0003 的兜底分支）
- 0007 keymaster 4.0 dropuid 原生枚举

要恢复其中任何一条，必须先在真机上证明确有必要。
