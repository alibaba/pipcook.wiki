DataCollect 插件旨在帮助用户收集各种数据，并将数据以一种标准化的方式储存下来，供管道中后续插件使用。数据的来源可以是多样的，例如本地各种格式的文件和文件夹，网络下载的文件，数据库（或者odps）等 query 下来的数据。同时，此插件还应该支持将数据划分为不同的数据集，并将数据格式明确的透露出来。同时，此插件应该准确的输出关于数据本身的信息，例如每个 feature 的名字， feature 的类型，样本数量， 以及数据的所有相关的 meta 信息。
```typescript
export interface DataDescriptor {
  name: string;
  type: DataType;
  shape: number[];
  possibleValues?: string[] | number[];
  valueMap?: any;
}

export interface metaData {
  feature: DataDescriptor;
  label: DataDescriptor;
  trainSize?: number;
  validationSize?: number;
  testSize?: number;
}

export interface OriginSampleData {
  trainData: tf.data.Dataset<any>;
  validationData?: tf.data.Dataset<any>;
  testData?: tf.data.Dataset<any>;
  metaData: metaData;
}

export interface ArgsType {
  [key: string]: any;
}

export interface FlowcookPlugin {
  (): any;
}

export interface DataCollect extends FlowcookPlugin {
  (args?: ArgsType): Promise<OriginSampleData>; 
}
```

- 输入： DataCollect 不强制有输入的参数，原则上插件内部可以从任意来源和途径获取数据，并按照一定的原则划分为数据集和测试集。我们推荐指定数据来源的类型（例如是本地文件存储还是需要从网络下载），这样能帮助使用者更加清晰的配置。
- 输出： 输出为 tf 官方推荐的数据处理api tf.data.Dataset, 同时，我们输出数据的schema， 包含每个feature和label 的名称以及类型和shape
