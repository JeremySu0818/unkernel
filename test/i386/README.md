<!-- SPDX-License-Identifier: GPL-2.0-or-later -->
<!-- Copyright (C) 2026 Jeremy Su -->

# Native IA32 userspace

One kernel directly executes AArch64, x86-64 and IA32 Linux programs.
The base shell used here has no foreign binfmt_misc registration. No Box64
or QEMU is involved in the kernel, browser or performance checks.

The kernel selects ELF32's instruction mode and compat syscall ABI at exec,
constructs 32-bit argv/envp/auxv, bounds the address space at `0xffffe000`,
and translates structures and split 64-bit syscall arguments. TLS uses the
front end's GDT slots 12–14. Fork copies the mode and TLS; clone validates
its descriptor before starting a child. Exec clears the previous syscall
ABI, including an IA32 task execing an AArch64 program.

`abi.c` requires IA32 at compile time and checks pointer/long width, the
IA32 getpid syscall number, uname and auxv, three concurrent TLS threads,
old and RT signal returns, an alternate stack, FP control restoration,
stat and file operations, the address ceiling, the 68-byte ptrace register
set, and fork/exec returning 37. `mixed.c` makes one PID exec all three
architectures three times, checking each platform and COW isolation.
The runner verifies the complete architecture sequence, all libc results,
and BusyBox's digest against the host's digest of the same ELF.

The port adapts the IA32 parts of the fork while retaining the current
per-task ISA architecture and current front end. Source notices remain in
the kernel patch; the commit message identifies the original kernel code.

## Reproduce

Run builds, executions and measurements on a physical x86-64 host with
SHA-NI and the prerequisites in `kernel/README.md`. The commands below
assume the pinned Zig is available through `ZIG` or PATH.

```sh
kernel/build.sh kernel
kernel/build.sh smp
kernel/build.sh base
# Downloads checksum-pinned i386 libc and BusyBox packages into vendor/.
test/i386/prepare.sh
node test/i386/matrix.mjs
I386_KERNEL_WIDTH=64 node test/i386/matrix.mjs
zig build test-x64
zig build test-x64 -Dkwemu-atomics=true
```

The matrix keeps logs, invocation arguments, statuses and kernel hashes in
`vendor/build/i386/matrix/` (and `matrix-memory64/` for the original
memory64 modules). It runs the three-architecture/libc checks and
both existing kwtest/abitest architectures with 1/2 CPUs and JIT on/off.
The existing x86-64 abitest exits as PID 1: zero failures followed by the
expected kernel panic/status 253 is its established success condition.

The browser check uses the upstream page and a fresh browser profile:

```sh
pnpm install --frozen-lockfile
npx playwright install chromium-headless-shell
kernel/build.sh distro alpine
node test/i386/run.mjs --pack-only
node kernel/tools/bundle.mjs vendor/build/kernel/vmlinux32.wasm \
  vendor/build/i386/test.cpio --no-gzip -o vendor/build/i386/browser.wasm
node test/i386/browser.mjs
```

It boots the base shell with `distro=none`, `data=0`, one CPU in a worker,
runs the userspace checks through the page's VM, and compares the served
kernel SHA-256 with the supplied bundle. The prepared Alpine image satisfies
the page's normal asset discovery; it is not the booted root for this check.

## Performance protocol

`bench.c` covers static startup, an integer recurrence, dependent memory
accesses, 100,000 actual getpid syscalls, and 50 fork/exec operations.
Dynamic musl/glibc startup and Alpine's real i386 BusyBox SHA-256 of 4 MiB
complete the workload set. Integer and memory results are checked against
the physical CPU's known answers. The driver checks every child status.

The first compatibility build is retained before profiling. The initial
Node CPU profile places most active samples in compiled JIT modules, rather
than in the dispatcher. IA32's dependent-memory workload takes substantially
longer than the equivalent x86-64 workload. Inspection of those compiled
accesses identifies the general segment-check sequence as a candidate.

Build BEFORE with the performance change absent and AFTER with it present,
using the same completed kernel ABI and toolchain. Save the lowered kernels
under separate names. Do not time workloads concurrently with builds,
regression tests or profiling.

```sh
KW_JIT_CHAIN=1 KW_JIT_V2=0 KW_JIT_TAIL=1 KW_JIT_COST=1 \
  taskset -c 0 node test/i386/benchmark.mjs BEFORE.wasm AFTER.wasm
```

The timed VM has one guest CPU and 2048 MiB. The script alternates order over three fresh boots per variant. Each boot
runs every workload seven times: first execution is reported separately
(n=3); subsequent executions are pooled for the warm median (n=18).
“First” means a fresh guest/VM, not a host disk-cache flush. Every execution
is a new guest process. Raw samples retain both kernel hashes, run numbers
and per-boot order. Timings include fork/exec and suppress child stdout;
there is no profiler in the timed runs.

## Limits

This is IA32, not the Linux x32 ABI or Wine WoW64. IA32 has no ELF32 vDSO
or AT_SYSINFO fast syscall entry; libc uses int 0x80. Extended IA32 FP ptrace
regsets and legacy PTRACE_GETREGS are not implemented; the GPR regset and
read-only legacy x87 core note use their 32-bit layouts. `modify_ldt` and
`openat2` retain the existing ENOSYS behavior. The distro images' existing
binfmt_misc registration policy is unchanged; disable the matching entry
when using their foreign binaries directly. No games, Wine, arm64-host TSO
or persistent data-disk migration claim is made by these checks.
