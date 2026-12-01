# Are the stubs faithful?

A stub that renders a format differently from Slurm makes every test a lie, so
the stubs in `tests/bin` were compared with the real clients on bioserver
(Slurm 23.11.4), read-only. Re-run it with:

    tests/faithfulness.sh fsill@bioserver      # or with no argument on a host with Slurm
    tests/faithfulness.sh fsill@bioserver --keep   # keeps real and stub output

## Byte comparisons (automated)

For each call shape, `faithfulness.sh` runs the real command with a separator
shaped like sq's nonce (`N` + 24 hex), turns the real output into a fixture
(one record per real record, values escaped), renders that fixture with the stub
given the same argv and environment, and compares the bytes with `cmp`. A real
command that writes anything to stderr fails its comparison, even with rc 0, and
the stderr is printed; on bioserver (2026-10-07) none of the commands below, nor
the header checks, writes any.

| shape | command (separators as sq mints them) | result 2026-10-06 |
|---|---|---|
| nodes | `SLURM_TIME_FORMAT=standard sinfo -hN -O 'CPUsState:0<N3>,NodeList:0<N3>,FreeMem:0<N3>,Memory:0<N3>,StateLong:0<N3>,Reason:0<N3>,TimeStamp:0<N3>,CPUsLoad:0<N3>,AllocMem:0<N3>'` | MATCH (2026-10-07): 2 records, 558 bytes |
| nodes, no size | the same with `Field:<N3>` instead of `Field:0<N3>` | MATCH (2026-10-07): 2 records, 558 bytes |
| queue | `SLURM_TIME_FORMAT=standard SLURM_BITSTR_LEN=0 SQUEUE_FORMAT='%i<N>%i<N>%j<N>…%R<N>%t<N>%l<N>%S<N>%A<N>%U<N>' squeue -h -S t,i` (sq's hidden leading `%i` and trailing `%A %U` since 2026-10-24) | not yet run in this form; the older form without `%i` first, `%A %U` and `SLURM_BITSTR_LEN`: MATCH, but EMPTY: 0 bytes vs 0 bytes |
| finished | `SLURM_TIME_FORMAT=standard sacct -p --delimiter=<N2> -n -s <sq's final_codes> -S now-7days -E now -a -o JobID,User,State,ExitCode,Elapsed,End,NodeList,JobName` | not yet run in this form (without `-s`: MATCH, 1198 records, 325915 bytes) |
| fallback | `SLURM_TIME_FORMAT=standard SQUEUE_FORMAT2='JobID:<N>,StateCompact:<N>,…,Name:<N>' squeue -t all -h` | MATCH, but EMPTY: 0 bytes vs 0 bytes |
| sq log | `SLURM_TIME_FORMAT=%s SLURM_BITSTR_LEN=0 SQUEUE_FORMAT2='JobID:<N>,ArrayJobID:<N>,…,ResizeTime:<N>' squeue -h --jobs=ID -t all`, sq's 19 `log_fields` read out of `sq`, ID the first job the fallback printed (SKIP without one) | not yet run |
| sq job's queue | `SLURM_TIME_FORMAT=%s SLURM_BITSTR_LEN=0 SQUEUE_FORMAT2='JobID:<N>,…,PriorityLong:<N>' squeue -h -t PD,R,CF,ST,SI,RD,RH,RF`, the list and sq's 15 `job_why_qfields` read out of `sq` | not yet run |
| uid names | `getent passwd UID...`: the caller's uid, each canceller's in the finished window, and 2147483646 (no one's); the stub's answer from the real lines, rc compared too (2 for the missing uid) | not yet run |
| array ids | the finished command restricted to the 10 bracketed array ids in the window, with `SLURM_BITSTR_LEN` unset, 0, 1, 2, 3, 4, 5, 6, 8, 64; the fixture is taken once with `SLURM_BITSTR_LEN=0` (the whole truth) | MATCH at every length |

What a match shows: field order, the separator after every field including the
last (`sacct -p`, `%x<N>`), no header with `-h`/`-n`, empty fields (a step row's
`User`), the raw bytes inside values (the sacct history holds job names with
newlines, tabs, `|`, ESC sequences, `\x01` and nonce-shaped text, all reproduced),
the newline after each record, and sacct's array-id truncation
(`10609_[...%3]` at 4, `10609_[0...%3]` at 5, `10609_[%3]` at 1).

A negative control: rendering the sacct fixture with `-P` instead of `-p` differs
from the real output at byte 249 (the missing trailing delimiter), so the
comparison can fail.

## scontrol show node (automated, BATCH-K; NODES)

`faithfulness.sh` asks sq job's figure call (`sinfo --local -h -N -O` with its
six fields, framed as sq frames them), lists its node names G as sq does, asks
`scontrol -o show node G`, `scontrol --json show node` and `-o show node G`
again, and

- byte-compares the `--json` answer with the stub's (the answer as the fixture
  `scontrol-node.json`, printed verbatim);
