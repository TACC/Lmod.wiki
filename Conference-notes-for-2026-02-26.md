# Lmod Zoom Meeting October 6th
- Q/A
- The release of 9.4+
  - CVE Issue
  - Bash tab completion (compgen) treats filenames as shell code
  - A badly formed file name can run code as user.
  - This bug has been in all version of Lmod since at least Lmod 5.0
  - Please upgraded to 9.4+
- Issues #858 & #859: Pager breaks terminal, avail issue
  - Spider walk ignores os.exit so that spider will not fail
  - But LmodWarning formats with TermWidth() which could timeout with os.exit.
  - Lmod now uses _exit to avoid this issue
  - Released as 9.4.3
- Issue #848: Package Managers can have their own "SitePackage" File 
  - Lmod 9.3+ now supports $LMOD_SITEPACKAGE_PREPEND a colon list of "SitePackage" absolute path to files.
  - This list is "sourced" before SitePackage.lua or /etc/lmod/lmod_config.lua
- Issue #828: The continuing saga of trying to have helpful messages (Matthew?)
- Issue #860: Lua 5.1.4.9 no longer works because of luaposix
  - true
## Next Meeting: November 3rd:  Election Day.  (Go Vote!)