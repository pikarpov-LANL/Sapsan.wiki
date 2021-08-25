All estimators in Sapsan depend either on `torch_backend` or `sklearn_backend`, depending on the model architecture. Both backends have save and load functions.

Thus, no matter whether you are using included estimators or designing your own, you can call to save your model:

```python
model.save(path = {save_path})
```

For PyTorch, the states of the model and optimizer will be saved, along with the last epoch and loss in `{save_path}/model.pt`. The config parameters will be saved in `{save_path}/params.json`

For Sklearn, only the model itself will be saved, in `{save_path}/model.pt`