- runs sq's own readers, cut out of `sq` between its "the node readers" and
  "node readers end" lines: `node_json_read` on the `--json` answer must keep,
  for the nodes of G, the name, CPUs, real memory and MemSpecLimit `node_read`
  keeps from either `-o G` answer (the figures may move between two calls);
- checks that the `-o G` answers hold no "Node N not found" line;
- compares sinfo's figures with `--json`'s per node (allocated CPUs, memory,
  allocated memory, the state as its base word and the set of its flags, as
  JSON lists the flags in another order; the total CPUs with `-o`'s CPUTot, as
  `node_json_read` keeps the effective ones) and the rows of one node
  (one per partition) with each other outside PartitionName.

Run it once as an operator and once as a user who is none: the NODES design
rests on sinfo and scontrol showing one user the same nodes (V3). Not yet run
with these checks (they need bioserver).

Before NODES (the unlisted `-o` and the old reader): not yet run live, bioserver was unreachable (ssh timed out) on 2026-10-23. On
the same-moment captures of 2026-10-23 (attack-batchK3: `live.json`, `live.o`,
json-c 0.17, Slurm 23.11.4) both hold: the stub prints `live.json` byte for
byte (and its json-c 0.13.1 and 0.16 reprints), and both readers keep
`fb2-bioinf|128|0|1031000|0|31000|IDLE|LocalQ,main` and
`fb2-bioinf-0|24|0|80000|0|3200|IDLE|LocalQ,small`.

The stub's own documents (made from `-o` records when a fixture has no
`scontrol-node.json`) are byte-identical to what json-c 0.17, 0.16 and 0.13.1
print for the same JSON (`SQSTUB_JSONC=0.17|0.16|0.13`, checked with the
reprinters of attack-batchK3).

## squeue, through its header (automated)

The queue was empty, so no squeue RECORD could be compared. A header is padded
to its column's width (the unsuffixed `-O` check shows that padding), so the
header is indirect evidence of the framing, not proof:

| check | command | real first line |
|---|---|---|
| `-o` grammar: letter, then the literal, no padding | `SQUEUE_FORMAT='%i<N>%j<N>%t<N>' squeue -t all` | `JOBID<N>NAME<N>ST<N>` |
| `-O` `Field:suffix`: no padding | `SQUEUE_FORMAT2='JobID:<N>,ArrayTaskID:<N>,Name:<N>' squeue -t all` | `JOBID<N>ARRAY_TASK_ID<N>NAME<N>` |
| `-O` without suffix IS padded (so the stub refuses it) | `squeue -t all -O JobID,Name` | `JOBID` + 15 spaces, `NAME` + 16 spaces |
| `SQUEUE_FORMAT` beats `SQUEUE_FORMAT2` (the stub does the same) | both set | `JOBID<N>` |
| sinfo `-N -o` | `sinfo -N -o '%C<N3>%N<N3>%E<N3>'` | `CPUS(A/I/O/T)<N3>NODELIST<N3>REASON<N3>` |
| sinfo `-N -O` `Field:0suffix` (2026-10-07) | `sinfo -N -O 'CPUsState:0<N3>,NodeList:0<N3>,Reason:0<N3>,CPUsLoad:0<N3>,AllocMem:0<N3>'` | `CPUS(A/I/O/T)<N3>NODELIST<N3>REASON<N3>CPU_LOAD<N3>ALLOCMEM<N3>` |
| sinfo `-O` without size IS padded (so the stub refuses it) | `sinfo -N -O NodeList,Reason` | `NODELIST` + 12 spaces, `REASON` + 14 spaces |

