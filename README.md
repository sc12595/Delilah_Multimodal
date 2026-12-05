# Delilah_Multimodal

## 1. Project Overview

This repository contains the multimodal emotion recognition
subsystem developed for the Foundation of Robotics final
project at NYU Tandon School of Engineering:

"Don't Lie to Delilah"

The system combines verbal emotion recognition and facial
expression recognition to support interactive human-robot
communication and emotion-based object retrieval.

When the verbal and facial predictions disagree, Delilah
requests verbal confirmation before selecting a target object.

The user's final verbal response takes precedence over the
facial expression prediction.

## 2. Technologies

- Python 3.14.7
- Vosk offline speech recognition
- SoundDevice
- HSEmotion ONNX
- EfficientNet-B0
- ONNX Runtime
- OpenCV
- NumPy
- Haar Cascade face detection
- pyttsx3
- Microsoft Zira text-to-speech
- ROS 2 Jazzy (integration pending)
- Piper text-to-speech (integration pending)

## 3. Repository Structure

| File | Description |
|---|---|
| fer_engine.py | Reusable FER engine and facial observation |
| fer_engine_test.py | Continuous FER engine testing |
| fer_observation_test.py | Three-second facial observation testing |
| emotion_fusion.py | Multimodal decision-making algorithm |
| fusion_test.py | Automated functional testing |
| delilah_multimodal.py | Main multimodal application |
| tts_helper.py | Windows text-to-speech helper |
| requirements.txt | Python dependencies |
| README.md | Project documentation |

## 4. System Architecture

Wake-word detection
    |
    v
Vosk speech recognition
    |
    v
Verbal emotion classification
    |
    v
Three-second facial observation
    |
    v
HSEmotion ONNX inference
    |
    v
Five-sample temporal averaging
    |
    v
Confidence validation
    |
    v
Majority voting
    |
    v
Multimodal emotion fusion
    |
    v
Verbal confirmation (if necessary)
    |
    v
Final emotion decision
    |
    +---> Text-to-speech response
    |
    +---> Target object publication

## 5. Speech Recognition

The system uses the pretrained Vosk model:

vosk-model-small-en-us-0.15

The wake word "Delilah" activates the conversation.

Supported verbal emotion categories:

- Happy
- Sad
- Angry
- Bored

Keyword and synonym matching is used to recognize
different verbal expressions of these emotions.

The conversation remains active until the user says
a recognized session-ending phrase.

## 6. Facial Expression Recognition

The system uses the pretrained HSEmotion ONNX model:

enet_b0_8_best_afew

The model recognizes eight facial expressions:

- Anger
- Contempt
- Disgust
- Fear
- Happiness
- Neutral
- Sadness
- Surprise

The original neural network weights remain unchanged.

Custom post-processing algorithms were implemented
to improve the stability of facial predictions.

## 7. Custom Temporal Averaging

Implemented in fer_engine.py.

The five most recent expression score vectors are stored
using a bounded deque.

```python
prediction_history = deque(maxlen=5)

prediction_history.append(scores.copy())

average_scores = np.mean(
    prediction_history,
    axis=0
)
```

All eight expression scores are averaged independently.

The dominant averaged expression is selected and
evaluated against its confidence threshold.

| Parameter | Value |
|---|---|
| Analysis interval | 0.2 seconds |
| Target sampling frequency | 5 Hz |
| Sliding window | 5 samples |
| Happiness threshold | 50% |
| Sadness threshold | 50% |
| Anger threshold | 50% |
| Neutral threshold | 50% |

Prediction history is reset between observations and
when no face or multiple faces are detected.

## 8. Three-Second Majority Voting

Implemented in fer_engine.py through the observe() method.

After recognizing a verbal emotion, Delilah activates
facial expression recognition for three seconds.

Completed stabilized predictions are collected and
evaluated using majority voting.

Voting ratio:

Dominant expression count / Completed stabilized predictions

| Parameter | Value |
|---|---|
| Observation duration | 3 seconds |
| Expected raw predictions | Approximately 15 |
| Minimum accepted predictions | 5 |
| Minimum voting agreement | 60% |

Uncertain and unsupported completed predictions are
included in the voting denominator.

The facial result is considered uncertain when the
minimum acceptance requirements are not satisfied.

## 9. Multimodal Emotion Fusion

Implemented in emotion_fusion.py.

The rule-based algorithm compares the verbal emotion
with the final facial expression.

### Agreement

When verbal and facial classifications agree, the
verbal emotion is accepted.

### Disagreement

When verbal and facial classifications disagree,
Delilah requests verbal confirmation.

The user may confirm the original emotion or state
a different emotion.

No target object is published while confirmation
is pending.

A second facial observation is not required after
verbal confirmation.

### Inconclusive Facial Prediction

When the facial prediction is neutral, uncertain,
unsupported or unavailable, the system accepts
the recognized verbal emotion.

Neutral expressions are not automatically
interpreted as boredom.

## 10. Finite State Machine

Implemented in delilah_multimodal.py.

| State | Function |
|---|---|
| IDLE | Wait for wake word |
| WAIT_EMOTION | Listen for verbal emotion |
| ANALYZE_FACE | Perform facial observation |
| WAIT_CONFIRMATION | Resolve disagreement |
| RESPOND | Respond and generate target object |

After a completed interaction, the system returns
to WAIT_EMOTION.

The user can express another emotion without repeating
the wake word.

## 11. Emotion-to-Object Mapping

| Final Emotion | Target Object |
|---|---|
| Happy | flower |
| Sad | tissue |
| Angry | candy |
| Bored | toy |

Voice responses can be customized in emotion_fusion.py
and delilah_multimodal.py.

## 12. Text-to-Speech

The Windows prototype uses Microsoft Zira through pyttsx3.

