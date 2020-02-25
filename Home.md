# Runtime

- Python3.7


# CLI

## tfrecordutil-csv2tfrecord

```bash
cat << EOT > sample.csv
a,b,c
1,a,3
2,b,4
EOT
tfrecordutil-csv2tfrecord sample.csv sample.tfrecord
```

# Snippets

## How to create TFRecord file from DataFrame

```python
import tensorflow as tf
import pandas as pd

import tfrecordutil

filename = 'test.tfrecord'
data = [{
    'k-int': i,
    'k-float': float(i),
    'k-str': str(i),
    'k-bytes': str(i).encode(),
    'k-bool': i%2 == 0,
} for i in range(0, 9)]
df = pd.DataFrame(data)
schema = tfrecordutil.create_example_schema(df)
dataset = tf.data.Dataset.from_tensor_slices(dict(df))
tfrecordutil.write_example_tfrecord(filename, dataset, schema)
```

## How to read TFRecord file

```python
filename = 'test.tfrecord'
schema = {
 'k-int': tf.int64,
 'k-float': tf.float32,
 'k-str': tf.string,
 'k-bytes': tf.string,
 'k-bool': tf.int64
}

dataset = tfrecordutil.read_example_tfrecord(filename, schema)
```