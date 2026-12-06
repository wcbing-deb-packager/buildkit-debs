自行打包的 [BuildKit](https://github.com/containerd/buildkit)，适用于基于 Debian 的发行版。

Self-packaged [BuildKit](https://github.com/containerd/buildkit), suitable for Debian-based distro.


## Usage/用法

### 直接下载 .deb 文件

直接从 [Releases](https://github.com/wcbing-deb-packager/buildkit-debs/releases) 下载 .deb 文件。

### 添加 apt 仓库

```sh
echo "Types: deb
URIs: https://github.com/wcbing-deb-packager/buildkit-debs/releases/latest/download/
Suites: ./
Trusted: yes" | sudo tee /etc/apt/sources.list.d/buildkit.sources
sudo apt update
sudo apt install buildkit
```