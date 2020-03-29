## Description

Once having a preprocessed dataset, the program can help you to easily divide it into three parts: training, validation, and testing sets. The training part is used to adapt the system to the dataset. The validation part is used for the evaluation during the training. The testing part is used for the final evaluation after the training. The command takes a single file  `tashkeela.txt` and converts it to three files: `tashkeela_train.txt`, `tashkeela_val.txt`, `tashkeela_test.txt`.


## Command

```
pipeline_diacritizer partition [-h] [--train-ratio TRAIN_RATIO] [--val-test-ratio VAL_TEST_RATIO]
                                    [--shuffle-every SHUFFLE_EVERY] dataset_file
```

* `dataset_file` specifies the path of the preprocessed dataset file.
* `--train-ratio` specifies the ratio of data that is held for the training. The default value is `0.9` which means that 90% of the data is reserved for the training.
* `--val-test-ratio` specifies the ratio of the validation data in the rest of the data that is not used for the training. The default value is `0.5` which means that 50% of the left data is used for the validation and the rest for the test.
* `--shuffle-every` specifies the number of sentences to accumulate in the buffer when reading the `dataset_file` before shuffling and writing them in the output file.