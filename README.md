
Personal MP3 Player Using Zephyr RTOS
A real-time embedded audio player developed using the RT-Spark STM32F407ZGT6 microcontroller and Zephyr RTOS. The system supports classical music synthesis and MP3/WAV playback from a Micro-SD card. It uses hardware timers, PWM, I2S, DMA, and an ES8388 audio codec for audio output. An onboard TFT LCD displays playback information, while physical buttons control track selection, volume, and playback functions.

Hardware and Firmware Stack
Microcontroller: RT-Spark STM32F407ZGT6

Processor: ARM Cortex-M4F at 168 MHz

RTOS: Zephyr RTOS v4.x

Development Framework: Zephyr PlatformIO

Display: ST7789 1.3-inch TFT LCD (240 × 240)

Audio Codec: Everest Semiconductor ES8388

Storage: Micro-SD card with FAT32 filesystem

Audio Interfaces: I2S, PWM, and DAC

DMA: Hardware Circular DMA

Programming Language: C

Testing Framework: Unity

Static Analysis: Cppcheck

Audio Playback Features
The player supports two audio playback methods:

1. Classical Music Synthesis

The system generates musical notes directly using hardware timers and PWM. It includes eight classical compositions:

Für Elise

Canon in D

Minuet in G

Turkish March

Nocturne in E-flat

Waltz No. 2

Nocturne in C-sharp

Symphony No. 40

It also supports four waveform types: sine, triangle, sawtooth, and square.

2. MP3 and WAV Playback

The system reads audio files from a Micro-SD card and processes them for playback.

MP3 decoding using the RealNetworks Helix fixed-point decoder.

WAV playback supporting 16-bit, 44.1 kHz and 48 kHz audio.

Mono and stereo audio support.

FAT32 file system integration.

Background audio processing using Zephyr threads.

How the System Works
System Initialization: The STM32F407ZGT6 initializes the hardware peripherals and starts the Zephyr RTOS environment.

Audio Selection: Users can choose between built-in classical compositions and audio files stored on the Micro-SD card.

Audio Processing: Classical compositions are generated through PWM, while MP3 and WAV files are decoded and converted into PCM audio samples.

Audio Transmission: The processed samples are transferred using circular DMA to the ES8388 audio codec or internal DAC.

Display Monitoring: The ST7789 LCD displays song titles, playback status, volume levels, and note progress.

User Controls: Physical buttons allow users to navigate tracks, adjust volume, play, pause, and stop playback.

Status Indicators: RGB LEDs indicate whether the player is currently playing, paused, or stopped.

Button Controls
Button

Function

UP

Next track

UP (Hold)

Return to first track

DOWN

Previous track

DOWN (Hold)

Play/Pause

LEFT

Decrease volume

LEFT (Hold)

Gradually decrease volume

RIGHT

Increase volume

RIGHT (Hold)

Gradually increase volume

USER Button

Play/Pause

USER Button (Hold)

Stop playback

UP + DOWN

Change waveform

LEFT + RIGHT

Mute/Unmute onboard buzzer

Key Features
Real-time audio playback and synthesis.

Support for MP3 and WAV audio formats.

Eight built-in classical compositions.

Micro-SD card audio storage.

Zephyr RTOS multitasking.

Hardware timer and PWM audio generation.

I2S audio transmission.

Circular DMA for continuous audio streaming.

ES8388 stereo audio output.

Onboard TFT LCD interface.

Physical button navigation and volume control.

RGB LED playback indicators.

Non-racing button debouncing mechanism.

Background audio decoding and processing.

Testing and Verification
The project includes automated testing and static code analysis to check the reliability of its software components.

Unit Testing: 25 out of 25 test cases passed using the Unity Test Framework.

Static Code Analysis: Cppcheck completed successfully with zero reported defects in the application code.

Flash Usage: 158.28 KB out of 1 MB (15.09%).

RAM Usage: 111.32 KB out of 128 KB (84.94%).

Project Classification
Project Type: Embedded Systems, Real-Time Operating Systems, Digital Audio Processing, and Hardware Interfacing.

Primary Objective: To develop a standalone embedded music player capable of synthesizing classical compositions and playing MP3/WAV files using the STM32F407ZGT6 microcontroller and Zephyr RTOS, with physical controls and an integrated LCD interface.
