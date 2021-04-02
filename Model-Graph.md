## How to construct a graph of the model
A tutorial on how to produce a graph of your model (conventional and custom) is coming soon! In the meantime, please refer to sapsan.utils.plot.model_graph, found in the [API Reference](https://github.com/pikarpov-LANL/Sapsan/wiki/API-Reference).

## Limitations

Model must be a PyTorch, TensorFlow, or Keras-with-TensorFlow-backend model. Thus, if you are writing your own custom layers from scratch, then it is not possible to construct a model graph automatically using the method above (ex: can't construct a graph for PICAE, since physics-informed layers are not relaying on PyTorch).