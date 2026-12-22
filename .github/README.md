# system/bpfprogs for the POCO F3

Small programs that Android loads into the kernel to measure what the phone does. This is the AOSP repository with one change on top, for the 4.19 kernel of the POCO F3, Redmi K40 and Mi 11X (alioth, Snapdragon 870).

[Build guide](https://github.com/PocoF3Releases) · [Telegram](https://t.me/PocoF3_Updates) · [Project notes](https://github.com/PocoF3Releases/Agents.md)

> [!IMPORTANT]
> This repository and [frameworks_native](https://github.com/PocoF3Releases/frameworks_native) belong together. With only one of them, battery usage has no CPU power.

## What is different here

- **Battery usage includes the CPU again.** `timeInState.c` counts the CPU time of every app. Without the change it does not load on this kernel, and battery usage loses the CPU power of every app.

The reason: AOSP changed the program to read a process ID through kernel type data (BTF, "CO-RE"). 4.19 kernels do not have that data, so the kernel refuses the whole program. We went back to the classic `sched_process_free` tracepoint, which needs no BTF. The matching change in `frameworks/native` makes Android start the program in the same way.

All other programs here are the same as in AOSP.

## Use it

Checkout paths `system/bpfprogs` and `frameworks/native`, branch `aosp-17` for both. From the top of a synced Synkaeon tree:

```sh
git -C system/bpfprogs fetch https://github.com/PocoF3Releases/system_bpfprogs aosp-17
git -C system/bpfprogs checkout FETCH_HEAD
git -C frameworks/native fetch https://github.com/PocoF3Releases/frameworks_native aosp-17
git -C frameworks/native checkout FETCH_HEAD
```

The [organization page](https://github.com/PocoF3Releases) has the full steps.

## Take the fix for another device

Run the two `fetch` commands above, then pick one commit in each repository instead of the checkouts:

```sh
git -C system/bpfprogs cherry-pick 'FETCH_HEAD^{/^timeInState: Use the classic}'
git -C frameworks/native cherry-pick 'FETCH_HEAD^{/^libtimeinstate: Attach to the classic}'
```

There is no config to set. The change applies to every device built from the tree.

- Your kernel's `sched_process_free` event must have the fields `comm`, `pid` and `prio`, in that order. On a phone with root, check `/sys/kernel/tracing/events/sched/sched_process_free/format`.
- Do not use it for kernels from 6.16 on, where the event has a different layout.
- We use it on 4.19 only. Other versions are not tested.

## Credits

Based on [AOSP platform/system/bpfprogs](https://android.googlesource.com/platform/system/bpfprogs). License: GPL 2.0, see [LICENSE](../LICENSE).
