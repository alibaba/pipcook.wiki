ModelEval 插件对模型的训练结果进行深入分析，以帮助您了解模型对测试集的表现如何。

```typescript
export interface EvaluateResult {
  [key: string]: any;
}

export interface ModelEvaluate extends FlowcookPlugin {
  (data: UniformSampleData | UniformSampleData[], model: FlowcookModel | FlowcookModel[], args?: ArgsType): Promise<EvaluateResult>
}
```

- 输入： 模型评估插件需要包含测试集的数据以及相应的训练过的模型
- 输出： 衡量指标和相应的衡量数值，我们不强要求数值的类型