Text-to-speech runs in a separate subprocess using
tts_helper.py.

The microphone is paused during voice output.
The audio queue is cleared and the speech recognizer
is reset before microphone input resumes.

This mechanism reduces self-recognition of Delilah's
spoken responses.

The final Ubuntu implementation will reuse the
previously developed Piper HFC Female voice engine.

## 13. ROS 2 Interface

Planned interface:

Topic: /target_object

Message type: std_msgs/msg/String

Supported messages:

- flower
- tissue
- candy
- toy

The current Windows multimodal prototype simulates
ROS 2 publication through terminal output.

Actual ROS 2 publication will be connected during
Beelink deployment.

## 14. Experimental Results

### Three-Second Facial Observation

An initial happiness observation produced:

| Measurement | Result |
|---|---|
| Raw predictions | 10 |
| Completed stabilized predictions | 6 |
| Accepted stabilized predictions | 6 |
| Voting agreement | 100% |
| Final facial prediction | Happiness |

The actual sample count was lower than the theoretical
15 samples due to observed processing and capture delays.

### Automated Fusion Testing

The custom multimodal fusion algorithm was evaluated
using 28 simulated functional test cases.

| Test Category | Passed |
|---|---|
| Verbal and facial agreement | 3/3 |
| Verbal and facial disagreement | 4/4 |
| Inconclusive facial prediction | 6/6 |
| Verbal confirmation | 4/4 |
| Updated emotion and synonyms | 4/4 |
| Exception handling | 7/7 |
| Total | 28/28 |

Functional test pass rate: 100%

This result validates the specified decision rules
for the tested inputs. It does not represent overall
emotion recognition accuracy.

### Live Multimodal Testing

The Windows prototype was successfully tested using
live microphone input, webcam input, facial observation,
multimodal decision-making and spoken responses.

Formal per-scenario results and end-to-end latency
measurements remain pending.

## 15. Installation on Windows

### Create a Virtual Environment

A short environment path is recommended to avoid
Windows filename length limitations.

```powershell
python -m venv "$env:USERPROFILE\venvs\multimodal"
```

Activate the environment:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

& "$env:USERPROFILE\venvs\multimodal\Scripts\Activate.ps1"
```

Install dependencies:

```powershell
python -m pip install --upgrade pip

python -m pip install -r requirements.txt

python -m pip check
```

### Vosk Model

The current implementation accesses the previously
downloaded Vosk model from the Delilah_Audio repository.

Expected directory structure:

```text
Final Project/
    Delilah_Audio/
        vosk-model-small-en-us-0.15/
    Delilah_Multimodal/
        delilah_multimodal.py
        fer_engine.py
        emotion_fusion.py
        tts_helper.py
```

The Vosk model can be downloaded from:

https://alphacephei.com/vosk/models

### Microphone Configuration

List available audio devices:

```powershell
python -m sounddevice
```

Adjust MIC_DEVICE in delilah_multimodal.py if necessary.

The current Windows configuration uses microphone
device index 1 and camera index 0.

## 16. Running the Programs

### Continuous FER Testing

```powershell
python fer_engine_test.py
```

### Three-Second Facial Observation

```powershell
python fer_observation_test.py
```

### Automated Fusion Testing

```powershell
python fusion_test.py
```

### Independent Text-to-Speech Test

```powershell
python tts_helper.py "Hey there! How are you feeling today?"
```

### Complete Multimodal Application

```powershell
python delilah_multimodal.py
```

Say "Hey Delilah" to activate the conversation.

Press Ctrl+C to terminate the program.

## 17. Technical Contributions

- Voice-activated conversational finite state machine.
- Five-sample temporal averaging implementation.
- Confidence thresholding and prediction rejection.
- Three-second facial observation and majority voting.
- Rule-based multimodal emotion fusion.
- Interactive verbal confirmation mechanism.
- Automated functional validation.

These implementations build upon existing pretrained
speech and facial expression recognition models.

## 18. Limitations

- Facial expressions do not necessarily represent
  a person's internal emotional state.
- Facial recognition is supplementary information,
  not a lie detection mechanism.
- Speech recognition uses keyword-based classification.
- Comprehensive natural language understanding and
  negation handling are not implemented.
- Majority voting thresholds are provisional.
- Formal ground-truth emotion labels have not been
  collected for the continuous recognition tests.
- Complete robotic object retrieval has not yet
  been validated using the multimodal subsystem.

## 19. Pending Development

### Phase 5.10 — Performance Evaluation

Deferred for later experimental evaluation and
final report preparation.

Planned measurements:

- Recognized speech
- Initial verbal emotion
- Raw facial prediction counts
- Stabilized facial prediction counts
- Majority voting ratio
- Facial observation duration
- Multimodal fusion decision
- Verbal confirmation
- Final emotion
- Target object
- Text-to-speech duration
- Total system response latency

A separate evaluation program and CSV logging
mechanism will be developed to preserve the
working baseline implementation.

### Beelink Deployment

- Install HSEmotion ONNX on Ubuntu.
- Configure microphone and camera devices.
- Integrate existing Piper voice engine.
- Integrate actual ROS 2 target publication.
- Verify communication with object recognition.
- Verify communication with motion planning.
- Perform complete physical robot testing.

## 20. References and Related Repositories

HSEmotion:

https://github.com/av-savchenko/hsemotion

HSEmotion ONNX:

https://github.com/av-savchenko/hsemotion-onnx

Vosk:

https://alphacephei.com/vosk/

Delilah Audio:

https://github.com/sc12595/Delilah_Audio

Delilah DeepFace FER:

https://github.com/sc12595/Delilah_FER

Delilah HSEmotion:

https://github.com/sc12595/Delilah_HSEmotion