## Description

Once having a preprocessed dataset, the program can help you to easily divide it into 3 parts: training, validation, and testing sets. The training part is used to adapt the system to the dataset. The validation part is used for the evaluation during the training. The testing part is used for the final evaluation after the training.

## Command

```
pipeline_diacritizer partition [-h] [--train-ratio TRAIN_RATIO] [--val-test-ratio VAL_TEST_RATIO]
                                    [--shuffle-every SHUFFLE_EVERY] dataset_file
```