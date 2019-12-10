此插件为数据接入插件，旨在将不同来源的数据 dataset 统一接入 Flowcook，并设置一定的准入规则。例如用户配置了多个 DataCollect 插件，此过程可以将多个数据集进行统一的处理并形成统一的数据集传入下游。同时，你可以在此插件中进行一定的数据验证，以确保数据接入质量。

```typescript
export interface statistic {
  metricName: string;
  metricValue: number;
}

export interface UniformSampleData extends OriginSampleData{
  trainData: tf.data.Dataset<{xs: tf.Tensor<any>, ys: tf.Tensor<any>}>;
  validationData?: tf.data.Dataset<{xs: tf.Tensor<any>, ys: tf.Tensor<any>}>;
  testData?: tf.data.Dataset<{xs: tf.Tensor<any>, ys: tf.Tensor<any>}>;
  dataStatistics?: statistic[];
  validationResult?: {
    result: boolean;
    message: string;
  }
}

export interface DataAccess extends FlowcookPlugin {
  (data: OriginSampleData | OriginSampleData[], args?: ArgsType): Promise<UniformSampleData>
}
```

- 输入：DataAccess 接受 DataCollect 的 输出结果，注意这里输入可以由多个 DataCollect 的输出组成（merge）， 所以此插件也同时负责将多个结果统一成一样的dataset
- 输出： 在 DataAccess 的输出基础上，此插件可选择性的进行数据集相关统计数据的计算和验证，例如对于图片数据，我们可以计算图片的平均值和方差和特征向量等，从而对数据集质量进行一个评估并输出
