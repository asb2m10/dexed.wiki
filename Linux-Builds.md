# Linux builds
Building Dexed on linux should be straightforward if you have the right dependencies. Dexed source already comes with JUCE but JUCE dependencies needs to be installed.

On Debian, these packages needs to be installed:

```bash
$ sudo apt-get install freeglut3-dev g++ libasound2-dev libcurl4-openssl-dev            \
                     libfreetype6-dev libjack-jackd2-dev libx11-dev libxcomposite-dev \
                     libxcursor-dev libxinerama-dev libxrandr-dev mesa-common-dev
```

Then follow the build instructions on the project README.md file. On Linux, unless you provide a VST2 SDK path, the build will only generate a standalone build, no VST2 plugins.