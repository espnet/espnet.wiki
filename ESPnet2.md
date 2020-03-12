(draft)

# ESPnet2

We are planning super major update, called `ESPnet2`, for the main modules and we'll port all features in current ESPnet to ESPNet2.

Now the status is still **under development**, so please be very careful to  use with understanding following cautions:

- There might be fatal bugs related to essential parts.
- We haven't achieved comparable results on each tasks yet.
   - Thus, the providing of the pretrained model is a long way off.


## Key points

- **Chainer free**
  - Discarding Chainer completely. 
  - The development of Chainer is stopped at v7: https://chainer.org/announcement/2019/12/05/released-v7.html
- **Kaldi free**
  - It's not mandatory to compile Kaldi.
  - We still support the features made by Kaldi optionally.
  - We still follow Kaldi style. i.e. depending on `utils/` of Kaldi.
- **Task class**
  - Common system for building training tools among each tasks, ASR, TTS, LM, etc. inspired by `Fairseq Task` idea.
  - We have too much duplication parts in python modules. One of the big purposes of ESPnet2 is providing common interface and enable to focus more on the unique parts of each tasks.
      - To build your own task in ESPnet2, only you have to do is just inheriting `AbsTask` class:
      ```python
      class NewTask(AbsTask):
          @classmethod
          def build_model(cls, args):
              ...
              return model
      ```
- **On the fly** feature extraction & text preprocessing for training
  - You don't need to create the features file before training, but just inputting wave data directly.
      - We support both raw wave inputting and extracted feature.
  - The preprocessing for Text, tokenization to characters, or sentencepieces, can be also applied in training time.  
- Distributed data-parallel training (Not enough tested)
   - Single node multi GPU training with `DistributedDataParallel` is also supported.
- New corpus format
   - Discarding JSON format for describing training corpus in espnet1 and instead of it, using `scp` file, which is a text file describing a pair of the sample id and the file path with space delimiter per lines.
   ```
   # e.g. wav.scp
   sample_id_A /data/path/foo.wav
   sample_id_B /data/path/bar.wav
   ```
   - Why do we discard JSON format?
       - A dict object generated from large JSON file requires much memory and it also takes much times to parse such large JSON file.
           - The reason why JSON needs much memory is that the byte size of deep structured dict object is very large in Python.
       - In addition, scp files are originally prepared in Kaldi, so we can directly input these file as it is without converting to the other format.
- New IO system
    ```bash
    % python -m  espnet2.bin.asr_train \
       --train_data_path_and_name_and_type=/some/path/wav.scp,speech,sound \
       --train_data_path_and_name_and_type=/some/path/token_int,text,text_int
    ```
    - The format: `--train_data_path_and_name_and_type=<file-path>,<key-name>,<file-format>`
    - `--train_data_path_and_name_and_type` can be repeated as you need.
    - "key-name" can be specified as any named and it indicates mini-batch which has each keys as dictionary:
    ```python
    # In training iteration
    batch = {"speech": ..., "text": ...}
    loss, stats, weight = model(**batch)
    ```
    - Though arbitrary dictionary can be created by this system, but each Tasks handles the specific name data for specific purpose. e.g. ASR Task requires `input` and `text` keys and each values are used for input data and target data respectively.

## TODO

- Specaugment
- Word LM
- Batch decoding
- Transducer