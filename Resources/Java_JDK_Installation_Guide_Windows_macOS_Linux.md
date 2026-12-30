# Java Development Kit (JDK) Installation and Setup Guide

A step-by-step guide to installing Java and configuring your computer to
compile and run Java programs on **Windows, macOS, and Linux**.

> **Important:** To write, compile, and run Java programs, install the
> **JDK (Java Development Kit)**. You do not need to install the JRE
> separately. The JDK includes the Java compiler (`javac`) and the Java
> runtime (`java`).
>
> **Recommended version:** Use a supported Long-Term Support (LTS) JDK,
> such as **JDK 25 LTS**, unless your course, college, or project
> specifically requires another version.

------------------------------------------------------------------------

## 1. What you need to install

-   **JDK:** Includes the Java compiler and tools needed to develop Java
    applications.
-   **Java compiler (`javac`):** Converts `.java` source files into
    `.class` bytecode files.
-   **Java launcher (`java`):** Runs compiled Java applications.

You can download a JDK from either of these trusted providers:

-   [Eclipse Temurin (Adoptium)
    downloads](https://adoptium.net/temurin/releases/) --- a popular
    OpenJDK distribution.
-   [Oracle Java
    downloads](https://www.oracle.com/java/technologies/downloads/) ---
    Oracle's JDK distribution.

The steps below use **Eclipse Temurin JDK 25** as the example. The setup
process is similar for other JDK distributions.

------------------------------------------------------------------------

# 2. Windows installation and setup

## Step 1: Download the JDK

1.  Open the [Eclipse Temurin downloads
    page](https://adoptium.net/temurin/releases/).
2.  Select:
    -   **Version:** 25 (or the version required by your
        course/project).
    -   **Operating System:** Windows.
    -   **Architecture:** Usually `x64` for most Intel/AMD Windows
        computers. Choose `aarch64` for ARM-based Windows devices.
    -   **Package Type:** JDK.
    -   **JVM:** HotSpot.
3.  Download the **`.msi` installer**.

## Step 2: Install the JDK

1.  Open the downloaded `.msi` file.
2.  Click **Next**.
3.  Accept the licence agreement if prompted.
4.  Keep the default installation location unless you have a reason to
    change it.
5.  If the installer offers options such as **Add to PATH** or **Set
    JAVA_HOME**, enable them.
6.  Click **Install** and allow the installer to finish.
7.  Click **Finish**.

> Installer options can vary slightly by release. If `JAVA_HOME` or
> `PATH` was not configured automatically, follow Step 3.

## Step 3: Configure `JAVA_HOME` and `Path` manually (if required)

1.  Press the **Windows key** and search for **Edit the system
    environment variables**.
2.  Open it, then click **Environment Variables**.
3.  Under **System variables**, click **New**.
4.  Enter:
    -   Variable name: `JAVA_HOME`
    -   Variable value: Your JDK installation folder, for example:
        `C:\Program Files\Eclipse Adoptium\jdk-25`
5.  Click **OK**.
6.  Under **System variables**, select `Path` and click **Edit**.
7.  Click **New** and add: `%JAVA_HOME%\bin`
8.  Click **OK** on all open dialogs.
9.  Close and reopen Command Prompt or PowerShell so the updated
    environment variables are loaded.

**Important:** The `JAVA_HOME` value must point to the JDK folder
itself, not its `bin` folder. Your actual folder name may differ. Use
the folder that was created on your computer.

## Step 4: Verify the installation

1.  Open **Command Prompt** or **PowerShell**.
2.  Run:

``` bash
java -version
```

3.  Then run:

``` bash
javac -version
```

Both commands should display a version number. If `java` works but
`javac` is not recognized, the JDK's `bin` folder is probably missing
from `Path`.

## Step 5: Create and run your first Java program

1.  Create a folder, for example `JavaPractice`.
2.  Open Notepad or a code editor.
3.  Type this program:

``` java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, Java!");
    }
}
```

4.  Save the file as **`HelloWorld.java`** inside `JavaPractice`.
    -   In Notepad, select **Save as type: All Files**.
    -   Make sure the filename is not accidentally saved as
        `HelloWorld.java.txt`.
5.  Open Command Prompt or PowerShell.
6.  Move to the folder. Example:

``` bash
cd Desktop\JavaPractice
```

7.  Compile the program:

``` bash
javac HelloWorld.java
```

8.  Run the program:

``` bash
java HelloWorld
```

Expected output:

``` text
Hello, Java!
```

------------------------------------------------------------------------

# 3. macOS installation and setup

## Step 1: Check your Mac's processor type

1.  Click the Apple menu.
2.  Select **About This Mac**.
3.  Check the chip or processor:
    -   **Apple M-series** (M1, M2, M3, M4, etc.): choose `aarch64` /
        `ARM64`.
    -   **Intel:** choose `x64` / `x86_64`.

## Step 2: Download the JDK

1.  Open the [Eclipse Temurin downloads
    page](https://adoptium.net/temurin/releases/).
2.  Select:
    -   **Version:** 25 (or the version required by your
        course/project).
    -   **Operating System:** macOS.
    -   **Architecture:** `aarch64` for Apple Silicon, or `x64` for
        Intel.
    -   **Package Type:** JDK.
    -   **JVM:** HotSpot.
3.  Download the **`.pkg` installer**.

## Step 3: Install the JDK

1.  Open the downloaded `.pkg` file.
2.  Follow the installation wizard.
3.  Continue through the prompts and enter your Mac password if
    requested.
4.  Wait for the installation to complete.

## Step 4: Verify the installation

1.  Open **Terminal**. You can find it using Spotlight Search
    (`Command + Space`, then type `Terminal`).
2.  Run:

``` bash
java -version
```

3.  Run:

``` bash
javac -version
```

Both commands should display a version number.

## Step 5: Check `JAVA_HOME` (if needed)

macOS usually registers installed JDKs automatically. To display the
Java home path, run:

``` bash
/usr/libexec/java_home
```

To set `JAVA_HOME` for your current Terminal session, run:

``` bash
export JAVA_HOME=$(/usr/libexec/java_home)
```

To make this setting persistent for the default Zsh shell:

1.  Open the shell configuration file:

``` bash
nano ~/.zshrc
```

2.  Add this line at the end:

``` bash
export JAVA_HOME=$(/usr/libexec/java_home)
```

3.  Save and exit:
    -   Press `Control + O`, then `Enter`.
    -   Press `Control + X`.
4.  Reload the configuration:

``` bash
source ~/.zshrc
```

5.  Check the value:

``` bash
echo $JAVA_HOME
```

If you use Bash instead of Zsh, put the export line in the appropriate
Bash startup file, such as `~/.bash_profile`.

## Step 6: Create and run your first Java program

1.  Create a practice folder:

``` bash
mkdir -p ~/JavaPractice
cd ~/JavaPractice
```

2.  Create the source file:

``` bash
nano HelloWorld.java
```

3.  Enter this code:

``` java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, Java!");
    }
}
```

4.  Save and exit Nano using `Control + O`, `Enter`, then `Control + X`.
5.  Compile:

``` bash
javac HelloWorld.java
```

6.  Run:

``` bash
java HelloWorld
```

Expected output:

``` text
Hello, Java!
```

------------------------------------------------------------------------

# 4. Linux installation and setup

The commands below are for common Linux distributions. Use the section
that matches your distribution.

## Option A: Ubuntu / Debian / Linux Mint

### Step 1: Update package information

Open Terminal and run:

``` bash
sudo apt update
```

### Step 2: Install the JDK

If your distribution's repositories provide OpenJDK 25:

``` bash
sudo apt install openjdk-25-jdk
```

If that package is unavailable, check which JDK versions your
repositories offer:

``` bash
apt search openjdk
```

Then install an available supported JDK package. For example, on systems
offering OpenJDK 21:

``` bash
sudo apt install openjdk-21-jdk
```

### Step 3: Verify the installation

``` bash
java -version
```

``` bash
javac -version
```

### Step 4: Configure `JAVA_HOME` (if needed)

Find the actual Java executable location:

``` bash
readlink -f "$(which javac)"
```

For a typical Ubuntu/Debian OpenJDK installation, the JDK home is often
`/usr/lib/jvm/java-25-openjdk-amd64`, but the directory depends on the
installed version and CPU architecture.

You can set `JAVA_HOME` for the current Terminal session using the path
that matches your installation:

``` bash
export JAVA_HOME=/usr/lib/jvm/java-25-openjdk-amd64
export PATH="$JAVA_HOME/bin:$PATH"
```

To make it persistent for Bash:

``` bash
nano ~/.bashrc
```

Add the two `export` lines above at the end of the file. Save with
`Control + O`, `Enter`, then exit with `Control + X`. Apply the changes:

``` bash
source ~/.bashrc
```

Check:

``` bash
echo $JAVA_HOME
```

**Note:** Replace the example directory with the actual JDK directory on
your computer. You can list installed JDK folders with:

``` bash
ls /usr/lib/jvm
```

## Option B: Fedora

1.  Open Terminal.
2.  Install the JDK package available in your Fedora repositories. For
    example:

``` bash
sudo dnf install java-25-openjdk-devel
```

3.  If that exact package is unavailable, search for available versions:

``` bash
dnf search openjdk
```

4.  Verify:

``` bash
java -version
javac -version
```

The `-devel` package is important because it provides development tools
such as the Java compiler.

## Option C: Arch Linux / Manjaro

1.  Open Terminal.
2.  Update the package database and system:

``` bash
sudo pacman -Syu
```

3.  Search for available OpenJDK packages:

``` bash
pacman -Ss openjdk
```

4.  Install the JDK package available for your system. For example:

``` bash
sudo pacman -S jdk-openjdk
```

5.  Verify:

``` bash
java -version
javac -version
```

## Step 5: Create and run your first Java program on Linux

1.  Create a practice folder:

``` bash
mkdir -p ~/JavaPractice
cd ~/JavaPractice
```

2.  Create the source file:

``` bash
nano HelloWorld.java
```

3.  Enter:

``` java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, Java!");
    }
}
```

4.  Save with `Control + O`, press `Enter`, and exit with `Control + X`.
5.  Compile:

``` bash
javac HelloWorld.java
```

6.  Run:

``` bash
java HelloWorld
```

Expected output:

``` text
Hello, Java!
```

------------------------------------------------------------------------

# 5. Understanding the Java compile-and-run process

When you execute these commands:

``` bash
javac HelloWorld.java
java HelloWorld
```

The process is:

1.  You write Java source code in a `.java` file.
2.  `javac` compiles the source code.
3.  The compiler generates a `.class` file containing Java bytecode.
4.  The `java` command starts the Java Virtual Machine (JVM) and runs
    the class.

Example:

``` text
HelloWorld.java
      |
      | javac HelloWorld.java
      v
HelloWorld.class
      |
      | java HelloWorld
      v
Program Output
```

**Remember:** - Use `javac` to compile. - Use `java` to run. - Do not
add `.java` or `.class` after the class name in the `java` command.

------------------------------------------------------------------------

# 6. Common problems and solutions

## Problem 1: `java is not recognized` (Windows) or `java: command not found` (macOS/Linux)

**Possible reason:** Java is not installed correctly, or the JDK's `bin`
directory is not in `Path`.

**Solution:** 1. Confirm that the JDK is installed. 2. Confirm that the
JDK's `bin` directory is included in `Path`. 3. On Windows, close and
reopen the terminal after changing environment variables. 4. On
macOS/Linux, open a new terminal or reload the relevant shell
configuration.

## Problem 2: `javac is not recognized` or `javac: command not found`

**Possible reason:** Only a Java runtime is available, or the JDK's
`bin` directory is missing from `Path`.

**Solution:** Install a full **JDK**, not only a runtime, and ensure its
`bin` directory is on `Path`.

## Problem 3: `Could not find or load main class`

**Possible reasons:** - You are running the command from the wrong
directory. - The class name is incorrect. - The class has not been
compiled successfully.

**Solution:** 1. Move to the directory containing the `.class` file. 2.
Check the exact class name and capitalization. 3. Compile again using
`javac HelloWorld.java`. 4. Run using `java HelloWorld`.

## Problem 4: `class HelloWorld is public, should be declared in a file named HelloWorld.java`

**Reason:** A public Java class name must match its filename, including
capitalization.

**Solution:** Save the code in a file named exactly `HelloWorld.java`.

## Problem 5: Multiple Java versions are installed

You may have more than one JDK installed. Check the active versions:

**Windows:**

``` bash
where java
where javac
java -version
javac -version
```

**macOS/Linux:**

``` bash
which java
which javac
java -version
javac -version
```

On Ubuntu/Debian, you can also inspect and select installed Java
alternatives:

``` bash
sudo update-alternatives --config java
sudo update-alternatives --config javac
```

------------------------------------------------------------------------

# 7. Useful Java commands

  Command                 Purpose
  ----------------------- ------------------------------------------------
  `java -version`         Displays the Java runtime version
  `javac -version`        Displays the Java compiler version
  `javac FileName.java`   Compiles a Java source file
  `java ClassName`        Runs a compiled Java class
  `java --list-modules`   Lists available Java modules
  `echo %JAVA_HOME%`      Displays `JAVA_HOME` on Windows Command Prompt
  `echo $JAVA_HOME`       Displays `JAVA_HOME` on macOS/Linux
  `where java`            Finds Java executable paths on Windows
  `which java`            Finds the Java executable path on macOS/Linux

------------------------------------------------------------------------

# 8. Final installation checklist

Before starting Java programming, confirm the following:

-   [ ] A JDK is installed.
-   [ ] `java -version` works.
-   [ ] `javac -version` works.
-   [ ] `JAVA_HOME` is configured if your tools or project require it.
-   [ ] The JDK `bin` directory is available through `Path`.
-   [ ] `HelloWorld.java` compiles successfully.
-   [ ] `java HelloWorld` displays `Hello, Java!`.

If all these checks pass, your computer is ready for Java development!

------------------------------------------------------------------------

## Official download and reference links

-   [Eclipse Temurin JDK
    downloads](https://adoptium.net/temurin/releases/)
-   [Oracle Java
    downloads](https://www.oracle.com/java/technologies/downloads/)
-   [Oracle Java documentation](https://docs.oracle.com/en/java/)
-   [OpenJDK](https://openjdk.org/)

**Final tip:** If you are following a college or training course, always
use the Java version specified by your instructor or project. Otherwise,
choose a currently supported LTS JDK.
