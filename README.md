# replacer machine
Rewrite/replacement automaton that works like this:

The program is an ordered list of rules. Each rule maps a constant substring (the "pattern") to a constant literal. The automaton tries matching each rule in order:
- if a rule matches, all non-overlapping occurrences of the pattern in the tape are replaced by the associated literal, then the tape is printed to `stdout`, then the rule-pointer is reset to `0` (`goto` first rule)
- if a rule doesn't match, the automaton tries the next rule
- if no more rules match (rule-pointer is out-of-bounds), the automaton halts

Notice that I said *"match"* not *"change"*. A rule can match even if it doesn't change the tape.

Notice that *duplicate patterns can change the behavior* of a machine, so they are not "keys" in a map. However, if 2 or more consecutive rules match the same pattern, only the 1st one in that chain can have an effect, all further dupes in the chain are effectively unreachable.

## Grammar
- "regex" is [POSIX Extended Regular Expression](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap09.html#tag_09_04)
- each line is either rule or comment, terminated by `\n` (POSIX format)
- comment matches regex `^\s*(#.*)?$` ([blank line](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_46) or hash prefix)
- rule matches regex `^([^=\n]*?)=(.*)$` where 1st capture-group is pattern and 2nd capture is replacement
- despite what the name suggests, "pattern" is a [fixed string](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/grep.html#:~:text=Treat%20each%20pattern%20specified%20as%20a%20string%20instead%20of%20a%20regular%20expression), not regex or glob or anything like those

This impl allows omitting "=" and final "\n", but I may change this in the future.

## Name
Please suggest names, this name is so bad 💀

## History
In 2024-2025, I had this same idea but with extra parameters:
- "sticky" mode (formerly named "reset"): On match, whether it jumps back to the 1st rule or continues.
- deterministic: When it finds duped patterns, whether to always try the rules in the "normal" order (1st to last) or jump to a random one

This impl is deterministic and non-sticky. If you want non-determinism, see [Thue](https://esolangs.org/wiki/Thue)

In 2026, I was working on allowing the program to specify which replacements to print, and which occurrences to replace. `<` to replace-first, `>` to replace-last, `@` to replace-all, `.` (like brainfuck) prefix to print. I abandoned the idea because I want to keep the lang and impl simple.

## LICENSE
[File at root](LICENSE) applies to whole repo (as usual), except [the Collatz example](./examples/collatz-radix11) which is licensed under `GPL-3.0-or-later`

## See also
- [Slashalash](https://esolangs.org/wiki////)
- [Replace](https://esolangs.org/wiki/Replace)
