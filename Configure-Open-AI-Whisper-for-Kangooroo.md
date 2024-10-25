### Setup OpenAI Whisper with Kangooroo to enable AudioCaptchaSolver module

To setup the machine for OpenAI Whisper, I had to install `pip3` as well.
Make sure to have Python 8+ install.

Some steps to make OpenAI Whisper run:
-  install `ffmpeg`: `sudo apt install ffmpeg` for audio processing
-  install whisper through command: `pip install -U openai-whisper`
  - Some troubleshooting that I did:
    - I got **OS out of space error** when trying to install `nvidia_cudnn_cu{version_number}-ppy3-none-manylinux1_x86_64.whl`. I followed the solution from [a discussion on github](https://github.com/openai/whisper/discussions/488). I looked for the exact version of nvidia_cudnn on pip repository and download the corresponding wheel
    - I got **OS out of space error** when trying to download `pytorch`. I just downloaded pytorch manually from the [Pytorch website](https://pytorch.org/get-started/locally/). 
      - Note 1: I choose the CPU option because I don't have GPU on the machine that I am running on
      - Note 2: I set `torch==2.0.1` when installing pytorch because the installation error indicated that it is using pytorch version 2.0.1

Once the pip install for whisper succeeds. We can run Speech-to-text as a command line application:
` whisper {audio file location, can be mp3 or wav} --device cpu --fp16 False --model small.en --output_dir {output dir location} --output_format txt`
- the `--device cpu` indicated that I don't have GPU on my computer
- the `--fp16 False` because without this flag the program outputs error for CPU machines
- I think using anything other than the small.en model would be much slower.... so use with caution. However, small.en model should be good enough for the purpose of getting short audio snippet of audio captcha
- I choose the output format `--output_format txt` because it just outputs a file and its easier to use to get captcha solution text