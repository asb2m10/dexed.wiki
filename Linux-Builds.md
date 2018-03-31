# Linux builds
Building Dexed on linux should be straightforward if you have the right dependencies. Dexed source already comes with JUCE but JUCE dependencies needs to be installed.

On Debian, these packages needs to be installed:

```bash
$ sudo apt-get install freeglut3-dev g++ libasound2-dev libcurl4-openssl-dev            \
                     libfreetype6-dev libjack-jackd2-dev libx11-dev libxcomposite-dev \
                     libxcursor-dev libxinerama-dev libxrandr-dev mesa-common-dev
```

The [VST SDK](http://www.steinberg.net/en/company/developers.html) must also be downloaded.

## Buidling
Please note that the VST SDK is no longer required to build dexed.

```bash
cd Builds/Linux
make CONFIG=Release
install -Dm755 build/Dexed.so /usr/lib/vst/Dexed.so   
```
