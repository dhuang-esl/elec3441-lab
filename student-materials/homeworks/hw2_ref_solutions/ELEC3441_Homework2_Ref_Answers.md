# ELEC3441 Homework 2: Reference Answers

Instructor working draft. Handout revision 2026.2. Sections 1.5–1.7 correspond to handout A.5–A.7.

## 1.1.1 Resolving Branch Hazards: branch trace

I10 takes the branch if bit 1 of A[i]+B[i] is zero. I14 takes the branch if the decremented loop counter is nonzero. Read each row left to right for the order of branches. Y = taken.

| Iteration | Sum | I10 (beqz) | I14 (bnez) |
| ---: | ---: | :---: | :---: |
| 1 | 5 | Y | Y |
| 2 | 4 | Y | Y |
| 3 | 9 | Y | Y |
| 4 | 8 | Y | Y |
| 5 | 16 | Y | Y |
| 6 | 22 | N | Y |
| 7 | 19 | N | Y |
| 8 | 25 | Y | Y |
| 9 | 28 | Y | Y |
| 10 | 30 | N | N |

I10 is taken 7 times and I14 is taken 9 times: 16 of 20 dynamic branches are taken.


<!-- Omitted original A.1.2 on 2026-11-07; retained for reference.
## 1.1.2 Four branch delay slots (S1)

One valid schedule is shown below. All four slots execute on either branch outcome.

```asm
      addi a1, zero, 10
      addi a0, zero, 0
loop: lw   a2, 0(a3)
      lw   a4, 0(a5)
      add  a2, a2, a4
      srli a4, a2, 1
      andi a4, a4, 1
      beqz a4, skip
      addi a3, a3, 4       # slot 1: I5
      addi a5, a5, 4       # slot 2: I6
      addi a1, a1, -1      # slot 3: I13
      nop                  # slot 4: added
      add  a0, a0, a2
skip: bnez a1, loop
      nop                  # slot 1: original I12
      nop                  # slot 2: added
      nop                  # slot 3: added
      nop                  # slot 4: added
      add  a7, zero, a0
      addi a1, zero, 23
      add  a0, a0, a1
```

The pointer increments and counter decrement are needed on both paths and do not affect I10's condition. The conditional sum remains outside its slots.

Original instruction count: `2 + (12 × 10 − 7) + 3 = 118`.
Four added NOPs per iteration: `4 × 10 = 40`.
**Total: 118 + 40 + 11 = 169 cycles**, including pipeline fill/drain.

Other valid schedules may have different counts; count the submitted schedule. This is the handout's hypothetical delay-slot processor, not standard RISC-V execution in Ripes or Spike.
-->

## 1.1.2 Always predict not taken (S1)

The original code commits 2 + (12 × 10 − 7) + 3 = 118 instructions. Each taken branch is a misprediction: `7 + 9 = 16` flush events, each discarding four wrong-path instructions.

**Total: 118 + 16 × 4 + 11 = 193 cycles**, including pipeline fill/drain.


## 1.1.3 95%-accurate branch predictor (S2)

There are 20 dynamic branches. Expected mispredictions: `20 × 0.05 = 1`.

**Expected total: 118 + 1 × 4 + 11 = 133 cycles**, including pipeline fill/drain. This is an expected value, not a guarantee of exactly one misprediction per run.


## 1.1.4 Execution-time comparison

Execution time = cycles × clock period.

| Solution | Cycles | Clock period | Execution time |
| --- | ---: | ---: | ---: |
| S1: always predict not taken | 193 | 1.5 ns | 289.5 ns |
| S2: 95%-accurate predictor | 133 expected | 2 ns | 266 ns expected |

**S2 is faster for this program and these clock periods.**


## 1.2.1 Direct-mapped cache

Line size: `8 × 4 = 32 bytes`. Number of lines: `512 / 32 = 16`.
Address fields: **tag [31:9] (23 bits), index [8:5] (4 bits), L: word offset [4:2] (3 bits), b: byte offset [1:0] (2 bits)**. L selects one of 8 words; b selects one of 4 bytes within that word.

| Access | Address | Type | Tag | Index | L | b | Result |
| ---: | --- | :---: | --- | ---: | ---: | ---: | --- |
| 1 | 00000098 | R | 0 | 4 | 6 | 0 | Hit |
| 2 | 000001A8 | W | 0 | 13 | 2 | 0 | Compulsory miss |
| 3 | 00000288 | R | 1 | 4 | 2 | 0 | Compulsory miss |
| 4 | 000003B8 | R | 1 | 13 | 6 | 0 | Compulsory miss |
| 5 | 00000480 | R | 2 | 4 | 0 | 0 | Compulsory miss |
| 6 | 00000284 | R | 1 | 4 | 1 | 0 | Conflict miss (evicted by access5) |
| 7 | 000003A0 | R | 1 | 13 | 0 | 0 | Hit |
| 8 | 000001A4 | W | 0 | 13 | 1 | 0 | Conflict miss (evicted by access4) |
| 9 | 00000290 | W | 1 | 4 | 4 | 0 | Hit |
| 10 | 00000088 | R | 0 | 4 | 2 | 0 | Conflict miss (evicted by access3) |

Line4 is valid and its tag matches. L=6 selects word6 and b=0 indicates its first byte, so the read returns `0xBEEF0006`. The line remains dirty; a read hit does not write it back.

Access2: line13 is invalid. Write allocate fetches block `0x000001A0–0x000001BF`; then word2 is set to `0x11111111`. Line13 becomes valid and dirty with tag `0x0`; all other words are `0x0EEE3441`. Write back leaves main memory unchanged until eviction; no eviction is needed here.

