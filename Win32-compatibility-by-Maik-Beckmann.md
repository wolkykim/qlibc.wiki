	

        NOTE: The topics are listed from important to less important.
        =============================================================
     
    Author:  <maik@myhost>
    Date: 2011-02-19 12:22:57 CET
     
     
    However, the content of the first topics already assume that CMake was
    picked over the autotools (see "Build System" blow), since I want to
    use the build system to be part of the solution.
     
    Table of Contents
    =================
    1 C99
    2 Unix specifics
    3 Build System
        3.1 Win32
            3.1.1 Autotools
            3.1.2 Visual Studio
            3.1.3 CMake
        3.2 Unices
            3.2.1 Autotools
            3.2.2 CMake
        3.3 Conclusion
     
     
    1 C99
    ~~~~~~
    qlibc uses C99, which is well support by gcc.  Unfortunately VS added
    support for it just recently in VS 2010.
     
    These are the solutions that came to my mind, where the list goes from
    worst to best.
     1. Always use custom C99 headers.
     2. Use custom C99 if the compiler doesn't provide them.
     3. If the compiler doesn't provide them, ask the developer for a
       include directory (Microsoft offers these headers in a svn repo,
       but they can only be used with their compiler) via a cmake hook:
       QLIBC_C99_USER_INCLUDE_DIR:PATH
     4. Same as 3., but add the option to use a set portable headers
        provided by qlibc itself (QLIBC_USE_CONTRIB_C99:BOOL). If qlibc is
        installed then these headers are put alongside with qlibc in
        include/qlibc/c99.
     
    2 Unix specifics
    ~~~~~~~~~~~~~~~~~
    Not all parts of qlibc will build on Win32, since some features
    headers are POSIX specific.
    fine.
     
    To make the remaining parts usable on Win32, foremost the containers,
    qlibc.h has to be altered.  Right now it contains the whole interface
    of what qlibc offers.  The different modules of qlibc should reside in
    their own header files and be included by qlibc.h, if available at the
    given platform, i.e.
      include/qlibc.h
      include/qlibc/containers.h
      include/qlibc/utilities.h
      include/qlibc/extensions.h
      include/qlibc/ipc.h
    The qlibc.h should have #defines which tell which modules are
    available.  We could either hard-code qlibc.h for posix and win32, or
    let the build system handle this.
     
    3 Build System
    ~~~~~~~~~~~~~~~
     
    3.1 Win32
    ==========
     
    3.1.1 Autotools
    ----------------
    While omnipresent on unices, the autotools and its bunch of dependencies
    have to be installed on win32. They also don't integrate well with
    VS (Visual Studio).
     
    3.1.2 Visual Studio
    --------------------
    Shipping VS files OTOH means shipping a set of these for
    each of the supported versions of VS.
     
    3.1.3 CMake
    ------------
    CMake is self contained (though arguable less powerful, i.e. it has
    no autoheader tool). It allows to generate VS files.  By VS files I
    mean projects files and one solution files, which bundles all projects
    to a session.  Each target (library, executable) is rendered to a VS
    project.  A developer can either use the solution to build and install
    qlibc or add the desired project, that CMake generated, to his own
    solution.
     
    3.2 Unices
    ===========
     
    3.2.1 Autotools
    ----------------
    The autotools are rock solid and prevent developers from doing
    boilerplate tasks as much as possible.  The downside is that its
    fairly difficult to make sense of m4 error messages and hence to debug
    problems.
     
    3.2.2 CMake
    ------------
    Much younger compared to the autotools and less powerful.  There is
    no autoheader feature and code bases that want to take advantage of platform
    specifics (Linux vs BSD vs OSX vs Solaris ...) have to hand write a
    lot of checks them self.  It's straight forward to do this, but still.
     
    Its error messages are far superior, already used by popular projects
    (KDE4) and can be considered stable.
     
    3.3 Conclusion
    ===============
    CMake is less convenient, but has good win32 support and is much easier to
    debug.  The win32 support is the main reason why I choose CMake over
    the autotools though.

