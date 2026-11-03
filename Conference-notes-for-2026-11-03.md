# Lmod Zoom Meeting November 3, 2026
- Q/A
- Luaposix has been updated (Yea!!)
  - Luaposix 38 now supports Lua 5.5 (Yea!)
  - The interface that Lmod has used forever has been removed (Boo!)
  - Lmod now requires Luaposix 33 or later (33 is from 2014)
- Issue #867: $__LMOD_LAST_ERROR support breaks t/csh
  - Branch IS867-lastErr is out for testing with user
  - Testing at github showed that Luaposix 38 was out
  - This required reworking Lmod to support the "new" interface
  - The fix is to base64 encode the message in user's env. and decode it when doing **module last-error**
- Issue #865: tcsh error
  - I believe that this is an error between the old and new **module** definitions  between 9.4+ and 9.1.  
  - Still testing
- Issue #861: Help message with "_" in them
  - Lmod uses markdown to format help message
  - Code in Lmod 9.4.5+ fixes this issue
- Issue #864: family() function unloads module first
  - I haven't had a chance to look at this one.

## Next Meeting
- December 1st 2026