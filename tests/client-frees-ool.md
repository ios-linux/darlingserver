# The sender frees its deallocated out-of-line memory

A Mach message with an out-of-line buffer that the sender deallocates (MIG's `[dealloc]` data, e.g. every
`SCDynamicStore` key and value) has XNU remove that memory from the sender when the message is copied in. The server
did that with a server-to-client `munmap` into the sending thread: one more round trip per buffer.

Now libsystem_kernel sends such a message with `DSERVER_MACH_SEND_CLIENT_FREES_OOL` (`rpc-supplement.h`), the server
leaves the memory mapped (`ipc_kmsg_copyin_ool_descriptor()`), and once the copyin has succeeded the call's result
carries `DSERVER_MACH_MSG_OOL_COPIED_IN`, also when a blocked receive of the same call ends in its continuation
(`thread_syscall_return()`). libsystem_kernel then unmaps the whole pages of each buffer and clears the bit. A
restarted send (`-DSERVER_RPC_RESTART`) only comes after its copyin, so its buffers are freed too. Either side
without the change keeps the old behaviour: an older server masks the option off and unmaps as before.

Check, in an x86Sim phone and in Apple's simulator (the oracle), with x86Sim's `tests/arm64/oolprobe.c`:

```
x86sim spawn PHONE tests/arm64/oolprobe.sim
```

It covers a sent buffer (gone, arrives intact), a send that fails before its copyin (kept), a send that times out on
a full queue after its copyin (handed back by the pseudo-receive), a combined send and receive whose receive times
out (gone), and received buffers freed one by one. All five pass on Apple's simulator and with this change; without
the continuation part, the combined case kept the buffer mapped.
