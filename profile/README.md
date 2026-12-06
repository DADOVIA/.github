# DADOVIA

**Dataset Archive for Data Operations, Validation, Inspection, and Assessment for your AI models.**

DADOVIA develops reusable algorithms and Python tools for researchers who build datasets to train and evaluate AI models. Our scope includes generating examples from first principles, deriving tasks from existing datasets, and documenting how each transformation changes the inputs, labels, and evaluation splits.

## Research approach

A benchmark should let another researcher answer three questions. Where did this example come from? Why is its label correct? What capability does its evaluation split actually test?

For a synthetic recall task, a generator can write a sequence of key-value pairs and ask for one value. An independent checker can read the finished sequence and recover that answer. For a derived dataset, the same workflow also needs a record of the source version, transformation, and permissions. Claims about model behavior, such as whether two tasks help each other during training, require measured experiments.

## Current work

The [shared Python library](https://github.com/darshdevlab/DAREVIA) provides deterministic seeds, dataset sharding, answer-checking callbacks, checksum manifests, and exact-duplicate audits. Its runnable example shows how to regenerate a dataset and verify the saved records.

Five planned benchmarks explore associative recall, hierarchical sequences, held-out model requirements, task interference, and compositional reasoning. They are under development. The library and benchmarks are intended for evaluating multiple model families.

## Contributors

| Contributor | Role |
| --- | --- |
| [Darsh Dave](https://github.com/darshdevlab) | Research contributor · PhD researcher |
| [Dr. Randheer Bagi](https://github.com/randheer-bagi) | Research contributor · PhD guide to Darsh Dave |
