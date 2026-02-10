Lmod Meeting 01/20/2026

## Attendees

- Matthew Cawood (TACC)
- Robert McLay (TACC, Retired)
- Shelly Johnson (University of Vermont)
- Kenneth Hoste (Ghent University)
- Lev Gorenstein (Globus/UChicago)

## Agenda

- Lmod 9 updates
- [Issue #780](https://github.com/TACC/Lmod/issues/780): Cached loads
    - fix included in Lmod v9.0.4
- [Issue #788](https://github.com/TACC/Lmod/issues/788): Markdown support in whatis and help
    - no feedback yet from Alan
    - scoring system to determine whether MarkDown is used, Lmod renders the MarkDown if score is at least 10
- [Issue #797](https://github.com/TACC/Lmod/issues/797): Implement support for lua pattern match with `forbid{}` and `hide{}`
    - quoting Robert: "this is both simple and hard"
- [Issue #804](https://github.com/TACC/Lmod/issues/804): Show command to load module on failure
- MrPackMod Package installer with LMod integration (Victor)
    - see https://github.com/VictorEijkhout/MrPackMod
    - see Reddit discussion: https://www.reddit.com/r/HPC/comments/1plqhqu/package_installer_with_lmod_integration/
    - presentation by Victor moved to later meeting
- Matt may be leaving TACC soon, but Robert and him are committed to keep working on Lmod going forward (with some help from people at TACC)
- User Q&A
    - (Kenneth) consuming Lmod spider cache across Lmod versions
        - popped up in EESSI, see https://gitlab.com/eessi/support/-/issues/212
            - series of change in wake of EUM'25 resulted in changes to Lmod cache that don't work out well for older Lmod versions
            - each Lmod cache file has a version (but this hasn't been updated in a while)
            - there's a bug in older Lmod versions related to this
                - only relevant if you have `modulerc` files in your modules tree, aliases defined in there would not be picked up correctly
            - there's no real downside to using an old Lmod version and consuming it with a new Lmod version
                - new fields that got added to the Lmod cache can be missing (when a cache was created with old Lmod version)
- next meeting
    - Tue 10 Feb 2026 15:30 UTC