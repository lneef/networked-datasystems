# Setting up external memory (extmem) in DPDK

How to make a buffer that DPDK did not allocate usable for device I/O: register it with EAL, then
DMA-map it for the port's device.

## Conditions

- `buf` is page-aligned and `len` is a multiple of `pgsz`.
- The IOVA passed to the DMA map equals the VA, which holds only in IOVA-as-VA mode.
- Source: setup sequence supplied by the repository owner on 2026-11-20. It has not been compiled or
  run as part of this KB.

## Sequence

```c
#include <rte_memory.h>   /* rte_extmem_* */
#include <rte_dev.h>      /* rte_dev_dma_map */
#include <rte_ethdev.h>

/* buf: your page-aligned buffer, len: a multiple of pgsz */
struct rte_eth_dev_info info;
rte_eth_dev_info_get(port_id, &info);

if (rte_extmem_register(buf, len, NULL, 0, pgsz) != 0)   /* NULL table -> IOVA unknown */
    rte_exit(EXIT_FAILURE, "extmem_register: %s\n", rte_strerror(rte_errno));

/* In IOVA-as-VA mode the IOVA is simply the VA */
if (rte_dev_dma_map(info.device, buf, (uint64_t)(uintptr_t)buf, len) != 0)
    rte_exit(EXIT_FAILURE, "dev_dma_map: %s\n", rte_strerror(rte_errno));

/* ... use it, e.g. rte_pktmbuf_pool_create_extbuf() ... */

rte_dev_dma_unmap(info.device, buf, (uint64_t)(uintptr_t)buf, len);
rte_extmem_unregister(buf, len);
```

## Steps

1. `rte_extmem_register(buf, len, NULL, 0, pgsz)` registers the buffer with EAL. Passing a `NULL` IOVA
   table with zero pages leaves the IOVAs unknown to EAL.
2. `rte_dev_dma_map(info.device, buf, iova, len)` maps the buffer for the device behind `port_id`
   (taken from `rte_eth_dev_info_get`). In IOVA-as-VA mode `iova` is the buffer's VA.
3. Use the memory, e.g. as the backing store for `rte_pktmbuf_pool_create_extbuf()`.
4. Tear down in reverse: `rte_dev_dma_unmap`, then `rte_extmem_unregister`.
