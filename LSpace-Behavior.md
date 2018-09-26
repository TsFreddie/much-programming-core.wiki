## Keycode
code: C8, ktm: 0

## Default behavior:
Default as Fn modifier with no layout applied.

## Possible explanation:
If a modifier bind for Fn has been set, the LSpace become Fn1 instead.

This maybe due to modifier bind (Fn/Fn1/Pn) default to 0, they probably meant to not swap anything. But the LSpace has a ktm code of 0, which make all of the modifier bind to LSpace where the Fn appears to be the prioritized key.

## Workaround:
Always set all modifier bind, even if all modifier bind set to the original modifier position. Then the LSpace will be released for remap.