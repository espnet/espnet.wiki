(draft)

# ESPnet2

We are planning super major update, called `ESPnet2` to port all features in current ESPnet to ESPNet2 with many refactorings. 

The developing status is still **under construction** yet, so please be very careful to  use with understanding following cautions:

- There might be fatal bugs related to essential parts.
- We haven't achieved comparable results to espnet1 on each tasks yet.

## Main changing from ESPnet1

- **Chainer free**
  - Discarding Chainer completely. 
  - The development of Chainer is stopped at v7: https://chainer.org/announcement/2019/12/05/released-v7.html
- **Kaldi free**
  - It's not mandatory to compile Kaldi.
  - We still support the features made by Kaldi optionally.
  - We still follow Kaldi style. i.e. depending on `utils/` of Kaldi.
- **On the fly** feature extraction & text preprocessing for training
  - You don't need to create the features file before training, but just inputting wave data directly.
      - We support both raw wave inputting and extracted feature.
  - The preprocessing for Text, tokenization to characters, or sentencepieces, can be also applied in training time.
- Discarding JSON format for describing training corpus in espnet1.
    - Why do we discard JSON format? Because a dict object generated from large JSON file requires much memory and it also takes much times to parse such large JSON file.
- Support distributed data-parallel training (Not enough tested)
   - Single node multi GPU training with `DistributedDataParallel` is also supported.

## Recipes using ESPnet2

You can find the new recipes in `egs2`:

```
espnet/   # Python modules of epsnet1
espnet2/  # Python modules of epsnet2
egs/      # espnet1 recipes
egs2/     # espnet2 recipes
```

The usage of recipes is **almost same** as that of ESPnet1.


1. Change directory to the base directory

    ```bash
    # e.g.
    cd egs2/an4/asr1/
    ```

    `an4` is tiny corpus and can be freely obtained, so it might be suitable for this tutorial.

    Note that all shell scripts are supposed to be executed in the same level directory, `egs2/*/asr1`, and they can't be used in other place.

    ```bash
    # Doesn't work
    cd egs2/an4/
    ./asr1/run.sh
    ```

    ```bash
    # Doesn't work
    cd egs2/an4/asr1/local/
    ./data.sh
    ```

1. Change the configuration

    ```
    egs2/an4/asr1/
      - conf/      # Configuration files for training, inference, etc.
      - scripts/   # Bash utilities of espnet2
      - pyscripts/ # Python utilities of espnet2
      - steps/     # Kaldi utilities
      - utils/     # Kaldi utilities
      - db.sh      # The directory path of each corpora
      - path.sh    # Setup script for environment variables
      - cmd.sh     # Configuration for your backend of job scheduler
      - run.sh     # Entry point
      - asr.sh     # Invoked by run.sh
    ```

    - At least, you need to modify `db.sh` for specifying your corpus. For example, you'll the recipe of `egs2/wsj`, you need to change the value of `WSJ0` and `WSJ1`.
        - Some corpus can be freely obtained from WEB and they are written as "downloads/" at the initial state. You can also change them to your corpus path if it's already downloaded.
    - `path.sh` is used to setup the environment for `run.sh`. Note that the Python interpreter used for ESPnet is not the current Python of your terminal, but it's the Python which was installed at `tools/`. Thus you need to source `path.sh` to use the Python.
    ```bash
    source path.sh
    python
    ```
    - `cmd.sh` is used for specifying the backend of JOB scheduler. If you don't have such system in your machine environment, you don't need to change anything about this file.

1. Run `run.sh`

    ```bash
    ./run.sh
    ```

    `run.sh` is an example script, which we often call as "recipe", to run all stages related to DNN experiments; data-preparation, training, and evaluation.


## Configuration for training
You can find the configuration files for DNN training in `conf/train_*.yaml`.

```bash
ls conf/
```