Access3: line4 has tag `0x0`, which differs from `0x1`. Write the dirty old block `0x00000080–0x0000009F` back to memory, then load `0x00000280–0x0000029F`. Line4 becomes valid and clean with tag `0x1`; all eight words contain `0x0EEE3441`, including the returned word2. This is a compulsory miss because it is the first access to the new block, even though it evicts a block at the same index.

Access4: line13 has tag `0x0`, which differs from `0x1`. Write its dirty block `0x000001A0–0x000001BF` back to memory, preserving the write of `0x11111111` at `0x000001A8`. Load `0x000003A0–0x000003BF`; line13 becomes valid and clean with tag `0x1`. All eight words contain `0x0EEE3441`; word6 is returned. First access to this block: compulsory miss.

Access5: line4 has tag `0x1`, which differs from `0x2`. Its current block is clean, so replace it without writeback. Load `0x00000480–0x0000049F`; line4 becomes valid and clean with tag `0x2`. All eight words contain `0x0EEE3441`; word0 is returned. First access to this block: compulsory miss.

Access6: block `0x00000280` was loaded by access3 but evicted by access5. Line4 now has tag `0x2`, so this is a conflict miss; an equally sized fully associative cache would still hold the requested block. Replace the clean line without writeback, reload `0x00000280–0x0000029F`, and return word1 (`0x0EEE3441`). Line4 has tag `0x1`, valid=1, dirty=0.

Access7: line13 still holds block `0x000003A0` loaded by access4; its valid tag matches. Read word0 (`0x0EEE3441`). No replacement or writeback; line13 remains valid and clean.

Access8: block `0x000001A0` was loaded at access2 and evicted at access4. Replace clean line13 and reload the block from memory (write allocate), then store `0x22222222` in word1. Word2 retains `0x11111111`, written back at access4; other words are `0x0EEE3441`. Line13 now has tag `0x0`, valid=1, dirty=1. This is a conflict miss; an equally sized fully associative cache with write allocate would retain the block.

Access9: line4 still holds block `0x00000280` reloaded at access6, so this write hits. Store `0x33333333` in word4 and set dirty=1; tag `0x1` and valid=1 are unchanged. Other words remain `0x0EEE3441`. Under write back, main memory is unchanged at this access.

Access10: write dirty line4 back, preserving `0x33333333` at `0x00000290`, then reload the initial block `0x00000080`. This is a conflict miss caused by access3's eviction. Read word2: `0xBEEF0002`, preserved by access3's writeback. Line4 becomes clean.

**Totals: 3 hits, 7 misses (4 compulsory, 3 conflict); hit rate 30%.**

Final valid lines (all other lines remain invalid):

| Index | Tag | Valid | Dirty | Block start |
| ---: | --- | ---: | ---: | --- |
| 4 | 0 | 1 | 0 | 00000080 |
| 13 | 0 | 1 | 1 | 000001A0 |

| Word (L) | Line4 data | Line13 data |
| ---: | --- | --- |
| 0 | 0EEE3441 | 0EEE3441 |
| 1 | BEEF0001 | 22222222 |
| 2 | BEEF0002 | 11111111 |
| 3 | BEEF0003 | 0EEE3441 |
| 4 | 0EEE3441 | 0EEE3441 |
| 5 | 0EEE3441 | 0EEE3441 |
| 6 | BEEF0006 | 0EEE3441 |
| 7 | BEEF0007 | 0EEE3441 |


## 1.2.2 Two-way set associative cache

Reset to the specified initial state: only block `0x00000080` is resident, with the original data and dirty=1. Do not carry over the final state from 1.2.1.

There are `512 / 32 = 16` lines arranged as **8 sets × 2 ways**. Address fields: **tag [31:8] (24 bits), set index [7:5] (3 bits), L [4:2] (3 bits), b [1:0] (2 bits)**. A hit requires a valid matching tag in either way. Use an invalid way first; otherwise evict the least recently used way. Reads and writes update recency. Policy: write back, write allocate.

| Access | Address | Type | Tag | Set | L | b | Result |
| ---: | --- | :---: | --- | ---: | ---: | ---: | --- |
| 1 | 00000098 | R | 0 | 4 | 6 | 0 | Hit |
| 2 | 000001A8 | W | 1 | 5 | 2 | 0 | Compulsory miss |
| 3 | 00000288 | R | 2 | 4 | 2 | 0 | Compulsory miss |
| 4 | 000003B8 | R | 3 | 5 | 6 | 0 | Compulsory miss |
| 5 | 00000480 | R | 4 | 4 | 0 | 0 | Compulsory miss |
| 6 | 00000284 | R | 2 | 4 | 1 | 0 | Hit |
| 7 | 000003A0 | R | 3 | 5 | 0 | 0 | Hit |
| 8 | 000001A4 | W | 1 | 5 | 1 | 0 | Hit |
| 9 | 00000290 | W | 2 | 4 | 4 | 0 | Hit |
| 10 | 00000088 | R | 0 | 4 | 2 | 0 | Conflict miss (evicted by access5) |

Access1: the initial block occupies one way of set4; the other way is invalid. Read word6 (`0xBEEF0006`); the resident line remains dirty and is most recently used.

Access2: both ways of set5 are invalid. Allocate block `0x000001A0` in an empty way and write `0x11111111` to word2. Its tag is `0x1`, valid=1, dirty=1; all other words contain `0x0EEE3441`. No eviction or writeback occurs. The other way remains invalid.

