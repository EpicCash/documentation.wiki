# About the mining

Miners are responsible for processing the transactions in the blockchain. When a batch of transactions is processed, the first one responsible for processing it gains a reward and the fees on those transactions. That involves both computing power and luck.
There are three algorithms that help produce the blocks.

Mining can be done using these algorithms:

## RandomX

RandomX is a Proof-of-Work (PoW) algorithm optimized for general-purpose **CPUs**. It uses randomized program executions with several memory-hard techniques to achieve the following goals:
- Prevention of the development of single-chip ASICs;
- Minimize the efficiency advantage of specialized hardware over general purpose CPUs.

Mining Epic with CPUs requires a contiguous allocation of 2 GB of physical RAM, 16 KB of L1 cache, 256 KB of L2 cache, and 2 MB of L3 cache per mining thread. Windows 10 devices require 8 GB or more RAM.

## ProgPow

**Programmatic Proof-of-Work (ProgPow)** is an algorithm that depends on memory bandwidth and core computation of randomized math sequences, which take advantage of many of a **GPU’s** computing features and thereby efficiently capture the total energy cost of the hardware. As ProgPow is specifically designed to take full advantage of commodity GPUs, it is both difficult and expensive to achieve significantly higher efficiencies through specialized hardware.

## Cuckoo (CuckAToo31+)

CuckAToo31+ is an ASIC friendly permutation of the Cuckoo Cycle algorithm developed by Dutch computer scientist, John Tromp. A relative of the ASIC resistant CuckARoo29, CuckAToo31+ generates random bipartite graphs and presents miners with the task of finding a loop of given length ‘N’ passing through the vertices of that graph.

This is a memory bound task, meaning the solution time is bound by memory bandwidth rather than raw processor or GPU speed. As a result, the Cuckoo Cycle algorithms produce less heat and consume significantly less energy than traditional PoW algorithms. The ASIC friendly CuckAToo31+ allows efficiency improvements over GPUs by using hundreds of MB of SRAM while remaining bottlenecked by memory I/O. Although, CuckAToo is intended to be mined by ASICs in the future, it can also be mined well using 11GB+ GPUs.

# Installation

To mine, you need Epic wallet, server, and miner (and OpenCL miner for GPU mining).

1. Download the latest Windows files as separate zip files or packaged zip file here: https://epic.tech/downloads/
2. Extract the files to a convenient location such as C:\Program Files\Epic.

## Dependencies

