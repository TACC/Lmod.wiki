# Lmod Zoom Meeting May 5th

## Attendees

- Robert McLay (TACC, retired)
- Taylor Ishisaka (TACC)
- Kurt Lust (LUMI User Support Team)
- Kenneth Hoste (HPC-UGent)
- Matthew Cawood
- Carla Guilen
- Chris Ramos

## Notes

- Q/A
- Issue #813: A file named " " causes havoc
  - Problem was that Lmod trimmed spaces and therefore re-openned the directory
  - Request to report this as a warning
  - Why use `check_module_tree_syntax`
  - Worth it?
  - Report number of non-module files in tree?
- Issue #812: Protect Lmod from changes to LD_LIBRARY_PATH
  - Fixed with branch IS812-libpath
  - Only fixed for bash,zsh and t/csh.  Not fish, rc, cmake, python etc
  - I don't know how to do this same trick in the other shells and programming env's
```
__lmod_internal_module_cmd()
{
  eval "$( __LMOD_PROTECTED_LD_LIBRARY_PATH=$LD_LIBRARY_PATH \
           __LMOD_PROTECTED_LD_PRELOAD=$LD_PRELOAD           \
           LD_LIBRARY_PATH=@sys_ld_lib_path@                 \
           LD_PRELOAD=@sys_ld_preload@                       \
           $LMOD_CMD @my_shell@ --protected_vars "$@")" &&   \
           eval $(${LMOD_SETTARG_CMD:-:} -s sh)
}
```

- Issue #816: `module familylist` and `module familylist compiler`
  - output would be either the whole list in the first case (in json?) or family entry module name like `gcc/13.3`
- EUM '26 in Portugal (https://easybuild.io/eum26/)
  - A presentation talked about module tracking (version 1)
  - I described Gen 2 version with deduping and only a years worth of data
  - slides: https://users.ugent.be/~kehoste/eum26/eum26_019_Lmod.pdf
  - recording: https://www.youtube.com/watch?v=1QkOYpMYU5I
- Movement on updating Lua Posix to support Lua 5.5
    - maintainer is responsive on this issue

## Next Meeting:
- June 2nd, 2026