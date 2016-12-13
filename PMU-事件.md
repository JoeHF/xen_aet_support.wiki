&emsp;&emsp;有必要记录一下选择的以及可能有用的PMU事件及其描述
<table>
<tbody>
<tr><td><em>Event Mask Mnemonic</em></td><td><em>Event Num</em></td><td><em>Umask Value</em></td><td><em>Description</em></td></tr>
<tr><td>MEM_UOPS_RETIRED.ALL_LOADS</td><td>D0H</td><td>81H</td><td>All retired load uops</td></tr>
<tr><td>MEM_UOPS_RETIRED.ALL_LOADS</td><td>D0H</td><td>82H</td><td>All retired store uops</td></tr>
<tr><td>DTLB_STORE_MISSES.MISS_CAUSES_A_WALK</td><td>49H</td><td>01H</td><td>Miss in all TLB levels causes an page walk of any page size (4K/2M/4M/1G).</td></tr>
<tr><td>DTLB_STORE_MISSES.WALK_COMPLETED</td><td>49H</td><td>02H</td><td>Miss in all TLB levels causes a page walk that completes of any page size (4K/2M/4M/1G).</td></tr>
<tr><td>LONGEST_LAT_CACHE.MISS</td><td>2EH</td><td>41H</td><td>This event counts each cache miss condition for
references to the last level cache.</td></tr>
<tr><td>DTLB_LOAD_MISSES.ANY</td><td>08H</td><td>01H</td><td>Counts all load misses that cause a page walk.</td></tr>
<tr><td>DTLB_LOAD_MISSES.WALK_COMPLETED</td><td>08H</td><td>02H</td><td>Counts number of completed page walks due to load
miss in the STLB.</td></tr>
<tr><td>MEM_UOPS_RETIRED.STLB_MISS_LOADS</td><td>D0H</td><td>11H</td><td>Retired load uops that miss the STLB.</td></tr>
<tr><td>MEM_UOPS_RETIRED.STLB_MISS_STORES</td><td>D0H</td><td>12H</td><td>Retired store uops that miss the STLB.</td></tr>
<tr><td>TLB_FLUSH.DTLB_THREAD</td><td>BDH</td><td>01H</td><td>DTLB flush attempts of the thread-specific entries.</td></tr>
<tr><td>TLB_FLUSH.STLB_ANY</td><td>BDH</td><td>20H</td><td>Count number of STLB flush attempts.</td></tr>
<tr><td></td><td></td><td></td><td></td></tr>
</tbody>
</table>

&emsp;&emsp;验证了一下TLB_FLUSH.STLB_ANY读到的都是0，TLB_FLUSH.DTLB_THREAD这个数是符合预期的，我在每次置位之后均flush tlb，这个计数器多出来的值就是我置位的次数