Access3: set4 contains block `0x00000080` and one invalid way. Load `0x00000280` into the empty way and return word2 (`0x0EEE3441`). No eviction or writeback: the initial block remains dirty. The new line is valid and clean. Set4 recency, LRU to MRU: `00000080`, `00000280`.

Access4: set5 contains dirty block `0x000001A0` and one invalid way. Load `0x000003A0` into the empty way and return word6 (`0x0EEE3441`). No eviction or writeback. The new line is valid and clean. Set5 recency, LRU to MRU: `000001A0`, `000003A0`.

Access5: set4 is full. Its LRU block is `0x00000080` (last used at access1), while `0x00000280` was used at access3. Write the dirty LRU block back and replace it with clean block `0x00000480`. Return word0 (`0x0EEE3441`). First access to this block: compulsory miss. Set4 recency, LRU to MRU: `00000280`, `00000480`.

Access6: block `0x00000280` remains in set4, so read word1 (`0x0EEE3441`) on a hit. No eviction or writeback; both lines remain clean. Set4 recency, LRU to MRU: `00000480`, `00000280`.

Access7: block `0x000003A0` remains in set5, so read word0 (`0x0EEE3441`) on a hit. No eviction or writeback. Set5 recency remains LRU to MRU: `000001A0` (dirty), `000003A0` (clean).

Access8: block `0x000001A0` remains in set5, so the write hits. Set word1 to `0x22222222`; word2 retains `0x11111111` from access2. The line remains dirty; main memory is unchanged. Set5 recency, LRU to MRU: `000003A0`, `000001A0`.

Access9: block `0x00000280` remains in set4, so the write hits. Set word4 to `0x33333333` and mark the line dirty; other words remain `0x0EEE3441`. Main memory is unchanged. Set4 recency remains LRU to MRU: `00000480` (clean), `00000280` (dirty).

Access10: the initial block was evicted at access5, so this is a conflict miss. Evict set4's clean LRU block `0x00000480` without writeback; retain the dirty MRU block `0x00000280`. Reload `0x00000080` and return word2 (`0xBEEF0002`), preserved by access5's writeback.

**Totals: 5 hits, 5 misses (4 compulsory, 1 conflict); hit rate 50%.**

Final valid lines (way labels follow the walkthrough; other lines are invalid):

| Set | Way | Tag | Valid | Dirty | Block start | Recency |
| ---: | ---: | --- | ---: | ---: | --- | --- |
| 4 | 0 | 0 | 1 | 0 | 00000080 | MRU |
| 4 | 1 | 2 | 1 | 1 | 00000280 | LRU |
| 5 | 0 | 1 | 1 | 1 | 000001A0 | MRU |
| 5 | 1 | 3 | 1 | 0 | 000003A0 | LRU |

| Word (L) | 00000080 block | 00000280 block | 000001A0 block | 000003A0 block |
| ---: | --- | --- | --- | --- |
| 0 | 0EEE3441 | 0EEE3441 | 0EEE3441 | 0EEE3441 |
| 1 | BEEF0001 | 0EEE3441 | 22222222 | 0EEE3441 |
| 2 | BEEF0002 | 0EEE3441 | 11111111 | 0EEE3441 |
| 3 | BEEF0003 | 0EEE3441 | 0EEE3441 | 0EEE3441 |
| 4 | 0EEE3441 | 33333333 | 0EEE3441 | 0EEE3441 |
| 5 | 0EEE3441 | 0EEE3441 | 0EEE3441 | 0EEE3441 |
| 6 | BEEF0006 | 0EEE3441 | 0EEE3441 | 0EEE3441 |
| 7 | BEEF0007 | 0EEE3441 | 0EEE3441 | 0EEE3441 |


## 1.2.3 Fully associative, write through, no write allocate

Address fields: **tag [31:5] (27 bits), L [4:2] (3 bits), b [1:0] (2 bits)**; no set-index bits. There are 16 lines in one set.

Start with the original block `0x00000080` and displayed data. First write its dirty data back and mark it clean, excluding this initialization from the trace. Read misses allocate; write misses update memory only; write hits update both cache and memory.

| Access | Address | Type | Tag | L | b | Result |
| ---: | --- | :---: | --- | ---: | ---: | --- |
| 1 | 00000098 | R | 4 | 6 | 0 | Hit |
| 2 | 000001A8 | W | D | 2 | 0 | Compulsory miss |
| 3 | 00000288 | R | 14 | 2 | 0 | Compulsory miss |
| 4 | 000003B8 | R | 1D | 6 | 0 | Compulsory miss |
| 5 | 00000480 | R | 24 | 0 | 0 | Compulsory miss |
| 6 | 00000284 | R | 14 | 1 | 0 | Hit |
| 7 | 000003A0 | R | 1D | 0 | 0 | Hit |
| 8 | 000001A4 | W | D | 1 | 0 | Write-policy miss (no write allocate) |
| 9 | 00000290 | W | 14 | 4 | 0 | Hit |
| 10 | 00000088 | R | 4 | 2 | 0 | Hit |

**Totals: 5 hits, 5 misses (4 compulsory, 1 due to no write allocate); hit rate 50%.** Access8 misses because access2 did not allocate block `0x000001A0`. It is neither a conflict nor a capacity miss: this fully associative cache still has free lines.

Access2 writes `0x11111111` to memory at `0x000001A8`; access8 writes `0x22222222` at `0x000001A4`. Neither loads a line. Access9 writes `0x33333333` to both cache and memory at `0x00000290`. Reads1/10 return `0xBEEF0006`/`0xBEEF0002`; all other reads return `0x0EEE3441`.

Final cache (physical line placement is arbitrary; remaining 12 lines are invalid):

