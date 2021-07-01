<p align="center">
  <img src="https://github.com/pikarpov-LANL/Sapsan/blob/images/docs/images/docker_logo2.png" alt="docker" width="700">
</p>

The best way to release your code along with the publication is through [Docker](https://www.docker.com/). This will ensure the reproducibility of your paper's results, making your methods easily accessible to the readers and general public.

While you can write and handle Docker containers in any fashion you want, Sapsan includes a ready-to-go template to make this process easier. Here are the steps in the Docker template:

1. Setup a virtual environment 
2. Install requirements (Sapsan)
3. Launch a Jupyter notebook to reproduce the results

That's it! Now there won't be any struggle or emails to you, the author, about the setup and configuration of your methods!

In order to make this work, we will need to set up a Dockerfile, build a container, and run it. The latter steps are combined into a Makefile. When it comes to publishing your Docker, share the Docker setup files for the container to be built on-site. In this article, we will first discuss the Docker setup and then the release options.

_Note: make sure Docker is installed on your machine as per [instructions](https://github.com/pikarpov-LANL/Sapsan/wiki/Installation#install-docker-optional)._

# Docker Setup
### Dockerfile

The [template](https://github.com/pikarpov-LANL/Sapsan/blob/images/Dockerfile) below is located in the root directory of Sapsan. Feel free to edit it to your likings, such as adding further packages to install outside of Sapsan, name of working directories and etc.

```shell script
FROM python:3.8.5-slim

# remember to expose the port your app will run on
EXPOSE 7654

ENV GIT_PYTHON_REFRESH=quiet
RUN pip install -U pip
RUN pip install sapsan

# copy the notebook and data into a directory of its own (so it isn't in the top-level dir)
COPY sapsan/examples/cnn_example.ipynb sapsan_docker_examples/
COPY sapsan/examples/data sapsan_docker_examples/data/
WORKDIR /sapsan_docker_examples

# run it!
 ENTRYPOINT ["jupyter", "notebook", "cnn_example.ipynb", "--port=7654", "--ip=0.0.0.0", "--allow-root", "--NotebookApp.token    =''", "--NotebookApp.password=''", "--no-browser"]
```

### Makefile to build and run the container
The [Makefile](https://github.com/pikarpov-LANL/Sapsan/blob/master/Makefile) is also located in the root directory of Sapsan. Instead of "sapsan-docker", change the name of the container to one of your liking.

```shell script
# to build and start the container 
build-container:
	@docker build . -t sapsan-docker

# to run existing the container created above
# (jupyter notebook will be started at --port==7654)
run-container:
	@docker run -p 7654:7654 sapsan-docker:latest
```

Thus, the user will need to type the following to build and run the Docker container:
```shell script
make build-container
make run-container
```

# Release Your Docker

### Provide the Setup Files

In order for someone to reproduce your results, you will need to provide:

1. Dockerfile
2. Makefile
3. Jupyter Notebook
4. Training Data

The virtual environment will be built from the ground up on the user's local machine. Besides the training data, the other files won't weigh anything. The only pre-requisite is to have the Docker installed, which can be done through `pip`.