## By hand (2026-10-06)

- `sacct -P` ends a line without the delimiter, `-p` with it; both emulated.
- sacct field names match in any case (`-o jobid,USER,state`); so do the stub's.
- `sacct -o JobID,ArrayTaskID` fails with `sacct: error: Invalid field requested`
  and rc 1: accounting has no array field, so the fallback fixtures carry
  `ArrayJobID`/`ArrayTaskID` and the sacct fixtures carry the id only.
- `sinfo -hN` with no reason prints `none` for `%E` and `Unknown` for `%H`; the
  shared fixture `fixtures/_common/sinfo-two-idle` uses exactly that.

## sinfo -O, by hand (2026-10-07)

sq asks sinfo with `-O`, because AllocMem has no `-o` letter. Its grammar is
`type[:[.][size][suffix]]`, the size read with `strtol` (`_parse_long_token`,
`src/sinfo/opts.c`), so the size and the separator have to be told apart. With
the nonce `N5c33003374c1ff99ec32cff8` on both nodes of bioserver:

- **The eight fields `-o` also has are the same bytes.** `-hN -o
  '%C<N>%N<N>%e<N>%m<N>%T<N>%E<N>%H<N>%O<N>'` and `-hN -O 'CPUsState:0<N>,…,CPUsLoad:0<N>,AllocMem:0<N>'`,
  run back to back, print identical bytes up to `%O`; `-O` then adds AllocMem.
  Both letters and names call the same `_print_*` function (`src/sinfo/print.c`).
- **Size 0 is printed whole: no padding, no cut.** `Field:0<N>` and `Field:<N>`
  print identical bytes. Without the node split, `NodeList:0<N>` printed
  `fb2-bioinf,fb2-bioinf-0` (23 characters) whole, past the default 20.
- **Any other size pads and cuts.** No colon pads to 20 (`fb2-bioinf` + 10
  spaces); `:3` cuts (`fb2`, `non`, `0.4`) and pads (`0` + 2 spaces), `:8` pads
  `idle` to 8, `:.8` right-justifies. `:0` without a suffix prints the fields
  run together, with no separator at all.
- **A digit-led suffix is a size**: `NodeList:12345x` pads the name to 12345
  columns. A `:` inside the suffix is kept (`NodeList:0a:b<N>` prints `a:b<N>`).
  A nonce is letter-led and alphanumeric, so it is never a size and never holds
  the `,` that splits the field list.
- **Precedence**: `SINFO_FORMAT='%N|%T'` with `-O` on the command line prints the
  `-O` fields. `-O` then `-o`: the `-o` string is parsed in `-O`'s grammar
  (`Invalid job format specification: %NN…`, empty lines, rc 0); the stub refuses
  both together.
- **An unknown field name** is an error on stderr (`Invalid job format
  specification: AllocMemX`) with rc 0, and in sq's `Field:0<N>` form it keeps
  its place: `…,CPUsLoad:0<N>,AllocMemX:0<N>` printed `0/128/0/128<N>fb2-bioinf<N>0.00<N><N>`,
  an EMPTY field followed by its separator (`format_add_invalid` in
  `src/sinfo/opts.c` keeps the suffix), so the field count stays right. Only a
  token without a colon (`Reason<N>`) drops both the field and its separator.
  So the record gate does not catch a misspelt field: sq would read an empty
  AllocMem as 0 and an empty CPUsLoad as unknown, without a caption, since it
  ignores stderr when sinfo exits 0. The byte comparison alone would not catch
  it either: the empty field goes into the fixture (`AllocMemX=`) and the stub
  renders it back. So `faithfulness.sh` fails any comparison whose real command
  writes to stderr, and prints what it wrote; run with `AllocMemX` it reports
  `ERROR sinfo real command wrote to stderr: | sinfo: error: Invalid job format
  specification: AllocMemX` (2026-10-07). `tests/run.sh` pins the exact `-O`
  string sq sends (`c_mixed`), so the two together guard the names.
