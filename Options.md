# Main Window

## Transcribe

Select the model for transcription, you can choose between the following:

- Tiny
- Base
- Small
- Medium
- Large

Each model have different requirements and produce different result. for more information you can check it directly at the [whisper repository](https://github.com/openai/whisper).

## Translate

select the method for translation, you can choose between the following:

- Whisper (To english only)
- Google Translate (133 target language with 94 of it have compatibility with whisper as source language)
- LibreTranslate v1.5.1 (45 target language with 43 of it have compatibility with whisper as source language)
- MyMemoryTranslator (127 target language with 93 of it have compatibility with whisper as source language) 

# General Options

![image](https://github.com/Dadangdut33/Speech-Translate/assets/57717531/2ad2b32a-5972-42ce-ba11-9ff48b77353f)

## Application related

### Check for update on start

Wether to check if there is any new update or not on every app startup. (Default `checked`)

### Supress hidden to tray notif

Wether to suppress the notification to show that the app is now hidden to tray. (Default `unchecked`)

### Supress device warning

Wether to supress any warning that might show up related to device. (Default `unchecked`)

## Logging

### Log Directory

Set log folder location, to do it press the button on the right. Action available:

- Open folder
- Change log folder
- Set back to default
- Empty log folder

### Verbose logging for whisper

Wether to log the record session verbosely. (Default `unchecked`)

### Keep log files

Wether to keep the log files or not. If not `checked`, the log files will be deleted everytime the app runs. (Default `unchecked`)

### Log level

Set log level. (Default DEBUG)

### Debug recording

Wether to show debug log for record session. Setting this on might slow down the app. (Default `unchecked`)

### Debug recorded audio

Wether to save recorded audio in the record session into the `debug` folder.  The audio here will be saved as `.wav` in the debug folder, and if unchecked will be deleted automatically every run. Setting this on might slow down the app (Default `unchecked`)

### Debug translate 

Wethere to show debug log for translate session. (Default `unchecked`)

### Model

### Model directory

Set model folder location, to do it press the button on the right. Action available:

- Open folder
- Change model folder
- Set back to default
- Empty model folder
- Download model

### Model

You can download the model by pressing the download button. Each model have different requirements and produce different result. You can read more about it [here](https://github.com/openai/whisper). 


|  Size  | Parameters | English-only model | Multilingual model | Required VRAM | Relative speed |
|:------:|:----------:|:------------------:|:------------------:|:-------------:|:--------------:|
|  tiny  |    39 M    |     `tiny.en`      |       `tiny`       |     ~1 GB     |      ~32x      |
|  base  |    74 M    |     `base.en`      |       `base`       |     ~1 GB     |      ~16x      |
| small  |   244 M    |     `small.en`     |      `small`       |     ~2 GB     |      ~6x       |
| medium |   769 M    |    `medium.en`     |      `medium`      |     ~5 GB     |      ~2x       |
| large  |   1550 M   |        N/A         |      `large`       |    ~10 GB     |       1x       |


Whisper model have 3 large version (v1, v2, and v3) but for now faster whisper only support v1 and v2. You can read more about it [here](https://github.com/guillaumekln/faster-whisper/issues/544)

# Record Options

![image](https://github.com/Dadangdut33/Speech-Translate/assets/57717531/2ac1490e-7d68-464b-8605-23076085418b)

## Device Parameters

> [!NOTE]  
> Speaker input only works on windows 8 and above

### Sample Rate

Set sample rate for the input device. (Default `16000`)

### Channels

Set channels for the input device. (Default `1`)

### Chunk Size

Set chunk size for the input device. (Default `1024`)

### Auto Sample Rate

Wether to automatically set the sample rate based on the input device. (Default `unchecked` for `microphone` and `checked` for `speaker`)

### Auto channels value

Wether to automatically set the channels based on the input device. (Default `unchecked` for `microphone` and `checked` for `speaker`)

## Recording Options

### Transcribe Rate (ms)

Set the rate for transcribing the audio in milisecond. (Default `300`)

### Audio Processing

#### Conversion

Conversion method to feed to the whisper model. (Default is using `Numpy Array`)

##### Numpy Array

Use numpy array to feed to the model. This method is faster because of no need to write out the audio to wav file.

##### Temporary wav file

Use temporary wav file to feed to the model. Using this might slow down the process because of the IO operation. Using this might help fix error related to device (which rarely happens), but if you don't have any problem with the device, it's better to use numpy array.

### Max Buffer

Set the maximum buffer size for the audio in seconds. (Default `10`)

### Max Sentences

Set max number of sentences. **One sentence** equals to one buffer. So if max buffer is 10 seconds, the words that are in those 10 seconds is the sentence. (Default `5`)

### Enable Threshold

Wether to enable threshold or not. If enabled, the app will only transcribe the audio if the audio is above the threshold. (Default `checked`)

### Auto Threshold

If set to auto, will use VAD (voice activity detection) for the threshold. The VAD is using [WebRTC VAD](https://webrtc.org/) through [py-webrtcvad](https://github.com/wiseman/py-webrtcvad). (Default `checked`)

If set to auto, the user will need to select the VAD sensitivity to filter out the noise. The higher the sensitivity, the more noise will be filtered out. If not set to auto, the user will need to set the threshold manually.

## Result

### Text Separator

Set the separator for the text result. (Default `\n`)

# Transcribe Options

...