If you are planning to mine using GPU (ProgPow and CuckAToo31+), there are two possible ways, mine with [OPENCL](https://en.wikipedia.org/wiki/OpenCL) or [CUDA](https://en.wikipedia.org/wiki/CUDA). The main difference between CUDA and OpenCL is that CUDA is a proprietary framework created by Nvidia (working only with NVIDIA GPUs) and OpenCL is open source (working with AMD GPUs, NVIDIA GPUs and a series of other hardware). The general consensus is that if you have NVIDIA GPUs (that supports both CUDA and OpenCL), go with CUDA as it will generate better performance results. More information regarding this can be found [here](https://create.pro/blog/opencl-vs-cuda/)

### Dependencies - OPENCL

If you want to mine using OPENCL, you have to install it first. In Debian-based distributions (Debian, Ubuntu, Mint, etc.), to install the it just run the following command in the terminal:

```
sudo apt install ocl-icd-opencl-dev
```

### Dependencies - CUDA

If you want to mine using CUDA (which requires an NVIDIA GPU), make sure that you have the latest NVIDIA drivers installed. Besides that, you will need to have the Cuda toolkit 9+ installed (you can check if you have it installed by executing the command in the terminal: nvcc –version).

# Configuring your epic-miner

To configure your miner, open the `epic-miner.toml` in the folder `/etc/` with your text editor. The following terminal command shows how to open this file with the vim editor.

```
sudo vim /etc/epic-miner.toml
```

With the `epic-miner.toml` opened, find the line:

```
algorithm = "ProgPow"
```

Changing this line you can change what algorithm you are going to use for mining. There are 3 possible choices: ProgPow, RandomX, Cuckoo.

## Additional configuration: ProgPow

If you are going to mine with ProgPow, you will need to set some additional parameters in the `epic-miner.toml`. Open the `epic-miner.toml` with your preferred text editor and find the following line:

```
[[mining.gpu_config]]
device = 0
driver = 2
```

The device parameter sets your GPU ID if you have multiple GPUS, if you only have one, leave it with the value of 0. You may want to use device numbers in the same PCI Bus ID enumeration order as used by non-CUDA programs. To do this set the **CUDA_​DEVICE_​ORDER** environment variable to **PCI_BUS_ID** in your shell. The default value of this variable is FASTEST_FIRST. More info on this can be found [here](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#env-vars). Note that this is available only in CUDA 7 and later.

## Multi-GPU Mining

If you want to mine using multiple GPUs just copy and paste the lines shown in the section Additional configuration: ProgPow, changing the device parameter to match your GPUs ID and the type of driver that will be used in each one with the parameter driver. Following there is an example of how to mine with the 2 GPUs (NVIDIA) using CUDA:

```
[[mining.gpu_config]]
device = 0
driver = 1

[[mining.gpu_config]]
device = 1
driver = 1
```

## Additional configuration: RandomX

If you are going to mine with RandomX, you will need to set some additional parameters in the `epic-miner.toml`. Open the `epic-miner.toml` with your preferred text editor and find the following lines:

```
[mining.randomx_config]
threads = 1
jit = false
large_pages = false
hard_aes = false
```

You can specify the desired number of threads used by the RandomX algorithm by setting its value in the variable threads.
Check the [RandomX design](https://github.com/tevador/RandomX/blob/master/doc/design.md) in order to have a clear understanding about the value of the variables above.
After you finish all your modification, save and close the file.

## Additional configuration: Cuckoo

If you are going to mine with Cuckoo, you will need to set some additional parameters in the `epic-miner.toml`. Open the `epic-miner.toml` with your preferred text editor and find the following lines:

```
[[mining.miner_plugin_config]]
plugin_name = "cuckatoo_lean_cpu_compat_31"
[mining.miner_plugin_config.parameters]
nthreads = 4
```

In `plugin_name` you can specify what type of cuckoo algorithm you will be using. *The cuckaroo_29 is being deprecated, so the miner will not work if you use any of its variants (cuckaroo_cpu_avx2_29, cuckaroo_cpu_compat_29)*. To get all plugins available, execute the following command in the terminal:

```
ls /opt/epic-miner/bin/plugins
```

You will get something like this as output:

```
cuckaroo_cpu_avx2_19.cuckooplugin    cuckatoo_lean_cpu_avx2_31.cuckooplugin    cuckatoo_mean_cpu_avx2_31.cuckooplugin
cuckaroo_cpu_compat_19.cuckooplugin  cuckatoo_lean_cpu_compat_19.cuckooplugin  cuckatoo_mean_cpu_compat_19.cuckooplugin
cuckatoo_mean_cpu_avx2_19.cuckooplugin cuckatoo_lean_cpu_compat_31.cuckooplugin  cuckatoo_mean_cpu_compat_31.cuckooplugin
```

Then, just put the desired plugin name without .cuckooplugin extension in the `plugin_name` variable.

You can also specify the number of threads that a plugin will use in the variable `nthreads`.

After you finish all your modifications, save and close the file.

If you want more details about the cuckoo plugins, there are more examples of how to use the cuckoo plugins in the `epic-miner.toml`.

# Runing the miner

Once the [epic server is running](https://github.com/EpicCash/documentation/wiki/Running-the-server) and your [wallet is listening](https://github.com/EpicCash/documentation/wiki/Running-the-wallet#running-the-wallet-api), to execute the epic-miner open a new terminal window and execute the following command:

```
epic-miner
```