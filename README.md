# Speech Diarization and Patient Audio Extraction

This repository contains a notebook-based speech processing workflow for segmenting doctor-patient conversation audio and extracting patient-only speech segments.

## Project Overview

The project focuses on processing clinical conversation recordings and separating patient speech from full doctor-patient audio. The workflow supports annotation-based segmentation using TextGrid/EAF files and includes experiments with voice activity detection, speaker embeddings, and clustering-based segmentation.

## Main Components

- Audio loading and preprocessing
- Mono conversion and resampling
- Patient-only speech extraction from annotated conversation files
- Support for TextGrid and EAF-style annotations
- Voice activity detection experiments
- Speaker embedding and clustering experiments
- Export of segmented patient-only audio files

## Methods and Tools

- Python
- Google Colab
- Librosa
- SoundFile
- Praatio
- pympi-ling
- WebRTC VAD
- Resemblyzer
- SpeechBrain
- Scikit-learn
- NumPy
- Jupyter Notebook

## Repository Structure

notebooks/   Jupyter notebooks for speech segmentation and patient audio extraction  
data/        Data usage and privacy notes  
examples/    Placeholder for non-private examples or documentation  

## Privacy Note

Real clinical audio recordings, speaker annotations, transcripts, and generated patient/doctor audio segments are not included in this repository. The repository contains code only.

## Note

Some notebook cells were designed for Google Colab and may require path or upload-function adjustments when running locally.