- **Forms**: no reason is `none` and its TimeStamp `Unknown` (with
  `SLURM_TIME_FORMAT` standard, unset and relative); CPUsLoad has two decimals
  (`0.46`, `0.01`); AllocMem and FreeMem are whole MB (`0`, `1018271`).
- **One line per node** with `-N`, so no min-max range (`0.10-0.46`) appears; a
  range is printed only for a record covering several nodes.

## Not compared live, and what the stub rests on instead

Premises never seen on the cluster are taken from the Slurm 23.11.4 source (tag
`slurm-23-11-4-1`), read for this:

- **squeue's 31-character `%i` cut.** `_print_job_job_id` formats a pending
  array's id with `snprintf(id, FORMAT_STRING_SIZE, "%u_[%s]", …)`
  (`src/squeue/print.c:643`), `FORMAT_STRING_SIZE` being 32
  (`src/squeue/print.h:47`): the id is cut at 31 characters, mid-expression,
  without its `]`. The cut is skipped when `SLURM_BITSTR_LEN` is set to ANY value
  (`print.c:635` only checks `getenv(...)` for non-NULL); the expression itself is
  still shortened to that length first (below). The stub cuts at 31 when the
  variable is unset and prints the whole id at 0; any other value for squeue
  `%i` it refuses rather than emulate.
- **`-O JobID` of an array** prints the plain `job_id` (`_print_job_job_id2`,
  `print.c:664-672`), never a bracket; the expression arrives in `ArrayTaskID`.
  The stub refuses a `[` in a fallback `JobID`, so a fixture cannot get this wrong.
- **`-O ArrayTaskID` of a job that is no array** is the literal `N/A`:
  `_print_job_array_task_id` (`src/squeue/print.c`) prints `job->array_task_str`
  if set, else the numeric `array_task_id` if it is not `NO_VAL`, else `"N/A"`.
  The fallback fixtures' default `ArrayTaskID=N/A`
  (`fixtures/_common/squeue-all-defaults`) rests on this, and it is load-bearing:
  sq skips a fallback row whose `ArrayTaskID` is not `N/A`, plain digits or a
  valid array expression.
- **`-O exit_code`** prints `"%u:%u"` of the raw status: the exit status and 0,
  or 0 and the signal, and nothing at all for `NO_VAL` (`_print_job_exit_code`,
  `src/squeue/print.c:1721-1743`). So the first field is never reduced by 128 as
  sacct reduces it, and slurmctld's raw `exit_code = 1` for a job it ended itself
  (`src/slurmctld/job_mgr.c`, e.g. a deadline or a lost batch script) prints as
  `0:1`, which slurmdbd stores as 256, exit 1 (`as_mysql_job.c:1230-1236`). The
  fallback fixtures write `exit_code` in that `n:n` form; the stub renders
  whatever the fixture says.
- **The `%n` throttle** is appended after any shortening
  (`src/common/slurm_protocol_defs.c:6888`, in `xlate_array_task_str`), which the
  live sacct comparison confirmed (`10609_[...%3]` at length 4).
- **A strided range is never shortened**: `xlate_array_task_str` prints a step
  function as `first-last:step` and jumps past the truncation
  (`slurm_protocol_defs.c:6834-6856`). It only does so when the range spans more
  than 10, has more than 5 tasks and skips the second index, so `0-12:2` is one.
  The stub refuses a strided expression long enough to be cut by its length rule
  rather than apply that rule to it.
- **`squeue -S t` sorts compact state codes as strings** (`xstrcmp` of
  `job_state_string_compact`, `src/squeue/sort.c:658-672`): `CG` < `PD` < `R`.
  Fixtures list their queue records in that order, since the stub does not sort.