| Block start | Tag | Valid | Dirty |
| --- | --- | ---: | ---: |
| 00000080 | 4 | 1 | 0 |
| 00000280 | 14 | 1 | 0 |
| 000003A0 | 1D | 1 | 0 |
| 00000480 | 24 | 1 | 0 |

| Word (L) | 00000080 block | 00000280 block | 000003A0 block | 00000480 block |
| ---: | --- | --- | --- | --- |
| 0 | 0EEE3441 | 0EEE3441 | 0EEE3441 | 0EEE3441 |
| 1 | BEEF0001 | 0EEE3441 | 0EEE3441 | 0EEE3441 |
| 2 | BEEF0002 | 0EEE3441 | 0EEE3441 | 0EEE3441 |
| 3 | BEEF0003 | 0EEE3441 | 0EEE3441 | 0EEE3441 |
| 4 | 0EEE3441 | 33333333 | 0EEE3441 | 0EEE3441 |
| 5 | 0EEE3441 | 0EEE3441 | 0EEE3441 | 0EEE3441 |
| 6 | BEEF0006 | 0EEE3441 | 0EEE3441 | 0EEE3441 |
| 7 | BEEF0007 | 0EEE3441 | 0EEE3441 | 0EEE3441 |

No block is evicted during the trace. Final LRU to MRU: `00000480`, `000003A0`, `00000280`, `00000080`.


<!-- Omitted original A.2.4 on 2026-11-07; retained for reference.
## 1.2.4 Minimize misses × capacity

| Parameter | Choice |
| --- | --- |
| Capacity | 4 bytes |
| Line size | 1 word (4 bytes) |
| Associativity | Direct mapped (one line) |
| Write policy | Write through, no write allocate |

Starting empty, all 10 accesses target different words, so all miss: **Nmiss × C = 10 × 4 = 40 miss·bytes**.

Optimality: for C=8 bytes, line size is at most 8 bytes and all 10 accesses address distinct 8-byte blocks, giving 10 misses and score 80. For any allowed C≥16 bytes, the trace touches at least 3 distinct blocks even with the largest feasible line (512 bytes), so Nmiss≥3 and Nmiss×C≥48>40. Thus 4 bytes is globally optimal for the stated product objective, irrespective of replacement policy.

This objective minimizes the product, not miss count alone; the winning cache has a 100% miss rate.
-->

## 1.3 Simple Pipeline

a2 and a3 are the base addresses of output arrays C and D; s2 and s3 are their advancing store pointers.

Pipeline: `IF1 → IF2 → ID → EX → MA1 → MA2 → WB`. Only the current EX ALU result can forward to ID; otherwise operands wait until WB, which can be read by ID in the same cycle.

### 1.3.1 Final register values

Each iteration stores 117 to C[i] and 83 to D[i] for i=0,…,99, and adds these values to a0/a1. The accumulators start at the supplied pointer values, not zero. Four final doublings multiply each by 16.

- **a0 = 16 × (0x00A00000 + 100 × 117) = 167959360 = 0x0A02DB40.**
- **a1 = 16 × (0x00A10000 + 100 × 83) = 168953536 = 0x0A1206C0.**

### 1.3.2 Instructions executed to completion

**5 + 14 × 100 + 8 = 1413 instructions.** Squashed speculative instructions do not commit and are excluded.

### 1.3.3 Data hazards causing stalls

| Producer → consumer | Register | Stall cycles per iteration |
| --- | --- | ---: |
| Both `lw` instructions → `add t3,t1,t2` | t1, t2 | 3 combined |
| `add t3,t1,t2` → `sw t3,0(s2)` | t3 | 2 |
| `sub t3,t1,t2` → `sw t3,0(s3)` | t3 | 2 |

The loads must reach WB; their waits overlap, and the later load determines the 3-cycle stall. Each store has one instruction between it and its producer, so the producer has already left EX when the store reaches ID. With no forwarding from MA1/MA2, it waits 2 cycles until WB. Total: **7 stalls per iteration, 700 overall**.

Adjacent ALU consumers, including each accumulator update, the counter-to-branch dependency and the final doublings, use EX-to-ID forwarding. Remaining dependencies are already satisfied when read.

### 1.3.4 Average CPI

The branch is taken 99 times. Resolving in EX flushes 3 younger instructions in ID/IF2/IF1, costing 3 cycles each. Seven pipeline stages add 6 fill/drain cycles.

**Cycles = 1413 + 700 + 99 × 3 + 6 = 2416.**

**CPI = 2416 / 1413 ≈ 1.710.**


## 1.4 Streaming Cache Performance

### 1.4.1 Cache hit/miss sequence

Each iteration reads x[i], reads y[i], then writes y[i]. Each 32-byte line holds 8 elements. The 1-MiB two-way cache has 16384 sets; corresponding x/y blocks map to the same set with different tags and occupy its two ways.

For each group of 8 iterations:

- First iteration: **RM RM WH**.
- Next 7 iterations: **RH RH WH** each.

Repeat this 8-iteration pattern **1024/8 = 128 times**. Totals: 256 read misses, 1792 read hits, 1024 write hits, 0 write misses. The preceding read loads each y block, so every store hits despite no write allocate.


### 1.4.2 Miss rate and AMAT

Total accesses: `3 × 1024 = 3072`; misses: `2 × 128 = 256`.

**Miss rate = 256 / 3072 = 1/12 ≈ 8.33%.**

**AMAT = hit time + miss rate × miss penalty = 1 + (1/12) × 300 = 26 cycles/access.**

The 300-cycle miss penalty is additional to the 1-cycle hit time. The supplied write-buffer assumption hides the main-memory write latency from the CPU.


