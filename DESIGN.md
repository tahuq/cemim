# cemim design notes

These design notes explain why cemim keeps its zip64 check report sorted, small and free of runtime dependencies.

Goal: zip64 check for archives. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Entries with ../ in the name can write outside the target directory (zip slip), so this case is handled explicitly.
