<p align="center">
  <img src="https://github.com/pikarpov-LANL/Sapsan/blob/images/docs/images/docker_logo2.png" alt="docker" width="700">
</p>

The best way to release your code along with the publication is through [Docker](https://www.docker.com/). This will ensure the reproducibility of your paper's results, making your methods easily accessible to the readers and general public.

While you can write and handle Docker containers in any fashion you want, Sapsan includes a ready-to-go template to make this process easier. Here are the steps in the Docker template:

1. Setup a virtual environment 
2. Install requirements (Sapsan)
3. Launch a jupyter notebook to reproduce the results

That's it! Now there won't be any struggle or emails to you, the author, about the setup and configuration of your methods!

## Dockerfile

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

