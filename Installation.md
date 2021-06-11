## Install Sapsan

#### 1. Install PyTorch (prerequisite)

Sapsan can be run on both cpu and gpu. Below are the requirements for each version
||||
| ------------- |-------------| -----|
| CPU | torch>=1.7.1       | torchvision>=0.8.2       |
| GPU | torch>=1.7.1+cu110 | torchvision>=0.8.2+cu110 |

Please follow the instructions on [PyTorch](https://pytorch.org/get-started/locally/) to install either version. CUDA>=11.0 can be installed directly with PyTorch as well.

#### 2. Clone from git (recommended)
```shell script
git clone https://github.com/pikarpov-LANL/Sapsan.git
cd Sapsan/
python setup.py install
```

#### OR Install via pip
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

<br/>

## Install through Docker

You can build a docker setup with the following:

```shell script
make build-container
```

this will create and run a container named `sapsan-docker`, launching a jupyter notebook at `localhost:7654`

If you want to run the container again, type:

```shell script
make run-container
```