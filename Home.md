Welcome to the downmem wiki!
[Todo]
1.support for atim pim (ATiM: Autotuning Tensor Programs for Processing-in-DRAM , https://arxiv.org/pdf/2412.19630, https://github.com/SNU-CODElab/atim);
2.support for cinm(A compilation infrastructure for heterogeneous compute in-memory and compute near-memory paradigms, https://arxiv.org/pdf/2301.07486, https://github.com/tud-ccc/Cinnamon)

[Problems that may be encountered during compilation and installation]
Problem 1: Failed to download using git clone https://github.com/llvm/llvm-project.git
Solution: Use a mirror for download: git clone https://mirrors.tuna.tsinghua.edu.cn/git/llvm-project.git

Problem 2: Encountered the error "is not a full path and was not found in the PATH." when compiling LLVM
Solution: Use the command cmake/rvupmem-toolchainbuild.sh /path/to/install /path/to/llvm-project [optional_host_compiler]. Here, /path/to/install and /path/to/llvm-project must be absolute paths, not relative paths.

Problem 3: Encountered the error: clang: error: unsupported option '-mcpu=' for target 'dpu-upmem-dpurte'
Solution: Modify the CMakeFiles.txt in the downmem top-level directory:

cd downmem;
Change option(DMM_UPMEM "upmem" ON) in CMakeFiles.txt to (DMM_UPMEM "upmem" OFF), which means compiling based on the RV instruction set.
[Steps to compile and run the downmem simulator]
Experimental environment: Ubuntu 22.04

Install dependencies: sudo apt-get install cmake ninja-build libelf-dev libomp-dev build-essential
Download downmem simulator source code: git clone https://github.com/benbii/downmem.git
Checkout specific commit: git checkout 58ae1116ff12e502995322d7ff47ecc2ce2ebdc8 // Fri Sep 26 15:50:20 2025, libdmm supports 2 IS in one compilation
Download compiler source code: git clone https://github.com/llvm/llvm-project.git // Due to network restrictions, domestic users may occasionally fail to download. You can use a domestic mirror instead: git clone https://mirrors.tuna.tsinghua.edu.cn/git/llvm-project.git
Modify the CMakeFiles.txt:
cd downmem;
Change option(DMM_UPMEM "upmem" ON) in CMakeFiles.txt to (DMM_UPMEM "upmem" OFF), which enables compilation based on the RV instruction set.
Run the RV compilation and execution script: ./cmake/rvupmem-toolchainbuild.sh /xxx/installed xxx/llvm-project // The first path is the installation path, and the second path is the llvm source code downloaded earlier. Both must be absolute paths. The running time is relatively long, and the steps are:
Compile llvm15;
Use llvm15 to compile llvm20;
Compile the rv runtime;
Use llvm20 to compile downmem;
Run the test case script.
[Document]
[1]Lv Z, Bu T, Yang Q. Fast, Transparent and Accurate Simulation of Thousand Processing-in-Memory Cores[C]//Proceedings of the Great Lakes Symposium on VLSI 2025. 2025: 29-34.
[2]Khan A A, Farzaneh H, Friebel K F A, et al. Cinm (cinnamon): A compilation infrastructure for heterogeneous compute in-memory and compute near-memory paradigms[C]//Proceedings of the 29th ACM International Conference on Architectural Support for Programming Languages and Operating Systems, Volume 4. 2024: 31-46.
[3]Shin Y, Kang D, Sung H. ATiM: Autotuning Tensor Programs for Processing-in-DRAM[C]//Proceedings of the 52nd Annual International Symposium on Computer Architecture. 2025: 899-915.