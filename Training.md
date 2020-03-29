## Description

This step of training the system is essential when no weight files are available. The training will generate these files and change their content during its progress. The weights of the DL model are updated on the end of every iteration (epoch), and the structures of the n-gram models are saved only at the beginning of the training since the data don't change between the iterations.

## Command

```
pipeline_diacritizer train [-h] [--iterations ITERATIONS] [--weights-dir WEIGTHS_DIR]
                                [--early-stop EARLY_STOP]
                                --train-data TRAIN_DATA --val-data VAL_DATA
```

* `--train-data` indicates the path of the text file containing the training data as one diacritized sentence per line.
* `--val-data` indicates the path of the text file containing the validation data with the same format of the training data.
* `--iterations` indicates the maximum number of epochs (iterations) to be completed before stoping the training. The default value is `15`.
* `--early-stop` indicates the maximum number of epochs to wait when the model doesn't improve before stopping the training. The default value is `3`.
* `--weights-dir` indicates the subdirectory that will be used to store the weight files. The default value is a subdirectory in the current directory named `Tashkeela_params`.