### Command Line Interface

Another feature of the project is the command line interface (CLI). CLI allows users to create new projects leveraging structure and abstractions of ``sapsan`` providing unified interface of interaction with the experiments. Running single command 

sapsan create NAME_OF_PROJECT

will create module structure with predefined implementation examples, tests, and CI/CD process for GitHub, which will run tests on each commit, publish release drafts and publish to PyPi via GitHub releases. CI/CD processes implemented using GitHub Actions and can be found under .github directory within the newly created project. In order to enable publishing to PyPi on GitHub release use must specify pypi\_password variable under GitHub project Secrets section.

### Graphical User Interface

In the aim to provide a user-friendly experience, while attempting to not sacrifice too much on customizibility we have designed a GUI for \sapsan. By utilizing Streamlit \citep{streamlit2019}, a python library to build web applications, ``sapsan`` can be fully interacted in the browser running locally. A user can tweak the parameters, edit the portion of the code responsible for the ML model, perform a visual layer-by-layer analysis, train/validate, analyze the results, and more. A GUI walkthrough video is provided as additional materials under this submission.

Lastly, ``sapsan`` can be tried out in the demo-mode directly on the website.\footnote{\url{https://sapsan.app}} There, one has limited editing capabilities, but can explore the hyper-parameters and get the general understanding of what the framework is capable of. In addition, there can be found a demo of the 1D core-collapse supernova simulation that can be run live to further showcase the capabilities of our framework integration in a physical setting.



##### Graphical Interface
We've built a Sapsan configuration and running interface with Streamlit. In order to run it type in the following and follow the instructions - the interface will be opened in your browser.
```shell script
streamlit run examples/GUI/st_intro.py
```

##### Command Line Interface
Please run an example to make sure everything has been installed correctly. It is a jupyter notebook which can be found here:
```shell script
Sapsan/examples/cnn_example.ipynb
```
In order to get started on your own project, you can use the command-line-interface interface:
```shell script
sapsan create new_project
```