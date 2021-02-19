## Install
#### 1. Clone from git (recommended)
```shell script
git clone https://github.com/pikarpov-LANL/Sapsan.git
cd Sapsan/
python setup.py install
```

For **GPU** enabled version change the last line to
```shell script
python setup_gpu.py install
```

#### 2. Install via pip (cpu-only)
```shell script
pip install sapsan
```

Note: make sure you are using the latest release version

## Run Examples

To make sure everything is alright and to familiarize yourself with the interface, please run an example
```shell script
jupyter notebook sapsan/examples/cnn_example.ipynb
```