(draft)

# ESPnet2

We are planning to transport all features in ESPnet1 to ESPnet2 with many re-factoring,
but now the status is **under development**, so please be very careful to  use with understanding following cautions:

- There might be fatal bugs related to essential matter.
- We haven't achieved comparable results on all tasks.
   - Thus, the providing of the pretrained model is a long way off.
- We started this project with ASR part, so TTS, MT, ST, etc. are also untouched.

## Why ESPnet2?

- **Chainer free**: Discarding Chainer completely. 
  - The devleopment of Chainer is stopped at v7: https://chainer.org/announcement/2019/12/05/released-v7.html
  - We'll use PyTorch only for the time being.
- **Kaldi free**
  - It's not mandatory to compile Kaldi.
  - We still support the feature made by Kaldi optional in all recipes.
  - We still follow Kaldi style. i.e. depending on `utils/` scripts of Kaldi.
- **On the fly** feature extraction & text preprocessing for training
  - You don't need to extract the feature file before training, but just inputting wave data directly.
      - We support both raw wave inputting and extracted feature.
  - The preprocessing for Text, tokenization to characters, or sentencepieces, can be also applied in training time.  
- **Task class**: Common system for building training tools among each tasks, ASR, TTS, LM, etc. just like `Fairseq Task` idea.


## New features
- Distributed data-parallel training (Not enough tested)
   - Single node multi GPU training with `DistributedDataParallel` is also supported.
- Command line interface 


## New style egs: `egs2/`