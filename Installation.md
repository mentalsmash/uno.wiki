# uno installation

* [Installation steps](#installation-steps)
* [System Dependencies](#system-dependencies)
* [RTI Connext DDS](#rti-connext-dds)
  * [Raspberry Pi Installation](#raspberry-pi-installation)
* [Docker](#docker)

## Installation steps

1. Install the required [system dependencies](#system-dependencies).

2. Install [RTI Connext DDS and connextdds-py](#rti-connext-dds).

3. Optionally, install [Docker](#docker).

4. Clone this repository:

   ```sh
   git clone https://github.com/mentalsmash/uno.git
   ```

5. Install **uno** and the `uvn` command with `pip`:

   ```sh
   pip install -e uno/
   ```

   You can omit the `-e` option if you don't plan on making changes to the
   source code, and don't need them to be automatically propagated to your
   environment. If you don't specify `-e`, you will need to reinstall **uno**
   every time you update the repository's clone.

## System Dependencies

**uno** supports any modern Linux system with access to Python 3.6+,
WireGuard and a few other dependecies, but it has only been tested on
Ubuntu 18.04+ so far.

The following system dependencies must be available:

- Python 3.6+ (with `pip`)
- GnuPG.
- WireGuard's kernel module, and the `wg` command line tools.
- Quagga's `zebra` and `ospfd` daemons.
- The `ip` command from iproute2.
- `dnsmasq` for DNS provisioning.
- `ping`, `traceroute`, and `dig` for testing the *UVN*.

All required dependencies can be installed on Ubuntu with:

```sh
apt install -y iproute2 \
               python3-pip \
               gpg \
               gnupg2 \
               wireguard-dkms \
               wireguard-tools \
               dnsmasq \
               quagga \
               iputils-ping \
               inetutils-traceroute \
               dnsutils
```

## RTI Connext DDS

**uno** relies on RTI Connext DDS 6 to exchange data between *agents*.

RTI Connext DDS and the [connextdds-py](https://github.com/rticommunity/connextdds-py) 
module must be manually installed on the target system before running the `uvn` command.

You can [request a free version of RTI Connext DDS from RTI](https://www.rti.com/free-trial).

With the downloaded packages at hand, follow [RTI's documentation to install them](https://community.rti.com/static/documentation/connext-dds/6.0.1/doc/manuals/connext_dds/getting_started/cpp98/before.html#installing-connext-dds), and configure `NDDSHOME` to point to the installation directory.

Once Connext is available on the sytem, clone and install [connextdds-py](https://github.com/rticommunity/connextdds-py). E.g. on a system using target `x64Linux4gcc7.3.0`:

```sh
pip install -U wheel \
               setuptools \
               cmake \
               patchelf-wrapper
git clone https://github.com/rticommunity/connextdds-py
cd connextdds-py
python configure.py x64Linux4gcc7.3.0
python install .
```

### Raspberry Pi Installation

Since `connextdds-py` fails to build natively on Raspberry Pi 3 because of memory
exhaustion, a docker container provided by [rticonnextdds-docker-crosscompile](https://github.com/asorbini/rticonnextdds-docker-crosscompile)
can be used to cross-compile a wheel archive using Qemu.

Once you have generated `rti-0.0.1-cp37-cp37m-linux_armv7l.whl`, copy it to
your Raspberry Pi, and install it with `pip`:

```sh
scp rti-0.0.1-cp37-cp37m-linux_armv7l.whl pi@myrpi:~/
ssh pi@myrpi
pip3 install rti-0.0.1-cp37-cp37m-linux_armv7.whl
```

Or, using the provided `install.sh` script, install wheel automatically along with **uno**:

```sh
scp rti-0.0.1-cp37-cp37m-linux_armv7l.whl pi@myrpi:~/
ssh pi@myrpi sh -c "curl -sSL https://raw.githubusercontent.com/mentalsmash/uno/master/bin/install.sh | sh"
```

## Docker

**uno** supports deploying *agents* inside a Docker container, and the `uvn`
command can be used to build a local image for this purpose.

Follow the [instructions on Docker's website](https://docs.docker.com/engine/install/)
for more information on how to install Docker

If a package is not available for your distro (e.g. if you are using Raspbian),
you can use the shell installation script:

```sh
curl -sSL https://get.docker.com | sh
```
