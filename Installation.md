## Install Sapsan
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

<br/>

## Install Graphviz (Optional)
In order to create model graphs, Sapsan is using [graphviz](https://graphviz.org/). If you would like to utilize this functionality, then please install graphviz via:
```shell script
conda install graphviz
```
or
```shell script
sudo apt-get install graphviz
```