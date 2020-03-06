(draft)

# ESPnet2

We are planning super major update, called `ESPnet2`, for the main modules and we'll port all features in current ESPnet to ESPNet2.

Now the status is still **under development**, so please be very careful to  use with understanding following cautions:

- There might be fatal bugs related to essential parts.
- We haven't achieved comparable results on all tasks.
   - Thus, the providing of the pretrained model is a long way off.
- We started this project with ASR part, so TTS, MT, ST, etc. are also untouched.


## Project key points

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
- **On the fly** feature extraction & text preprocessing for training
  - You don't need to create the features file before training, but just inputting wave data directly.
      - We support both raw wave inputting and extracted feature.
  - The preprocessing for Text, tokenization to characters, or sentencepieces, can be also applied in training time.  

## New features
- Distributed data-parallel training (Not enough tested)
   - Single node multi GPU training with `DistributedDataParallel` is also supported.
- Command line interface 


## New style egs: `egs2/`

## TODO

- Specaugment
- Word LM
- Batch decoding
- Transducer