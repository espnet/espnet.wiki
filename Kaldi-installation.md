
## Related links
- Github: https://github.com/kaldi-asr/kaldi
- Documentation: https://kaldi-asr.org/
  - Downloading and installing Kaldi: https://kaldi-asr.org/doc/install.html
  - The build process (how Kaldi is compiled): https://kaldi-asr.org/doc/build_setup.html
- INSTALL: https://github.com/kaldi-asr/kaldi/blob/master/INSTALL

## Installation example in my environment
The following works for me (@kamo-naoyuki)

Kaldi's requirements:
- OS: Ubuntu, CentOS, etc. MacOSX, Windows, Cygwin
- GCC >= 4.7

My environment:
- CentOS Linux release 7.6.1810 (Core)
- gcc (GCC) 4.8.5 20150623 (Red Hat 4.8.5-36)
- GNU Make 3.82
- cmake version 2.8.12.2


1. Git clone kaldi

    ```bash
    git clone https://github.com/kaldi-asr/kaldi
    cd kaldi
    ```
1. Install tools

    ```bash
    tools
    make -j <NCPU>
    ```
    1. Select BLAS library from ATLAS, OpenBLAS, or MKL

    (In my several investigation) The speed order is MKL > OpenBLAS > ATLAS

    - OpenBLAS

    ```bash
    ./extras/install_openblas.sh
    ```
    - MKL (You need sudo privilege)

    ```bash
    sudo ./extras/install_openblas.sh
    ```
    - ATLAS (You need sudo privilege)

    ```bash
    # Ubuntu
    sudo apt-get install libatlas-base-dev
    ```

1. Compile Kaldi & install

    ```bash
    cd src
    # ESPnet uses only feature extractor, so you can disable CUDA
    ./configure --openblas-root=../tools/OpenBLAS/install --use-cuda=no
    # If you'll use CUDA
    # ./configure --openblas-root=../tools/OpenBLAS/install --cudatk-dir=/usr/local/cuda-10.0
    make -j clean depend; make -j <NCPU>
    ```