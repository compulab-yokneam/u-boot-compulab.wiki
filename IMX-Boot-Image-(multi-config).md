# Bootloader Build Manual

## Prerequisites
It is up to developers to prepare the host machine; it requires:

* [Setup Cross Compiler](https://github.com/compulab-yokneam/u-boot-compulab/wiki/Cross-Compiler)
* Install these packages:
```
sudo apt-get update
sudo apt-get install --yes swig python3-dev libssl-dev uuid-dev libgnutls28-dev
```

## Setup U-Boot environment

* WorkDir:
```
mkdir -p compulab-bootloader && cd compulab-bootloader
```

* Clone the source code:
```
git clone --branch u-boot-compulab_v2023.04-d1d8_d2d4-devel https://github.com/compulab-yokneam/u-boot-compulab.git
cd u-boot-compulab
```

* Set a CompuLab machine:

| Machine | Command Line |
|---|---|
|mcm-imx8pv2|export MACHINE=mcm-imx8pv2|

* Set a D[X] configuration value:

|D[X] config|Comand Line|Description|
|---|---|---|
|D1|export DRAM_CONF=d1.config|D1 support only
|D2|export DRAM_CONF=d2.config|D2 support only
|D4|export DRAM_CONF=d4.config|D4 support only
|D8|export DRAM_CONF=d8.config|D8 support only
|D1D2D4D8|export DRAM_CONF=d1.config d2.config d4.config d8.config|D1,D2,D4 and D8 support

## Create U-boot binary

* Apply the default machine config with its dram config:
```
make O=build ${MACHINE}_defconfig d0.config lpddr_mrr_probe.config ${DRAM_CONFIG}
```

* Build flash.bin file:
```
nice make -j`nproc` O=build flash.bin
```

* Create u-boot-initial-env file:
```
make O=build u-boot-initial-env
```

* Results
```
ls -al build/{flash.bin,u-boot-initial-env}
```