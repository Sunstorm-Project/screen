# GNU Screen 5.0.1 on Solaris 7 SPARC

The released SSTscrn datastream installed under an alternate root on an emulated SPARCstation 4. Solaris pkgchk verified the installation, and the installed screen executable reported version 5.0.1. The alternate-root test supplied the Sunstorm runtime libraries through LD_LIBRARY_PATH and disabled package dependency checks.

With TERM set to vt100 and a private socket directory, Screen started a detached session. The session appeared in the output of `screen -ls`, and its child shell wrote the expected marker file. The session accepted `screen -S sunstorm-release -X quit`.
