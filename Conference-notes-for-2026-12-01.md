# Lmod Zoom Meeting Dec. 1st 2026
- Q/A
- Teething pains with Lmod 9.5 and Luaposix 38
  - Issue #872: Lmod 9.5 didn't work thru symlink
  - Core issue: I didn't understand the difference between `stat` and `lstat`
  - Lmod has to add the command directory so that `require()` works
  - Lmod 9.5.1 is released to fix this issue
- Issue #871: Trailing spaces in TCL modulefiles removed
  - Lmod 9.5.1 has the fix for this
- Issue #864: Lmod unloads and reloads when handling `family()`
  - User wanted to know why `family()` handling was different from replacing say `gcc` with a different version.
  - Lmod only knows about `family()` in the middle of evaluation
  - If `clang` replaces `gcc` and they share env. vars then unloading `gcc` in the middle would lead to incorrect state.
- Issue #869: Modules that depended on `os.getenv()` could fail when unloading
  - I thought I fixed this in Lmod 9.2.6 but I didn't actually fix it.
  - This now works and it has Lmod tests to make sure it continues to work. 
- Issue #870: no error shown on module_virtual
  - I haven't looked at this one yet.
- Issue #862: Implement variants feature.
  - Matthew has started work on this but it is not completed.
- Issue #863: `module spider` not following the full tree
    - no progress yet on that

## Next Meeting
- January 5, 2027
