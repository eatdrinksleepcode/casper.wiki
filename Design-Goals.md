###Why _Another_ Build Tool?###

The last several years have seen a number of .NET task runners being developed. Some of the most well known are [Cake](https://github.com/cake-build/cake), [Fake](https://github.com/fsharp/FAKE), and [PSake](https://github.com/psake/psake). Although they are all generic task runners, they are all geared towards performing build-related tasks; and they all provide certain advantages over [MSBuild](https://github.com/Microsoft/msbuild), which has been the standard "task runner" / build tool for .NET since its release in 2005. So if these other tools already exist, why do we need another one?

###MSBuild###

All of the existing build tools for .NET ultimately delegate the responsibility for the actual compilation to MSBuild. This means that they are still dependent on the MSBuild tool chain, including *proj files, which in turn means that the build script is essentially divided into the MSBuild and non-MSBuild components. This is undesirable for many reasons.

Casper will ultimately __not delegate to MSBuild for compilation__ (or any other build tasks). This is a significant undertaking, given that so much of the .NET tooling is bound up in MSBuild. But the benefits justify the effort.