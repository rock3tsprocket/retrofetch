# retrofetch

This is just some fetch program written in POSIX shell that I made a
while ago and just extended to support CPU detection, it's not very
informative, nor does it support any platforms other than Linux, nor
do I think its code is clean, but I'm still publishing this onto the
internet because why not

`retrofetch` has almost no dependencies, other than some standard POSIX
utilities (a Bourne shell, `uname`, `grep`, `cut`, `head`, `tail`, `awk`, `bc`,
`sed`, and `hostname`) and an optional dependency on `pciutils` on Linux for GPU
detection, however it only supports detecting system specs on Linux for now.
