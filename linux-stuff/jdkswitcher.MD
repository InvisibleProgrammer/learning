# install different java versions with maven


## installation
```bash
brew install maven
```

```bash
## remove the extra
brew uninstall --ignore-dependencies openjdk
brew install openjdk@21
brew install openjdk@25
```

## initialize: create symlink to java17

```bash
mkdir ~/programs
# ln -s /home/linuxbrew/.linuxbrew/Cellar/openjdk@25/25.0.5.1/ /home/invisibleprogrammer/programs/javahome
```

## add aliases to `.bashrc`

```bash
export JAVA_HOME=/home/invisibleprogrammer/programs/javahome
export PATH=$PATH:/home/invisibleprogrammer/programs/javahome/bin


function java21() {
    unlink /home/invisibleprogrammer/programs/javahome
    ln -s /home/linuxbrew/.linuxbrew/Cellar/openjdk@21/21.0.13.1/ /home/invisibleprogrammer/programs/javahome
}

function java25() {
    unlink /home/invisibleprogrammer/programs/javahome 
    ln -s /home/linuxbrew/.linuxbrew/Cellar/openjdk@25/25.0.5.1/ /home/invisibleprogrammer/programs/javahome
}
```

## use it and do not worry about java versions

```bash
➜  work java21
➜  work mvn -version
Apache Maven 3.10.1 (3afd8084b5629f80b97750906a719879ed4cd283)
Maven home: /home/linuxbrew/.linuxbrew/Cellar/maven/3.10.1/libexec
Java version: 21.0.13.1, vendor: Homebrew, runtime: /home/linuxbrew/.linuxbrew/Cellar/openjdk@21/21.0.13.1/libexec
Default locale: en_US, platform encoding: UTF-8, time zone: Europe/Budapest
OS name: "linux", version: "7.0.0-44-generic", arch: "amd64", family: "unix"
➜  work java -version
openjdk version "21.0.13.1" 2026-11-17
OpenJDK Runtime Environment Homebrew (build 21.0.13.1)
OpenJDK 64-Bit Server VM Homebrew (build 21.0.13.1, mixed mode, sharing)
➜  work 
```
