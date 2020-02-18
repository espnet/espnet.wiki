
## Related links
- Github: https://github.com/kaldi-asr/kaldi
- Documentation: https://kaldi-asr.org/
  - Downloading and installing Kaldi: https://kaldi-asr.org/doc/install.html
  - The build process (how Kaldi is compiled): https://kaldi-asr.org/doc/build_setup.html
- INSTALL: https://github.com/kaldi-asr/kaldi/blob/master/INSTALL

## Installation example in my environment
The following works for me (@kamo-naoyuki)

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
1. Install tool

    ```bash
    tools
    make -j
    ```
    1. Select BLAS library from ATLAS, OpenBLAS, or MKL

    ```bash
    ./extras/install_openblas.sh
    ```

1. Compile kaldi & install

    ```bash
    cd src
    ./configure --openblas-root=../tools/OpenBLAS/install
    make -j
    ```