We rely on [ConfigArgParse](https://github.com/bw2/ConfigArgParse) for this configuration system. The configuration in yaml format has equivalent effect to the command line argument. e.g. The following two are equivalent:

```yaml
# config.yaml
foo: 3
bar: 4
```
```bash
python -m espnet2.bin.asr_train --config conf/config.yaml
python -m espnet2.bin.asr_train --foo 3 --bar 4
```

There are two ways to know the configurable parameters: `--help` and `--print_config`

```bash
# Show the command line option
python -m espnet2.bin.asr_train --help
# Show the all configuration in yaml format
python -m espnet2.bin.asr_train --print_config
```

Note that we always use `_` instead of `-` for the separation for option arguments to avoid confusing.

### Multi GPUs or distributed training
See: 

### About the mini-batch size and the number of GPUs

In ESPnet1, we support three type of mini-batch type:

- --batch-count seq
- --batch-count b
- --batch-count frame

For now, ESPnet2 supports only `seq` mode. Do as following to change the batch-size

```bash
# Change both of the batch_size for training and validation
python -m espnet2.bin.asr_train --batch_size 20
# Change the batch_size for validation
python -m espnet2.bin.asr_train --valid_batch_size 200
```

The behavior for batch-size when multi-GPU mode is **different from that of ESPNe1**.

- ESPNet1: The batch-size will be multiplied by the number of GPUs.
    ```bash
    python -m espnet.bin.asr_train --batch_size 10 --ngpu 2  # Actual batch_size is 20 and each GPU devices are assigned to 10
    ```
- ESPnet2: The batch-size is not changed regardless of the number of GPUs.
    - Therefore, you should more number of batch-size than the number of GPUs.
    ```bash
    python -m espnet.bin.asr_train --batch_size 10 --ngpu 2  # Actual batch_size is 10 and each GPU devices are assigned to 5
    ```



## Instruction for run.sh

We wraps all python commands in `run.sh` and you can also use the python command directly in your terminal, 
but basically we use `run.sh` for typical experiment. 
`run.sh` can handle some command line arguments without any modification.

### How to parse command line arguments in shell scripts? We use utils/parse_options.sh


## Task class

In ESpnet1, we have too many duplication parts in python modules. One of the big purposes of ESPnet2 is providing common interface and enable to focus more on the unique parts of each tasks.

`Task` class is a common system for building training tools among each tasks, ASR, TTS, LM, etc. inspired by `Fairseq Task` idea. To build your own task in ESPnet2, only you have to do is just inheriting `AbsTask` class:

```python
from espnet2.tasks.abs_task import AbsTask
class NewModel(torch.nn.Module):
    def forward(self, input, target):
        ...
        return loss, stats, weight

class NewTask(AbsTask):
    @classmethod
    def add_task_arguments(cls, parser):
        parser.add_arguments(...)
        ...

    @classmethod
    def build_model(cls, args):
        return NewModel(...)

if __name__ == "__main__":
    # Start training
    NewTask.main()
```

## New IO system
```bash
% python -m espnet2.bin.asr_train \
    --train_data_path_and_name_and_type=/some/path/wav.scp,speech,sound \
    --train_data_path_and_name_and_type=/some/path/token_int,text,text_int
```

- `--train_data_path_and_name_and_type` can be repeated as you need.


The argument of `--train_data_path_and_name_and_type` should be given as three values separated by comma, like `<file-path>,<key-name>,<file-format>`. 

"file-format" indicates the format of file specified by "file-path". The followings are examples of supported formats:

```
# format=npy
sample_id_a /some/path/a.npy
sample_id_b /some/path/b.npy
```

```
# format=sound
sample_id_a /some/path/a.flac
sample_id_b /some/path/a.wav
```

```
# format=kaldi_ark
sample_id_a /some/path/a.ark:1234
sample_id_b /some/path/a.ark:5678
```

```
# format=text_int
sample_id_a 10 2 4 4
sample_id_b 3 2 0 1 6 2
```

```
# format=text
sample_id_a hello
sample_id_b world
```

```
# format=hdf5
(just giving 1level-hdf5)
```

"key-name" can be specified as any named and it indicates mini-batch which has each keys as dictionary:

```python
# In training iteration
batch = {"speech": ..., "text": ...}
loss, stats, weight = model(**batch)
```

Where the `model` is exactly same as the model instance built by `Task.build_model()`. 

Though arbitrary dictionary can be created by this system, but each tasks assumes that the specific key are given for specific purpose. e.g. ASR Task requires `speech` and `text` keys and each values are used for input data and target data respectively. See again the methods of `Task` class: `required_data_names()` and `optional_data_names()`.

```python
class NewTask(AbsTask):
    @classmethod
    def required_data_names(cls, inference: bool = False):
        if not inference:
            retval = ("input", "target")
        else:
            retval = ("input",)
        return retval

    @classmethod
    def optional_data_names(cls, inference: bool = False):
        retval = ("auxially_feature",)
        return retval
```


`required_data_names()` determines the mandatory data names and `optional_data_names()` gives optional data.  It means that the other names is allowed to given by command line arguments.

```bash
# The following is expected argument
python -m espnet2.bin.asr_train \
    --train_data_path_and_name_and_type=filepath,input,sometype \
    --train_data_path_and_name_and_type=filepath,target,sometype \
    --train_data_path_and_name_and_type=filepath,auxially_feature,sometype
# The following raises an error
python -m espnet2.bin.asr_train \
    --train_data_path_and_name_and_type=filepath,unknown,sometype
```

Actually the intention of this system is just assertion check, so it may be unnecessary in some cases. If feel so, you can turn off this checking with `--allow_variable_data_keys true`.

```bash
# Ignore assertion check for data names
python -m espnet2.bin.asr_train \
   --train_data_path_and_name_and_type=filepath,unknown_name,sometype \
   --allow_variable_data_keys true
```


## TODO

- Specaugment
- Word LM
- Batch decoding
- Transducer