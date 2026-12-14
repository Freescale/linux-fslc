# Merge of NXP `lf-6.18.54-2.2.0`

This merges NXP tag `lf-6.18.54-2.2.0` (commit `95410b04686f`) into
`update-6.18` (`dbd66ba8eda6f`). The branch was already on Linux 6.18.65, so the merge keeps
that kernel version while bringing in the NXP release changes. Git reported
52 conflict hunks in 34 files. Both parents contained many of the same fixes,
applied with different context or adapted to different versions of the code.
The resolutions favor retaining those fixes once, not applying a blanket
ours/theirs policy.

## Board and SoC drivers

| File | Resolution and reason |
| --- | --- |
| `arch/arm64/boot/dts/freescale/fsl-lx2162a-clearfog.dts` | Use NXP's `fsl-lx2162a.dtsi`. It includes the LX2160A rev2 base and then applies LX2162A-specific SerDes compatibles and topology. |
| `drivers/bus/fsl-mc/fsl-mc-bus.c` | Keep the firmware check after resuming MC and inside the mapped-register guard. The check reads the MC status register, so moving it out makes the optional-register case unsafe. |
| `drivers/dma/imx-sdma.c` | Keep the null check for the optional SPBA child around resource lookup and reference release. Preserve the branch's engine-start, firmware readiness and error-unwind fixes. |
| `drivers/pci/controller/dwc/pci-imx6.c` | The explicit conflict was a blank line, but both sides moved `enable_ext_refclk` and the auto-merge dropped it. Restore the member once for i.MX95 clock selection and retain the branch's null clock-ID check. |
| `drivers/pmdomain/imx/imx8m-blk-ctrl.c` | Keep the branch's ERR050531 clock sequencing around powering up the VC8000E domain and the shared power mutex. The NXP tag carries the same serialization fix with the lock placed differently; taking both guards would acquire the same mutex twice. Keep one guard per callback and one include. Do not mix the notifier-based workaround with the branch's explicit sequencing. |
| `drivers/pmdomain/imx/imx93-blk-ctrl.c` | Keep the branch's managed lifecycle as a unit: unregister the provider, disable runtime PM, unlink subdomains and then remove domains on unwind, with the regmap also managed. Both sides already have the shared PHY topology; mixing in the tag's manual cleanup would leave inconsistent or duplicate teardown. |
| `drivers/tee/optee/optee_private.h` | Keep kernel-doc field syntax and document the incoming `pin_cpu` member used to keep the i.MX9 ELE MU call/RPC loop on one CPU. |
| `drivers/watchdog/imx7ulp_wdt.c` | Keep the branch's `fsl,imx94x-wdt` match so device trees using that compatible still bind. |
| `sound/soc/fsl/fsl-asoc-card.c` | Keep the more precise PLL ratio documentation, covering both sample formats and codec limits. |

## Media and Ethernet

| File | Resolution and reason |
| --- | --- |
| `drivers/media/platform/nxp/imx8-isi/imx8-isi-core.c` | Use the shorter `dev_err_probe()` form: it returns the error it receives, so `ret` is unchanged on the path into PM cleanup. |
| `drivers/media/platform/nxp/imx8-isi/imx8-isi-crossbar.c` | Keep the branch's cleanup order: free the crossbar's per-input stream counters before cleaning up the subdevice, then clean up the media entity and backing arrays. |
| `drivers/media/platform/nxp/imx8-isi/imx8-isi-hw.c` | Both sides round up and cap the scale factor identically. Keep the branch's explanation and i.MX93 reference-manual citation. |
| `drivers/media/platform/nxp/imx8-isi/imx8-isi-m2m.c` | Keep the shared downscale clamp and drop the extra blank line. |
| `drivers/net/ethernet/freescale/dpaa2/dpaa2-eth.c` | Keep the device reference release when disconnecting a MAC. |
| `drivers/net/ethernet/freescale/dpaa2/dpaa2-switch.c` | Keep the explicit last-user check when leaving a bridge or bond, and keep the MAC device reference release. Both parents read the same frame descriptor field to find the ingress port; keep a single `flc` declaration and read. |
| `drivers/net/ethernet/freescale/enetc/enetc.c` | The disputed XDP and AF_XDP call sites differed only in wrapping and indentation; keep one call at each site. |

## Networking, storage and RPC

| File | Resolution and reason |
| --- | --- |
| `drivers/net/ovpn/peer.c` | Re-read the current bind under both locks and retain the null check before rehashing; the bind can change while the locks are dropped. Keep one explanation of the race. |
| `drivers/nvme/target/tcp.c` | Keep the branch's command-sequence-error completion status before uninitializing a valid request on a digest failure; do not uninitialize a request whose initialization failed. |
| `fs/ocfs2/inode.c` | Keep the branch's extent bounds and chain-list validation; the incoming chain checks are the same checks inserted at a different location. Run them only once. |
| `fs/smb/server/smbacl.c` | Retain the branch's owner-aware empty-DACL handling and OWNER RIGHTS ACE logic. Build the user SID once before the empty-DACL check. |
| `include/net/netfilter/nf_conntrack_expect.h` | Keep the `nf_ct_expect_related_pair()` declaration for the implementation and callers on the branch. |
| `net/ceph/auth_x.c` | Keep the bounds check against the actual plaintext length before reading the magic field. The tag's extra header-offset line uses an API and key variable not present in this tree; the current decrypt API returns plaintext at the buffer start. |
| `net/core/dev.c` | Keep the branch's existing flow-limit check outside the backlog lock and pass IRQ flags by value to the current unlock helper. Do not account the packet twice by applying both variants. |
| `net/sctp/socket.c` | Keep the transport-aware connection wait and revalidate the stream after that wait, which may have changed the negotiated stream state. |
| `net/sunrpc/auth_gss/gss_krb5_unseal.c` | Keep the token length check using `cksum_len` from the current Kerberos API rather than the older context field. |
| `net/sunrpc/svcsock.c` | Preserve the branch's kTLS record handling: distinguish ancillary data from EOF, validate complete two-byte alerts, and avoid draining application records carrying RPC data. |
| `net/sunrpc/xprtrdma/rpc_rdma.c` | Keep a single clear of each send-context backpointer after DMA unmapping, before dropping the request reference. The other hunks are whitespace only. |
| `net/sunrpc/xprtrdma/transport.c` | Whitespace only; keep the warning and reference-count reset in their original order. |

The remaining conflict hunks were whitespace only: `drivers/crypto/caam/caamalg.c`
(adjacent string literals), `drivers/i2c/busses/i2c-imx.c`,
`drivers/irqchip/irq-imx-gpcv2.c`, `drivers/net/amt.c`, `fs/afs/rxrpc.c`, and
`net/handshake/request.c`. Non-conflicting changes in those files were preserved.
The incoming `imx952-evk-ox03c10-csi1-2lanes.dtso` also had an extra blank line at
EOF, removed for `git diff --check`.

## Validation and follow-up

- The ARM64 configuration refreshed with `make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- olddefconfig`.
- The targeted ARM64 build passed for 33 objects covering the conflicted C files
  and the OP-TEE and conntrack headers. It also built the LX2162A Clearfog DTB and
  the i.MX952 CSI1 two-lane camera overlay.
- No unresolved index entries or staged whitespace errors remained.
- No full kernel build, boot, or hardware test was run. Prioritize a Clearfog
  SerDes/DPAA2 link test, concurrent i.MX8MP VPU encoder/decoder power cycling,
  i.MX93 DSI/CSI shared-PHY testing, and i.MX SDMA/UART RX on hardware.
