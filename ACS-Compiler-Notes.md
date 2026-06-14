# ACS Compiler Notes

This project uses **zt-Bcc** as its ACS compiler.

## Why This Matters

`zt-bcc` is used here because it is more flexible for this codebase than relying on a plain ACS compiler setup.

In practice, that means the project expects a compiler workflow that can handle ACS code while also benefiting from the extended BCC-style behavior used by the project.

## What To Keep In Mind

- Do not assume the source was written only for plain `ACC` behavior.
- Do not assume every ACS file here is limited to the stricter feature set of older ACS-only compiler setups.
- If you port, edit, or rebuild project ACS, use `zt-bcc` so the compilation behavior matches the original project expectations.

## Practical Recommendation

If you are compiling or maintaining the ACS side of Shotgun Frenzy Plus, treat `zt-bcc` as the expected compiler unless you are deliberately testing another compiler.

Using a different compiler may produce compatibility issues, parsing differences, or missing behavior compared to the intended build setup.