- **N/A in FreeMem and CPUsLoad.** Both nodes were up, so neither was seen.
  `_build_free_mem_min_max_64` and `_build_cpu_load_min_max_32`
  (`src/sinfo/print.c`) print `N/A` for `NO_VAL64` / `NO_VAL`. slurmctld starts a
  node with `free_mem = NO_VAL64` until it registers (`_init_node_record`,
  `src/common/node_conf.c:784`), so FreeMem `N/A` is real; but it starts
  `cpu_load` at 0 (`node_conf.c:781`) and resets it to 0 when a node is downed
  or powered down (`node_mgr_reset_node_stats`, `src/slurmctld/node_mgr.c:4597`),
  so a down node most likely shows CPUsLoad `0.00`, not `N/A`. The fixtures
  with `CPUsLoad=N/A` (`bars-down`) exercise sq's handling of a value Slurm can
  print, not one bioserver was seen to print. AllocMem is always a number
  (`_print_alloc_mem`, `"%"PRIu64`).
- **A long REASON.** No reason can be set read-only. `_print_str` prints a size-0
  field with a bare `printf("%s")` (`src/sinfo/print.c`), and the 23-character
  NodeList above shows size 0 does not cut.

- **The memory calls** (2026-10-19): sq's allocation call (`squeue -h -u <uid>`
  with `SQUEUE_FORMAT2='JobID:<N>,StateCompact:<N>,tres-alloc:<N>,NumNodes:<N>'`),
  its mirror call (2026-10-20: `squeue -h <the queue call's arguments>` with
  `SQUEUE_FORMAT2='JobID:<N>,tres-alloc:<N>'`) and `sstat -n -p -a --noconvert -j
  <id> -o JobID,TRESUsageInTot` are not in `faithfulness.sh` yet. The shapes the
  stub renders rest on the live sstat probes of job 11893 (one `|`-ended row per
  step, `mem=` in bytes, errors on stderr with rc 0, `No steps running for job N`;
  2026-11-06, job 13276, MessageTimeout 10 s, twice alike at 10.03 s, rc 0:
  `sstat: error: slurm_receive_msgs: [[fb2-bioinf]:6818] failed: Socket timed out
  on send/recv operation`, `sstat: error: slurm_job_step_stat: unknown return given
  from fb2-bioinf: 9001 rc = Communication connection failure`, `sstat: error:
  problem getting step_layout for StepId=13276.batch: Communication connection
  failure`: the job's line does not say timed out, the line two before it does)
  and on the 23.11.4 source (tres-alloc's `mem=` in MB with an exact M/G/T/P
  suffix, the allocated TRES if set, else the requested, else `N/A`; `-O JobID` is
  the unique id, `%A`; a step id is printed with the step's own unique job id).
  The stub takes a `-O` name with a `-` from a fixture field with `_`
  (`tres_alloc`), and answers the allocation call from `squeue-alloc`, never
  `squeue`, so a fixture says what that call returns, `-u` included. The mirror
  call comes from `squeue-tres`; a fixture without one answers it from the queue's
  own file, its records alone, with JobID from each record's `A` and tres-alloc
  from its `tres_alloc`, else `N/A`, so every older fixture keeps MEM as `%m`.
- **sq job's calls** (2026-10-20): `squeue -h --jobs=<id> -t all` with its fields
  in `SQUEUE_FORMAT2` and `SLURM_TIME_FORMAT=%s`, and `sacct -p --delimiter=<N> -n
  --noconvert -a -j <id> -o <fields>` without `-X`, are not in `faithfulness.sh`
  either. The stub answers `-t all` from `squeue-all` whatever the format asks
  for (sq job's asks for tres-alloc, which would otherwise pick `squeue-alloc`),
  and takes sacct's `--noconvert` with the fixture written in its units (bytes
  for usage, M for TRES); dates as `%s` prints them come from `\{epoch…}`. The
  shapes rest on the live rows of the efficiency research (real rows of 11191,
  10195, 10646, 10251 and 11559 in `tests/fixtures/sqjob-*`) and its 23.11.4
  source reading.

Other limits:

- **A squeue record.** The queue was empty; only the empty output and the header
  framing above were compared. When a job is queued, re-run `faithfulness.sh`:
  the `queue` and `fallback` rows then compare real records.
- **The 64-byte default truncation on a long expression**: the algorithm was
  matched at lengths 1-8 and 64 on short expressions; no expression longer than
  64 bytes was in the window.
- **Selection.** The stubs apply no filter and no sort: a fixture lists what the
  real tool would return, in its order. The filters are logged. Two exceptions
  pick a fixture, because each asks a question of its own: `-t all`, the
  `squeue-all` file (finished jobs too), where, as in squeue, the last `-t` wins;
  and sq job's list `-t PD,R,CF,ST,SI,RD,RH,RF`, the `squeue-queue` file, written
  as print.c's filter and fold would answer it. Any other list fails the case.
- **Which jobs sacct returns** is the one selection the sacct stub applies,
  by the record's job (a step row goes with its job's, as slurmdbd fetches
  the steps of the jobs it picked): the window question (`-S`/`-E` without
  `-s` or `-j`) leaves out a job whose `Eligible` field (a fixture field sq
  never asks for) is `Unknown` or not before now, as
  as_mysql_jobacct_process.c:1666-1677 needs an eligible time before the
  window's end; `-s LIST` keeps only the jobs whose State is in LIST (names or
  codes), whatever their eligible time (:429-452); `-j` asks no eligible time
  (:1645-1657). End is not compared, so a record counts as inside the
  window whatever its End: the fixtures that leave End to
  `_common/sacct-defaults` (now-12h30m, before sq's default 2 hours) rely
  on that. One record per job id, as
  sacct keeps without `-D`: the first of an id's records that the question
  returns, with its steps (a fixture lists a job's records newest first, as
  sacct orders them, :579, :613-617); sacct's exemption of RESIZING records
  is not emulated.
- **sacct `--array`** prints a job record whose JobID is bracketed (an
  array's remainder) as one row per task, lowest first, its JobID
  `BASE_TASK` and its other fields as written (sacct/print.c:297-300); a
  step row is never expanded. A bracket that no task bitmap can print
  (`xlate_array_task_str`: tasks, `A-B`, `A-B:STEP`, then `%MAX`) is refused.
- **Unemulated forms** (field widths, `%%`, headers, unsuffixed `-O` fields, the
  default formats, squeue `--array` and `--noconvert`, sacct `-X`, any option sq
  does not send) make the stub exit 97 with a `STUBERROR` line in the log, which
  fails the case. `sacct -X` in particular drops the step rows, the only ones that
  carry a signal (seen live), so it could not be rendered from a fixture that has
  them.

## SINFO_* and array parents, live (2026-11-02, bioserver)

`SINFO_ALL=1 SINFO_PARTITION=LocalQ sinfo -h` exits 1, as the stub does on that pair; sq under the same two
shows the node block and no `slurm unreachable`. Test arrays with one failed task, `sq job` on dependents:
`afterok:ID_*` reads `(failed)` with `its tasks now: 2 COMPLETED · 1 FAILED`; `afternotok:ID_*` over the same array
started, so one task not successful is enough; over an array of all COMPLETED it reads `(failed)`.

## Dependency delays and array counts, live (2026-11-03, bioserver)

`afterok:P+2` started within 10 s of P ending; `after:P+2` still waited 30 s later: only `after` reads the
delay, as sq now says. `afterok:A_*,afterok:P` leads `every task of array A and job P`; `sq job A` and the
dependent's row both count `2 COMPLETED · 1 FAILED` (title `2 done · 1 failed`).

## Known gaps of the suite

Left out on purpose, as cosmetic: right alignment of the numeric columns and
the truncation of a long drain reason. Neither carries a count or a row. The bar
glyphs are checked only on the node screens of the `bars_*` cases.
