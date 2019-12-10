# @pipcook/pipcook-plugins-image-detection-model-load

此模型将会加载一个基础的目标检测模型
<a name="klNlr"></a>
#### pipcook 插件类别：
Model Load
<a name="2y4n1"></a>
#### 参数

- modelName (string): 请指定一个在当前 pipeline 中唯一的一个模型名字，此名字主要是在如果多模型同时训练的 pipeline 中用于最后区分模型使用的
- optimizer(string|[tf.train.Optimizer](https://js.tensorflow.org/api/latest/#class:train.Optimizer))[可选]：默认为tf.train.rmspops(0.0005, 1e-7) tensorflowJs的优化器，有关优化器的更多信息，请[参考这里](https://js.tensorflow.org/api/latest/#Training-Optimizers)
- modelPath (string)[可选]: pipecook 模型id(您可以启动 pipcook board 查看模型们)，您可以指定加载本地一个模型参数，这模型参数可能来自于您之前训练的结果。


<a name="J1CAM"></a>
#### 例子

```typescript
const modelLoad = ModelLoad(imageDetectionModelLoad, {
  modelName: 'example-object-detection'
});
```

