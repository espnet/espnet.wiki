## ASR
### how to check the learning curve?
### how to tune the hyper-parameter when training is failed
### GPU memory error? 
### CTC loss becomes NaN
- check sentence/audio lengths are too long or not. If so, please check stage 4 in the [ASR recipe](https://github.com/espnet/espnet/blob/master/egs2/TEMPLATE/asr1/asr.sh#L570), and remove such files by changing the options.
- check the length of the downsampled audio is longer than the length of the output token sequence 