### 1.4.3 Nonpipelined runtime

Per iteration: 3 memory accesses averaging 26 cycles each, 2 multiplies at 4 cycles each, and 5 one-cycle instructions (one add, three addi, one bne).

**T = N × (3 × 26 + 2 × 4 + 5) = 91N cycles.**

For N=1024: **T=93184 cycles**. No pipeline fill/drain or speculative-branch penalty applies to this nonpipelined model.

The 91N expression assumes complete groups of 8 iterations, as here. For positive N with a partial final group and the same access pattern, the exact expression is `16N + 600 ceil(N/8)` cycles.


<!-- Omitted original A.4.4 on 2026-11-07; retained for reference.
### 1.4.4 Larger arrays: N=2^23

Each array occupies 32 MiB, exceeding the 1 MiB cache. The access pattern remains **[RM RM WH, (RH RH WH) ×7]**, repeated 2^20 times. Corresponding x/y lines coexist in the two ways; each pair serves 8 consecutive iterations before the streams advance.

**Miss rate = (2 × 2^20)/(3 × 2^23) = 1/12 ≈ 8.33%, unchanged.** There are 2097152 read misses and no write misses. Older lines are evicted, but any later reuse is too distant to yield a hit.

With the supplied bases, the 32 MiB arrays overlap by 16 MiB: x[2^22+j] aliases y[j]. Those blocks have already been evicted before their later x access, so the hit/miss pattern remains as above. The arrays are not disjoint at this N.
-->

### 1.4.4 Write back, write allocate (N=1024)

Stores update the cached y line and mark it dirty. Memory is updated when that line is evicted. Every store in this loop still hits because its preceding load brings in the y line.

| Miss handling | With an available write-back buffer | Without a write-back buffer |
| --- | --- | --- |
| Read miss, clean/invalid victim | Fetch requested line | Fetch requested line |
| Read miss, dirty victim | Queue dirty line; fetch requested line, subject to memory contention | Write dirty line back, then fetch requested line |
| Write miss (hypothetical here) | Allocate/fetch line, then update it; queue any dirty victim | Write back any dirty victim, then allocate/fetch and update line |

A write buffer can hide dirty-victim writeback latency if bandwidth and scheduling allow. It does not eliminate the required line fill on a write-allocate miss; a zero miss penalty cannot be inferred.

**Original N=1024:** the two arrays occupy 8 KiB and fit without eviction. There are 256 read misses, no write misses, and no dirty evictions. Read miss penalty remains 300 cycles; memory hits remain 1 cycle. Thus **AMAT=26 cycles and runtime=91N=93184 cycles**, with or without a write-back buffer, excluding any later forced cache flush. The 128 y lines remain dirty. Compared with the original buffered write-through case, in-loop memory writes are eliminated, but modeled CPU runtime is unchanged.

<!-- Large-array write-back extension omitted on 2026-11-07.
**Large N=2^23:** the hit/miss pattern remains unchanged, but dirty y lines are evicted. Without a buffer, their writeback adds blocking time to the affected read misses; with a buffer, this cost may overlap but memory contention can remain. Exact extra cycles require dirty-line writeback latency and bandwidth assumptions not supplied. Under the given LRU trace there are 1032192 dirty evictions; 16384 dirty lines remain at loop end, excluding a final flush.
-->

## 1.5 Page Table Size

### 1.5.1 Maximum memory used

Code: 2^21 bytes; stack: 2^16 bytes; heap: 2^29 bytes.

**Total = 539033600 bytes = 514.0625 MiB**, excluding page tables and OS overhead.

### 1.5.2 Maximum pages per segment

| Segment | Pages for page size 2^p | With p=12 |
| --- | --- | ---: |
| Code | ceil(2^21 / 2^p) | 512 |
| Stack | ceil(2^16 / 2^p) | 16 |
| Heap | ceil(2^29 / 2^p) | 131072 |

**Total at p=12: 131600 pages.**

### 1.5.3 Linear page-table size

PPN width = 33−12 = 21 bits; PTE size = ceil((21+3)/8) = 3 bytes.

**2^(64−12) × 3 = 12 PiB per process**, infeasible in 8 GiB.

### 1.5.4 Entries per second-level table

8192 = 2^13 first-level entries leave 64−13−p second-level index bits.

**2^(51−p) PTEs per table; 2^39 with p=12.**

### 1.5.5 Total table storage

Code and stack use first-level index 0; heap uses 0x1A00. Two complete second-level tables are needed.

**3 × (8192 + 2 × 2^39) = 3 TiB + 24 KiB**, infeasible in 8 GiB.

### 1.5.6 Lower 25% of each segment

The same two second-level tables are needed, so storage remains **3 TiB + 24 KiB**. Only 32900 leaf entries are valid, but both arrays are allocated in full.

### 1.5.7 Optimal split at the fixed segment locations

**27 first-level bits, 25 second-level bits, 12 offset bits.** The segments now occupy three distinct first-level indices.

**Total = 3 × (2^27 + 3 × 2^25) = 672 MiB.**

For q≤16, one leaf alone is at least 192 GiB; for 17≤q≤25, the three leaves total at least 1152 MiB. For q≥28, the root alone is at least 768 MiB. Of the remaining q=26 and q=27, totals are 768 and 672 MiB, respectively.

### 1.5.8 Relocate segments and optimize

Place all segments within one aligned 256 GiB region. One valid layout, preserving full segment sizes, is:

| Segment | Start | End (inclusive) |
| --- | --- | --- |
| Code | 0x0000000100000000 | 0x00000001001FFFFF |
| Stack | 0x0000000100200000 | 0x000000010020FFFF |
| Heap | 0x0000000100210000 | 0x000000012020FFFF |

