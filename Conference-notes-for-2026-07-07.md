# Lmod Zoom meeting July 7th, 2026
## Agenda
- Q/A
- Issue #820: Last Error
  - This is now in the main branch and will be released soon
- Issue #839, PR #836: Unbound LD_LIBRARY_PATH in bash
  - This is now fixed
- The t/csh version to protect LD_LIBRARY_PATH is finally fixed in Version 9.2.5
  - t/csh is painful to work with!
  - Can't nest backticks (Ugh!)
  - Bash/zsh has A=1 B=2 command syntax
  - Getting this to work in csh took a while to figure out
  - Gemini in the browser was no help -> many wrong answers
  - Csh requires:
```
alias module 'set _gv=`gen_vars` && `env $_gv $LMOD_CMD tcsh \!*`'
```
 - Issue #840: module show requiring env vars from other modules fails
   - Planning to make os.getenv("var") return '<unknown>' when not set but only in show mode
 - General issue when using env vars from other modules 
   - What happens when unloading?
   - problem with prepend("PATH", os.getenv("FOO") or "") on unload
   - Should Lmod not remove vars in current Lmod exec (removed in user shell)?
 - Issue #838: unloading when using userName is a partial match: Almost done!
 - Issue #832: Termwidth?
 - Issue #830: Terse output show inherited modules
 - Issue #828: Help message when module loading fails
 - Issue #818: module virtual in testing phase
 - Issue 

## Next Meeting: August 4th
    