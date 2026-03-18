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
git clone --branch u-boot-compulab_v2023.04-imx8mp https://github.com/compulab-yokneam/u-boot-compulab.git
cd u-boot-compulab
```

* Set a CompuLab machine:

| Machine | Command Line |
|---|---|
|ucm-imx8m-plus|export MACHINE=ucm-imx8m-plus|
|ucm-imx8m-plus (eval V2)|export MACHINE=ucm-imx8m-plus-sbev|
|mcm-imx8m-plus|export MACHINE=mcm-imx8m-plus|
|som-imx8m-plus|export MACHINE=som-imx8m-plus|
|iot-gate-imx8plus|export MACHINE=iot-gate-imx8plus|
|iotdin-imx8p|export MACHINE=iotdin-imx8p|

* Set a D[X] configuration value:

|D[X] config|Comand Line|Description|
|---|---|---|
|D1|export DRAM_CONF=d1d8|
|D2|export DRAM_CONF=d2|
|D4|export DRAM_CONF=d4|(default)
|D8|export DRAM_CONF=d1d8|

## Create U-boot binary

* Apply the default machine config with its dram config:
```
make O=build ${MACHINE}_defconfig ${DRAM_CONF}.config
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