**26 first-level bits, 26 second-level bits, 12 offset bits; one second-level table.**

**Total = 3 × (2^26 + 2^26) = 384 MiB.** At least one leaf is necessary; the lower bound 3 × [2^q + 2^(52−q)] is minimized at q=26 and attained here.

## 1.6 TLB Trace

### 1.6.1 TLB reach

**TLB reach = number of entries × page size = 4 × 4 KiB = 16 KiB.**



### 1.6.2 TLB and page-table trace

Initial LRU-to-MRU order: A, 2, F, 8. Update recency on every access.

| Address | VPN | TLB | Page-table lookup | Page fault? | Evicted TLB VPN |
| --- | --- | --- | --- | --- | --- |
| 0x2468 | 2 | Hit | Not needed | No | None |
| 0x246C | 2 | Hit | Not needed | No | None |
| 0x3070 | 3 | Miss | Resident (hit) | No | A |
| 0xA500 | A | Miss | Resident (hit) | No | F |
| 0x2470 | 2 | Hit | Not needed | No | None |
| 0x5CCC | 5 | Miss | Resident (hit) | No | 8 |
| 0xC000 | C | Miss | On disk (miss) | Yes | 3 |
| 0x8004 | 8 | Miss | Resident (hit) | No | A |
| 0x5CD0 | 5 | Hit | Not needed | No | None |

**Totals: 4 TLB hits, 5 TLB misses, 1 page fault.** On the fault, VPN C loads from disk2 into PPN 0xD10+2 = 0xD12.

Final TLB:

| Index | VPN | PPN | Recency (1 = newest) |
| --- | --- | --- | ---: |
| 3 | 0x5 | 0x22E | 1 |
| 2 | 0x2 | 0xB07 | 4 |
| 1 | 0xC | 0xD12 | 3 |
| 0 | 0x8 | 0x992 | 2 |

Final page table: only VPN C changes, from disk2 to 0xD12; all other entries remain unchanged. Evicting a TLB entry does not evict its data page from physical memory.


### 1.6.3 Larger page sizes

**Advantages:** Greater TLB reach for the same number of entries, potentially fewer TLB misses; fewer PTEs needed to map the same contiguous amount of memory.

**Disadvantages:** More internal fragmentation (unused space within allocated pages); when whole pages are fetched from disk, each page fault transfers more data, potentially increasing fault latency and wasting bandwidth.


### 1.6.4 Eight-entry direct-mapped versus four-entry fully associative TLB

The larger direct-mapped TLB doubles reach (16 to 32 KiB) and simplifies lookup, but introduces conflict misses. Performance depends on the access pattern.

Assume equal hit/miss timing, resident pages, index = VPN mod 8, and LRU for the fully associative TLB. After warm-up:

- Repeating VPNs 0,1,2,3,4: direct-mapped always hits; fully associative always misses.
- Repeating VPNs 0,8: direct-mapped always misses; fully associative always hits.


## 1.7 TLB and Cache

### 1.7.1 Address fields

Page size = 4 KiB = 2^12 bytes.

| Field | Bits |
| --- | ---: |
| Virtual page number | 32−12 = 20 |
| Physical page number | 35−12 = 23 |
| Page offset | 12 |


### 1.7.2 TLB reach

**TLB reach = E × 4 KiB = 4096E bytes.**


### 1.7.3 TLB miss and refill time

**0.5 ns (TLB lookup) + 400 ns (uncached PTE read) = 400.5 ns**, assuming no page fault and ignoring insertion time. The additional penalty after detecting the miss is 400 ns.


### 1.7.4 AMAT with an always-hit data cache

Overall page-fault probability = 0.03 × 0.01 = 0.0003.

**AMAT = 0.5 + 0.5 + 0.03 × 400 + 0.0003 × 10000 = 16 ns = 1.6 × 10^−8 s.**


### 1.7.5 AMAT including data-cache misses

Translation finishes before the cache access, so the penalties add:

**AMAT = 16 + 0.05 × 400 = 36 ns = 3.6 × 10^−8 s.**

## 2. Practical Project

### Reproducible benchmark output

Use direct terminal execution consistently, with the same binary and inputs for each cache comparison. The supplied kmean example uses:

```bash
spike --ic=128:2:64 pk kmean
```

Expected terminal output: 625451526 I-cache accesses and 507 misses, with verification passed. Redirecting to a file or pipe can change counts even with the same binary and tools (625446112 accesses/508 misses in the checked example). Use raw counters rather than rounded displayed percentages.


### Kmean: required cache configurations

Without L2: `--ic=128:1:32 --dc=256:1:32`. With L2: add `--l2=1024:2:128`. Both direct-terminal runs pass verification.

| Cache | Read accesses | Write accesses | Read misses | Write misses | Miss rate |
| --- | ---: | ---: | ---: | ---: | ---: |
| L1 I (both runs) | 625451526 | 0 | 6103 | 0 | 0.000975775% |
| L1 D (both runs) | 9868418 | 2084631 | 207142 | 20424 | 1.903832236% |
| L2 (with L2 only) | 233669 | 24017 | 3685 | 364 | 1.571292193% |

Miss rate includes reads and writes. The L2 rate is local: `4049 / 257686`; L2 accesses include L1 misses and D-cache writebacks. D-cache writebacks: 24017 in each run; L2 writebacks: 1583.

The 32-byte L1 lines contain 8 words. From the 8-word timing table, direct-mapped 4 KiB I-cache hit time is 0.24 ns and direct-mapped 8 KiB D-cache hit time is 0.28 ns. Non-memory stages require 0.60 ns.

