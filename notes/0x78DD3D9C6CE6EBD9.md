## cash-probe · @Schnuble · 2026-12-22

The VI:MP 0.3.6 [Lua wrapper](https://github.com/VI-MP/VI-MP/blob/v0.3.6/docs/CLIENT-API.md#L149) accepts the object handle directly. In the test script, a cash prop can disappear before cleanup runs. The cleanup path checks that the local copy still exists and matches the expected model before calling `DeleteObject(handle)`.

For a shared object, removal needs to reach every player who can see it. The script only cleans up its own local copies. We did not test networked deletion.
