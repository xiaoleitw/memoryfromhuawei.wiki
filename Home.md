Welcome to the memoryfromhuawei wiki!

# Readme
_________________________

**This simulation poc is mainly based on**
Ekho: From text to voice.
[GitHub](http://www.eguidedog.net/ekho.php)
Librosa: For postproduction.
[GitHub](https://github.com/librosa/librosa) 

## ShortCut:
If you only want the simulated data set, go ./SimulationDataM110 find 6992*11pitch*10speed = 769,120 wav files. Each is named by **ID-Class-Object-Action-Script-Speed-Pitch** such as  *"1027-车灯-车灯-调节车灯高度-车灯位置调高一些Para-s299-p60.wav"*


## Usage:
Parameters Description:
### 1. Voice Simulation:
There are two parameters in the simulation:
*1) pitch. Value range from -100 to 100 (percent)
*2) speed. Value range from -50 to 300 (percent)

To simulate WAV file by user-defined list of parameters

### 2. Background Noise Simulation: 

The noise file will be added to the voice file with a volume shrinkage and please use n_dB to set the volume of dB decrease.
There are two ways to deal with the the noise.
*a) The default one is to create a noise from a user-defined string like 'Hi Good Morning what is going on' or some irrelative discussion as the way we are usually talking in the car.
**Automatically it will generate the noise from the string as a wav file.**
*b) The other one is to load a noise from a user-defined wav file e.g. some music.
**Leave it as 'path/to/your/noise.wav' in the beginning of the file will do.**



## Data Set Description:
Number of Scripts descripted in './input.csv': 6992
For these 6992 scripts kindly find the wav templates generated in ./wavdata

Run *SimulateWav()* to get the wav Simulated in the defined output folder.
It might take  approx. 8 hours to create a 48G set with 6,992*len(p_list)*len(s_list).
In this sample we do have 769,120 wav files in ./SimulationDataM110

Run *BatchNoisy()* to get the wav with Noise Simulated in the defined noisy-output folder.



## Dependency:
This is step 1 of a whole system so it is not well prepared to be delivered.
To run the program you may need the following package:

audioread (2.1.4)
certifi (2017.4.17)
chardet (3.0.3)
cycler (0.10.0)
Cython (0.25.2)
decorator (4.0.11)
funcsigs (1.0.2)
gTTS (1.2.0)
gTTS-token (1.1.1)
idna (2.5)
joblib (0.11)
Keras (2.0.4)
librosa (0.5.1)
matplotlib (1.5.1)
mock (2.0.0)
numpy (1.12.1)
pbr (3.0.1)
pip (9.0.1)
pocketsphinx (0.1.3)
protobuf (3.3.0)
PyAudio (0.2.8)
pydub (0.19.0)
pyparsing (2.2.0)
python-dateutil (2.6.0)
pytz (2017.2)
PyYAML (3.12)
requests (2.17.3)
resampy (0.1.5)
scikit-learn (0.18.1)
scikits.audiolab (0.11.0)
scipy (0.19.0)
setuptools (36.0.1)
six (1.10.0)
SpeechRecognition (3.6.5)
tabulate (0.7.7)
tensorflow (1.1.0)
Theano (0.9.0)
unity-lens-photos (1.0)
urllib3 (1.21.1)
Werkzeug (0.12.2)
wheel (0.29.0)
xlwt (1.2.0)