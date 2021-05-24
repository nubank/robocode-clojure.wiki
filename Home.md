# Welcome to the robocode-clojure wiki

This wiki is home to additional documentation intended to complement the [README](https://github.com/JuntosFinanzas/robocode-clojure#readme).

## Installing Prerequisites on macOS

You must have a working installation of Clojure, Leiningen, and Robocode for
`robocode-clojure` to properly work. The following steps walk through how to
install these prerequisites from the command line on macOS.

0. [Install Homebrew](https://brew.sh/)
  ```
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
  ```

1. [Install Clojure](https://clojure.org/guides/getting_started)
  ```
  brew install clojure/tools/clojure
  ```
2. [Install Leiningen](https://leiningen.org/#install)
  ```
  brew install leiningen
  ```
3. [Install Robocode](https://robocode.sourceforge.io/)
  * Download the latest version of Robocode from
    [SourceForge](https://sourceforge.net/projects/robocode/files/robocode/)
  * **Note:** Replace `robocode-a.b.c.d-setup.jar` with the filename of the Robocode installer
    ```
    java -jar ~/Downloads/robocode-a.b.c.d-setup.jar
    ```