**Clock period CT = max(0.24, 0.28, 0.60) = 0.60 ns**, for both configurations.


### Kmean: CPI without L2

Each 32-byte line contains 8 words. Filling the whole line costs `MP = 100 + (8−1) × 5 = 135 ns`, or `ceil(135/0.60) = 225 cycles`.

Combined L1 misses: `6103 + 207142 + 20424 = 233669`; instruction count: 625451526.

**CPI = 1.2 + (233669 / 625451526) × 225 ≈ 1.284060 ≈ 1.284.**

This is the handout's analytical CPI model; dirty-eviction latency is excluded.


### Kmean: L2 AMAT

Local L2 miss rate: `(3685 + 364) / (233669 + 24017) = 4049 / 257686`.

The 128-byte line contains 32 words, so the full-line DRAM penalty is `100 + 31 × 5 = 255 ns`.

**AMAT_L2 = 10 + (4049 / 257686) × 255 ≈ 14.006795 ns ≈ 14.007 ns.**

This is the average time after an L1 access reaches L2; it excludes the L1 access time.


### Kmean: CPI with L2

Convert the L2 AMAT to CPU cycles using the handout's ceiling rule: `ceil(14.006795 / 0.60) = 24 cycles`.

**CPI = 1.2 + (233669 / 625451526) × 24 ≈ 1.208966 ≈ 1.209.**

Use the combined L1 miss count here, because each L1 miss incurs the average L2 service time. The L2 miss rate is already included in AMAT_L2.


### Kmean: does L2 improve performance?

Yes. Instruction count and clock period are unchanged, so **speedup = CPI_without / CPI_with ≈ 1.062114 ≈ 1.062×**. Modeled execution time falls by **5.85%**.

| Configuration | Modeled CPI | Modeled execution time |
| --- | ---: | ---: |
| Without L2 | 1.284060 | 481.870 ms |
| With L2 | 1.208966 | 453.690 ms |

Times use `instructions × CPI × 0.60 ns`; these are analytical estimates, not Spike wall-clock measurements. L2 reduces the average L1 miss cost from 225 to 24 CPU cycles in the prescribed model. The complete eight-benchmark comparison follows below.


### All eight benchmarks: cache evaluation

Configurations: `--ic=128:1:32 --dc=256:1:32`, with and without `--l2=1024:2:128`. Direct terminal execution; same binary and inputs for each pair. L1 counters match between the two configurations.

| Benchmark | L1 I miss rate | L1 D miss rate | Local L2 miss rate |
| --- | ---: | ---: | ---: |
| bfs_matrix | 0.320863% | 7.274597% | 12.251305% |
| bfs_pointer | 1.057701% | 5.277442% | 6.157655% |
| conv2D | 0.083919% | 2.135791% | 5.184652% |
| fir | 0.002830% | 1.391947% | 8.142594% |
| kmean | 0.000976% | 1.903832% | 1.571292% |
| mm | 0.010555% | 25.067492% | 0.286209% |
| quicksort | 4.405225% | 2.655974% | 0.512256% |
| sobel | 0.010038% | 2.656284% | 3.273830% |

Miss rates include reads and writes. L2 uses its own access count, including L1 writebacks. Lowest/highest miss rates: **I-cache: kmean/quicksort; D-cache: fir/mm; L2: mm/bfs_matrix**. There is no single best or worst benchmark across all three caches.

L1 hit times: I-cache 0.24 ns, D-cache 0.28 ns. **CT=max(0.24,0.28,0.60)=0.60ns**. Full-line DRAM penalties: L1 `100+7×5=135ns`; L2 `100+31×5=255ns`.

Let I be I-cache read accesses, M be combined L1 misses, and r be the local L2 miss fraction:

- `CPI_without = 1.2 + (M/I) × 225`.
- `AMAT_L2 = 10 + 255r` ns.
- `CPI_with = 1.2 + (M/I) × ceil(AMAT_L2/0.60)`.
- `Time = I × CPI × 0.60ns`; `speedup = Time_without/Time_with`.

| Benchmark | L2 AMAT (ns) | Rounded penalty (cycles) | CPI without L2 | CPI with L2 | Speedup |
| --- | ---: | ---: | ---: | ---: | ---: |
| bfs_matrix | 41.240828 | 69 | 6.369829 | 2.785414 | 2.287× |
| bfs_pointer | 25.702021 | 43 | 7.641345 | 2.431013 | 3.143× |
| conv2D | 23.220862 | 39 | 2.166922 | 1.367600 | 1.584× |
| fir | 30.763614 | 52 | 1.291229 | 1.221084 | 1.057× |
| kmean | 14.006795 | 24 | 1.284060 | 1.208966 | 1.062× |
| mm | 10.729834 | 18 | 5.393730 | 1.535498 | 3.513× |
| quicksort | 11.306254 | 19 | 12.957233 | 2.192833 | 5.909× |
| sobel | 18.348266 | 31 | 1.461350 | 1.236008 | 1.182× |

| Benchmark | Modeled time without L2 (ms) | Modeled time with L2 (ms) |
| --- | ---: | ---: |
| bfs_matrix | 43.317798 | 18.942112 |
| bfs_pointer | 1.442151 | 0.458805 |
| conv2D | 6.507074 | 4.106781 |
| fir | 302.114979 | 285.702745 |
| kmean | 481.870414 | 453.689932 |
| mm | 140.428263 | 39.977415 |
| quicksort | 133.231967 | 22.547673 |
| sobel | 50.959037 | 43.101106 |

