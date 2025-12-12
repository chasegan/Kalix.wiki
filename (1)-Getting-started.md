_Page status:_ ✅

# Start by getting the Kalix repository

1) Clone the Kalix repository
   * https://github.com/chasegan/Kalix
   * You can use git from your terminal or a git client. I highly recommend the git client [Fork](https://fork.dev/) (no affiliation). 
   * The repository contains both KalixIDE (Java project) and KalixCLI (Rust project).

# KalixIDE development
_The graphical user interface_

1) Set up the Java JDK: Download and install the Java Development Kit, JDK 23
   * https://www.oracle.com/au/java/technologies/downloads
   * Create a new system environmental variable called JAVA_PATH and set the value to the Java JDK installation folder. E.g. "C:\Program Files\Java\jdk-23" Even though java has been added to your PATH, Gradle looks specifically for JAVA_PATH so you still need to do it.
   * Note that KalixIDE will be upgraded to JDK 25 LTS once it has matured a bit.
2) Java IDE: Download the latest version of IntelliJ IDEA from JetBrains. 
   * https://www.jetbrains.com/idea/download/
3) Start IntelliJ and open the KalixIDE project, which is in the folder ./kalixide/ relative to the repository root.

# KalixCLI development
_The modelling engine_

1) Set up the Rust compiler: Download and install the Rust compiler
   * https://rust-lang.org/tools/install/
2) Rust IDE: Download the latest version of RustRover from JetBrains. 
   * https://www.jetbrains.com/rust/download/
3) Start RustRover and open the KalixCLI project, which is at the repository root.


# Release instructions

To Release a New Version
1. Edit VERSION file with new version (e.g., 0.2.0)
2. Sync Cargo.toml files with 
  `python update_version.py`
3. Build and verify
  `cargo build --release`
  `cd kalixide && ./gradlew build`
4. Commit and tag
  `git add -A && git commit -m "Release v0.2.0"`
  `git tag v0.2.0`