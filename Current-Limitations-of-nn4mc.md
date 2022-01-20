## nn4mc Limitations:

- Models need to be Keras `Sequential()` models
- Activations ought to be performed at the layer, not as a separate layer:

instead of:
```
...
model.add(Conv1D(....))
model.add(Activation('relu'))
```

do:

```
model.add(Conv1D(...., activation = 'relu'))
```

- 