**L2 improves all eight benchmarks in the specified model.** Largest benefit: quicksort (5.909×); smallest: fir (1.057×). Geometric-mean speedup: **2.052×**. All timing/CPI values are analytical estimates from Spike counters, excluding dirty-eviction latency and overlap as instructed.


### L1 D-cache design search: baseline and scoring

Use **perfect I-cache, no L2** for both baseline and candidates. Instruction misses contribute no penalty. Existing no-L2 counters remain usable: ignore I-cache misses in the timing model and retain I-cache read accesses as instruction count.

Baseline: `--dc=256:1:32`, capacity 8 KiB, direct mapped, 32-byte lines,CT=0.60ns,135ns refill penalty.

**CPI_base = 1.2 + (D_read_misses + D_write_misses)/instructions × 225.**

| Benchmark | Perfect-I baseline CPI | Modeled baseline time (ms) |
| --- | ---: | ---: |
| bfs_matrix | 5.647886 | 38.408253 |
| bfs_pointer | 5.261516 | 0.993006 |
| conv2D | 1.978105 | 5.940074 |
| fir | 1.284863 | 300.625389 |
| kmean | 1.281865 | 481.046509 |
| mm | 5.369981 | 139.809963 |
| quicksort | 3.045477 | 31.314932 |
| sobel | 1.438764 | 50.171447 |

Candidates use the listed capacities 4 KiB–2MiB, associativity 1/2/4/8/16/32/64, and line sizes 4 or 8 words (16 or 32 bytes). Exclude N/A timing-table cells: 115 valid configurations.

For capacity C bytes, W ways and B bytes per line:

- Spike setting: `--dc=S:W:B`, where `S=C/(W×B)`.
- Clock period: `CT=max(0.60, table hit time)` ns.
- Miss penalty: `MP=100+(B/4−1)×5` ns.
- `CPI=1.2+(D_misses/instructions)×ceil(MP/CT)`.
- `T=instructions×CPI×CT`.
- Score: geometric mean over 8 benchmarks of `T_baseline/T_candidate`; maximize this score.

Example candidate: 16 KiB, 2-way, 32-byte lines gives `--dc=256:2:32`; its table hit time is 0.54 ns, so CT remains 0.60 ns. The first candidate and the completed optimal-design result are evaluated below.


### First candidate: 16 KiB, two-way, 32-byte lines

Setting: `--dc=256:2:32`. Hit time 0.54 ns, clock period 0.60 ns, full-line miss penalty 225 cycles. Perfect I-cache and no L2 in the timing model, for both candidate and baseline.

| Benchmark | Baseline D misses | Candidate D misses | Baseline CPI | Candidate CPI | Speedup |
| --- | ---: | ---: | ---: | ---: | ---: |
| bfs_matrix | 224057 | 209108 | 5.647886 | 5.351125 | 1.055× |
| bfs_pointer | 5678 | 4203 | 5.261516 | 4.206438 | 1.251× |
| conv2D | 17308 | 7560 | 1.978105 | 1.539870 | 1.285× |
| fir | 147080 | 72105 | 1.284863 | 1.241604 | 1.035× |
| kmean | 227566 | 193855 | 1.281865 | 1.269737 | 1.010× |
| mm | 804203 | 268483 | 5.369981 | 2.592147 | 2.072× |
| quicksort | 140563 | 80793 | 3.045477 | 2.260746 | 1.347× |
| sobel | 61674 | 26448 | 1.438764 | 1.302390 | 1.105× |

**Geometric-mean speedup = 1.236435 ≈ 1.236×.** All eight benchmarks improve; the largest gain is mm (2.072×). This candidate improves the baseline; the complete search below identifies a better design.


### Optimal L1 D-cache

**Choose 128 KiB, direct mapped, 32-byte (8-word) lines: `--dc=4096:1:32`.** Use perfect I-cache and no L2 in the timing model.

The timing table gives 0.54 ns access time, so **CT=max(0.54,0.60)=0.60ns**. A full-line refill costs 135 ns, or 225 cycles. For each benchmark, `CPI=1.2+(D_misses/instructions)×225`.

| Benchmark | Baseline D misses | Optimal D misses | Optimal CPI | Modeled time (ms) | Speedup |
| --- | ---: | ---: | ---: | ---: | ---: |
| bfs_matrix | 224057 | 194090 | 5.052994 | 34.362708 | 1.118× |
| bfs_pointer | 5678 | 2406 | 2.921030 | 0.551286 | 1.801× |
| conv2D | 17308 | 5408 | 1.443124 | 4.333574 | 1.371× |
| fir | 147080 | 72148 | 1.241628 | 290.509569 | 1.035× |
| kmean | 227566 | 21960 | 1.207900 | 453.289699 | 1.061× |
| mm | 804203 | 16070 | 1.283327 | 33.412008 | 4.184× |
| quicksort | 140563 | 23824 | 1.512790 | 15.555167 | 2.013× |
| sobel | 61674 | 14152 | 1.254788 | 43.755977 | 1.147× |

**Geometric-mean speedup: 1.525×** relative to the 8 KiB direct-mapped baseline, with perfect I-cache in both cases. The largest improvement is mm (4.184×).

All 115 allowed configurations were considered: 3 evaluated on all 8 benchmarks (including the baseline and first candidate), 69 excluded by their zero-miss bound, and 43 excluded after partial runs. For each unfinished benchmark, use the optimistic lower bound `T_min=1.2×instructions×CT`. Even combining actual completed results with zero misses for all unfinished cases, every excluded candidate scores below 1.525135. Thus none can beat the winner under the specified model.

These are simulated cache counts and modeled timings, not measured hardware performance. The optional benchmark-code optimization is not included.
