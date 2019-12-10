ModelLoad 插件是用来加载模型的，由于 js 和 python 的差别，tfjs 使用 json 文件来保存模型数据，而 tfpy 使用 protobuf (Tensorflow SavedModel, Frozen Model等)，keras 使用.h5 保存。在预训练模型时，为了保证模型格式统一并且能被正确的加载，我们使用 ModelLoader 插件来处理。值得注意是，ModelLoad 应该还允许从 Escher 之前训练过的模型中加载

```typescript
export interface ModelLoadAndSaveFunction {
  (modelPath: string): any
}

export interface FlowcookModel {
  model: any;
  type: string;
  metrics?: any;
  inputShape?: number[];
  inputType: string;
  outputShape?: number[];
  outputType: string;
  history?: tf.History;
  save: ModelLoadAndSaveFunction;
  predict: any;
  modelName: string;
}

export interface ModelLoadArgsType extends ArgsType {
  modelPath: string;
}

export interface ModelLoad extends FlowcookPlugin {
  (data: UniformSampleData | UniformSampleData[], args?: ModelLoadArgsType): Promise<FlowcookModel>
}
```

- 输入：模型加载的相关参数，包括是本地模型还是需要从网上下载，模型的路径，模型的格式等
- 输出：EscherModel, 包含LayersModel 类型的模型，此类型为 tf.Model() 和 tf.sequential() 的共同抽象父类
