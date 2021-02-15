# Install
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

#### 2. Install via pip
```shell script
pip install sapsan
or
pip install sapsan=0.1.5-gpu
```
Note: replace the version number with the most up-to-date iteration.

# Run Examples

To make sure everything is alright and to familiarize yourself with the interface, please run an example
```shell script
jupyter notebook sapsan/examples/cnn_example.ipynb
```