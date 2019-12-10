此插件用来训练一个模型，interface 提供一个训练模型基本参数的配置能力，但是这些参数不应该是必须的，允许插件开发者在插件内部定义其认为合适的超参数。

```typescript
export interface ModelTrain extends FlowcookPlugin {
  (data: UniformSampleData | UniformSampleData[], model: FlowcookModel | FlowcookModel[], args?: ArgsType): Promise<FlowcookModel>
}
```

输入：训练数据，加载的模型，训练有关的所有超参数<br />输出： 模型本身
