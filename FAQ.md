## ASR
### how to check the learning curve?
- cd to `exp/<directory of your specific direction>/images` where you can see the figures for several metrics (e.g., acc, loss, time) during the training of each epoch.
### how to tune the hyper-parameter when training is failed

### GPU memory error? 
Reduce the `batch_bins` and `batch_size` in your model configuration file, depending on your batching method.
### CTC loss becomes NaN
- check sentence/audio lengths are too long or not. If so, please check stage 4 in the [ASR recipe](https://github.com/espnet/espnet/blob/master/egs2/TEMPLATE/asr1/asr.sh#L570), and remove such files by changing the options.
- check the length of the downsampled audio is longer than the length of the output token sequence 