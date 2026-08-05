# Lmod Zoom Meeting August 4th, 2026
## Attendies
- Robert McLay (TACC Retired)
- Taylor Ishisaka (TACC)

## Agenda
- Lmod 9.3 Released
- Issue #844: `$MODULEPATH` unset when using `screen` (Closed with no resolution from user)
- Issue #838: Dependent Modules not unloaded: partial version match
  - Fixed in Lmod 9.2.6
- Issue #846: LMOD_ANCIENT_TIME failed 
  - Cannot compare string with number with `>`
  - Lmod now remembers which Cosmic Variables are numbers
  - Fixed in Lmod 9.3
- Issue #840: `module show` requiring env vars from other modules fails
```
depends_on("CUDA/12.6.0")
setenv("CUBJDUMP_PATH", os.getenv("CUDA_HOME") .. "/bin/cubjdump")
```
- As you can see `CUDA_HOME` depends on another module
- Solution found in Lmod 9.3
```
protected_getenv{"FOO","$FOO",modeA={"show",...}}
protected_getenv{"FOO","$FOO"}  -- modeA={"show"} assumed
protected_getenv{"FOO"}         -- "$FOO" and modeA={"show"} assumed
```
- Issue #848: Support for Package Managers to have their own `SitePackage.lua` to have their own functions
  - `LMOD_SITEPACKAGE_PREPEND` is a colon separated list of absolute paths that is loaded before `SitePackage.lua` and `/etc/lmod/lmod_config.lua`
- Issues #843, #845: Luaposix and unistd.alarm
  - Luaposix version 33 thru 36.3 have different layouts
  - Issue #833 showed that stty can hang in certain situations 
  - Solutions: 
    - No time-out if unistd.alarm does not exist
    - Otherwise handle the different layouts of luaposix
    - Now in Lmod 9.3
- Issue #849: Problems with myModule{FullName,Version} when using dotHidden trick when unloading.
  - A followup from #817 where site wants to lie to Lmod about the version number 
  - `itk/.1.0` but acts as `itk/1.0`
  - Matthew will work on this with some input from me
  - The problem is that the alias info has to be included in the moduleTable.
 - PEARC Presentation: Fast Module Loader for Lmod-Based HPC Software Stacks
   - I have not tested. I suspect that they used an old version of Lmod
   - Lmod 8.7 was slow with large dependencies
   - It looks like they flatten by "inlining"
   - I wonder how they shared dependencies
```
% cat X/1.0.lua
depends_on("A")

% cat Y/1.0.lua
depends_on("A")

% ml X Y
% ml -X
```

## Next Meeting
- I'm on vacation in Sept.
- Matthew is busy in early Sept.
- No Meeting in September.
- So next meeting is October 6th, 2026
