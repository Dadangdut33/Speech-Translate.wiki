Before using the application, please take a look at the article below:

# ❓ How To Use The App

**_Here are some guide containing visual instruction and information on how to use the app_**

## 👀 Your mouse/pointer may reveal information/hint

A question mark ❓ will shows up when hovering over the widgets in the app to indicate that there is a tooltip containing hint for that certain widget

![image](https://github.com/Dadangdut33/Speech-Translate/assets/57717531/6dc4b651-f83d-4c19-b717-e5999b755683)

## 👀 Overview of the Main Window

![image](https://github.com/Dadangdut33/Speech-Translate/assets/57717531/7837f085-308d-4609-8553-82b4bc07079d)

## 👀 Overview of the setting window

![image](https://github.com/Dadangdut33/Speech-Translate/assets/57717531/865f9fd6-49f1-40b0-81f8-768db97a208f)

**_❓ If you want to transcribe/translate speech live you can open a record session by click the record button_**

**🖱️ When you click the record button this window will pop up**

![image](https://github.com/Dadangdut33/Speech-Translate/assets/57717531/656b8287-0767-4383-b54d-a2b3a7df432c)

**❓ You can also show the results of the live recording session in a _subtitle window_ by 👆 clicking on the menubar -> show**

![image](https://github.com/Dadangdut33/Speech-Translate/assets/57717531/ccc95c3d-3bee-40b7-b428-1920f4044c7b)

**❓ This window can also be made transparent _(on windows only)_ by right clicking and select transparent**

![image](https://github.com/Dadangdut33/Speech-Translate/assets/57717531/669adafb-a4d9-494a-bbef-76ea230bead0)

**👀 The result will be somewhat like this**

![image](https://github.com/Dadangdut33/Speech-Translate/assets/57717531/d0086211-1874-4ed0-9363-2ef37a6ff9a3)

### File operation

#### **🖱️ Clicking import will open this menu to import files**

![image](https://github.com/Dadangdut33/Speech-Translate/assets/57717531/487833c0-cbcc-4603-b35b-d7b3c7c67724)

#### **🖱️ Cliking on tools on the other hand will open up selection of _tools_ to choose from**

![image](https://github.com/Dadangdut33/Speech-Translate/assets/57717531/0da16132-51d9-4832-9be7-ab36f9914053)

#### **🖱️ Cliking at align results will open this window**

_This can be used to aligned/synced Audio with plain text or json result on word-level._

![image](https://github.com/Dadangdut33/Speech-Translate/assets/57717531/ea0ddd05-3f58-43da-9c78-4d5b477835e2)

#### **🖱️ Cliking at refine results will open this window**

_This can be used to be further improved timestamps._

![image](https://github.com/Dadangdut33/Speech-Translate/assets/57717531/b864cabb-3a3d-4c13-9586-698cf3e34978)

#### **🖱️ Cliking at translate results will open this window**

_This can be used to translate result that you get from transcribing a file._

![image](https://github.com/Dadangdut33/Speech-Translate/assets/57717531/9602dcaa-3d5c-448d-9310-6d50e4dd8d02)

# 📌 Tips

- use `tiny`, `base`, or `small` model for record session to avoid crashing on low spec hardware
- enable usage of `faster whisper` model if you want to use larger model on record session 
- enable usage of `faster whisper` model for faster result 
- you can use the application fully offline if you only use `whisper` or if you have set up `libre translate` locally in your machine and set it in translate setting
- do not disable word timestamps with `word_timestamps=False` for reliable segment timestamps
- use `--vad True` for more accurate non-speech detection
- use `--demucs True` to isolate vocals with [Demucs](https://github.com/facebookresearch/demucs); it is also effective at isolating vocals even if there is no music
- use `--demucs True` and `--vad True` for music
- set `--dq True` for usage without faster whisper to enable dynamic quantization for inference on CPU
- enable `visualize_suppression` to visualize the differences between non-VAD and VAD options
- if the non-speech/silence seems to be detected but the starting timestamps do not reflect that, then try to set `--min_word_dur 0`
- Refining result is a great alternative to silence suppression (e.g. if VAD isn't effective)

_* Some of these tips are taken directly from [stable-ts page](https://github.com/jianfch/stable-ts)_

# 📜 Requirements

Make sure that your machine meets the following requirement:

- Compatible OS: 

|    OS       | Prebuilt binary | As a module |
|:-----------:|:---------------:|:-----------:|
|    Windows  |        ✔️       |     ✔️     |
|    MacOS    |        ❌       |     ✔️     |
|    Linux    |        ❌       |     ✔️     |

\* Python 3.8 or later (3.11 is recommended) for **installation as module.**

- Speaker input only work on windows 8 and above.
- Internet connection (for translation with API)
- [FFmpeg](https://ffmpeg.org/) is required to be installed and added to the PATH environment variable. You can do it when prompted in the app, or you can download it [here](https://ffmpeg.org/download.html) and add it to your path manually. Alternatively, you can also download and add it to path automatically by using the following commands:

```bash
# on Windows using powershell (Also included in the release page, and can be run by right clicking and selecting "Run with PowerShell")
# Must be run in an elevated PowerShell prompt (Run as administrator)
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser # Optional: Needed to run a remote script the first time
& ([scriptblock]::Create(
     (New-Object System.Net.WebClient).DownloadString('https://raw.githubusercontent.com/Dadangdut33/Speech-Translate/master/install_ffmpeg.ps1')
  )) -webdl

# on Windows using Winget (Default package manager for Windows 10 and above)
winget install --id=Gyan.FFmpeg  -e

# on Windows using Chocolatey (https://chocolatey.org/)
choco install ffmpeg

# on Windows using Scoop (https://scoop.sh/)
scoop install ffmpeg

# on Ubuntu or Debian
sudo apt update && sudo apt install ffmpeg

# on Arch Linux
sudo pacman -S ffmpeg

# on MacOS using Homebrew (https://brew.sh/)
brew install ffmpeg
```

- Recommended to have capable [GPU with CUDA compatibility](https://developer.nvidia.com/cuda-gpus) (prebuilt version is using CUDA 11.8) to run each model. Each whisper model has different requirements, for more information you can check it directly at the [whisper repository](https://github.com/openai/whisper).

|  Size  | Parameters | English-only model | Multilingual model | Required VRAM | Relative speed |
|:------:|:----------:|:------------------:|:------------------:|:-------------:|:--------------:|
|  tiny  |    39 M    |     `tiny.en`      |       `tiny`       |     ~1 GB     |      ~32x      |
|  base  |    74 M    |     `base.en`      |       `base`       |     ~1 GB     |      ~16x      |
| small  |   244 M    |     `small.en`     |      `small`       |     ~2 GB     |      ~6x       |
| medium |   769 M    |    `medium.en`     |      `medium`      |     ~5 GB     |      ~2x       |
| large  |   1550 M   |        N/A         |      `large`       |    ~10 GB     |       1x       |

\* This information is also available in the app (hover over the model selection in the app and there will be a tooltip about the model info). Also note that when using faster-whisper, the speed will be significantly faster and the model size will be reduced depending on the usage, for more information about this please visit [faster-whisper repository](https://github.com/guillaumekln/faster-whisper)

# 🔧 Installation

In general, you can install `speech translate` with these methods:

## From Prebuilt Binary

> [!NOTE]  
> The prebuilt binary is shipped with CUDA 11.8, so it will only work with GPU that has CUDA 11.8 compatibility. If your GPU is not compatible, you can try [installation as module](#as-a-module) or [from git](#git-cloning) below.

1. Download the [latest release](https://github.com/Dadangdut33/Speech-Translate/releases/latest) (There are 2 versions, CPU and GPU)
2. Install/extract the downloaded file
3. Run the program
4. Set the settings to your liking
5. Enjoy!
## As A Module

> [!NOTE]  
> Use python 3.11 for best compatibility and performance

> [!WARNING]  
> You might need to have [Build tools for Visual Studio](https://visualstudio.microsoft.com/visual-cpp-build-tools/) (or the equivalent of it on your OS) installed

To install as module, we can use pip, with the following command.
- Install with **GPU (Cuda compatible)** support:
  
  `pip install -U git+https://github.com/Dadangdut33/Speech-Translate.git --extra-index-url https://download.pytorch.org/whl/cu118`

  cu118 here means CUDA 11.8, you can change it to other version if you need to. You can check older version of pytorch [here](https://pytorch.org/get-started/previous-versions/) or [here](https://download.pytorch.org/whl/torch_stable.html).

- **CPU** only:
  
  `pip install -U git+https://github.com/Dadangdut33/Speech-Translate.git`

You can then run the program by typing `speech-translate` in your terminal/console. Alternatively, when installing as a module, you can also clone the repo and install it locally by running `pip install -e .` in the project directory. (Don't forget to add `--extra-index-url` if you want to install with GPU support)

**Notes For Installation as Module:**

- If you are **updating from an older version**, you need to add `--upgrade --force-reinstall` at the end of the command, if the update does not need new dependencies you can add `--no-deps` at the end of the command to speed up the installation process.
- If you want to **install** from a **specific branch or commit**, you can do it by adding `@branch_name` or `@commit_hash` at the end of the url. Example: `pip install -U git+https://github.com/Dadangdut33/Speech-Translate.git@dev --extra-index-url https://download.pytorch.org/whl/cu118`
- The **--extra-index-url here might not always be up to date or compatible with your system**. You can check the latest version of pytorch [here](https://pytorch.org/get-started/locally/). You can check older version of pytorch [here](https://pytorch.org/get-started/previous-versions/) or [here](https://download.pytorch.org/whl/torch_stable.html).

## Git cloning

If you prefer cloning the app directly from git, you can follow the guide in [development](https://github.com/Dadangdut33/Speech-Translate/wiki/Development) instead. Doing it this way might also provide a more stable environment.