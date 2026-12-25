# Create a Cinematic Score in Cakewalk Sonar
**A no-rage setup and troubleshooting guide for filmmakers**
   
Cinematic DNA Lab | Version 1.0 | December 24, 2026

This guide grew out of a real Windows troubleshooting session. The goal is to play a virtual instrument using an ordinary computer keyboard, transform its sound with Sampleson Aeronaut, and record a performance while watching your film in Cakewalk Sonar. No physical MIDI keyboard or dedicated audio interface is required for the workflow described here.

The fixes below worked in our session; audio hardware, drivers, Sonar versions and plug-in versions can differ. The final successful buffer size was not captured in a screenshot. Screenshots show the actual troubleshooting process, including unsuccessful settings, and are labeled accordingly.

## 1. Start here: the signal chain

Computer keyboard → Virtual Controller (MIDI) → piano or SkyWaves (instrument) → Aeronaut (audio FX) → Master bus → speakers/headphones.

- Cakewalk Sonar: use the free version for this workflow; install and activate as required.
- A playable virtual instrument: choose a piano or another instrument already available to you. Sampleson SkyWaves was our successful test instrument; it is optional and may be a separate purchase.
- Sampleson Aeronaut: a separately installed VST3 audio effect that builds evolving textures from incoming audio using spectral processing, freeze and looping. It is **not** a MIDI instrument.
- Your film: export a lightweight MP4 reference from your video editor.
- Windows audio: built-in speakers or headphones are fine. Use a dedicated interface's manufacturer ASIO driver if you already own one.

**Do not configure Aeronaut as a synth.** We initially did this by mistake; it appeared in the instrument list, even recorded MIDI, but could not produce sound on its own.

## 2. Configure Windows audio

1. Close Sonar before changing Windows audio settings.
2. Press Windows + R, type `mmsys.cpl`, then press Enter.
3. In the Playback tab, select the actual speakers/headphones you will use (our machine used Realtek Speakers).
4. Open Properties → Advanced.
5. Under Default Format, choose 24 bit, 48000 Hz if supported (16 bit, 48000 Hz is also a reasonable option).
6. If you plan to use WASAPI Exclusive, check that Windows permits applications to take exclusive control.
7. Click Test to confirm the device makes sound, then Apply/OK. If Windows already shows the correct format, leave it alone.

![Windows speaker settings](screenshots/01-windows-speakers.webp)
*Our Windows device was already correctly set to 24-bit, 48 kHz. No change was necessary.*

## 3. Configure Sonar audio and verify the buffer

1. Open Sonar. Press P (or Edit → Preferences).
2. Go to Audio → Devices. For built-in audio, start with WASAPI Shared. Select the correct audio output. If recording only MIDI, an unused microphone input can be left disabled.
3. Go to Audio → Driver Settings. Set Playback Timing Master to the same audio output. Set Default Sample Rate to 48000 Hz for film work.
4. Apply, close Preferences and create a new blank project. Reopen Driver Settings and check the **actual buffer size in samples**, not just the default rate.

![Sonar audio device selection](screenshots/02-audio-devices.webp)
*Initial settings: WASAPI Shared, Realtek output and an enabled microphone. The microphone was later disabled for the MIDI-only test.*

![Initial 441-sample buffer](screenshots/03-driver-initial.webp)
*Problem configuration: 44.1 kHz at 10 ms, resulting in 441 samples.*

### If Sampleson displays a buffer error

Our SkyWaves instance reported that the audio buffer must be a multiple of 8. At 44,100 Hz and 10 ms, Sonar was using 441 samples, which fails this requirement.

![SkyWaves buffer error](screenshots/04-buffer-error.webp)
*The actual plug-in error in our session.*

Compatible examples: 128, 256, 480, 512 and 1024 samples. At exactly 10 ms, 48,000 Hz corresponds to 480 samples, which is divisible by 8. However, the driver decides what buffer sizes are available; setting a default rate does not guarantee that buffer size.

| Sample rate | Example 10 ms buffer | Divisible by 8? |
| --- | ---: | --- |
| 44,100 Hz | 441 | No |
| 48,000 Hz | 480 | Yes |

1. Check Windows Default Format as in section 2. A correct Windows rate alone did not fix our problem.
2. If the slider is unavailable or the buffer remains 441, try Audio → Devices → WASAPI Exclusive, apply and reselect your output. Exclusive mode may prevent other apps from playing audio while Sonar uses the device.
3. Save and close the existing project. Audio clips already in a project can complicate a sample-rate change.
4. In Audio → Devices, uncheck the unused Realtek microphone array (or other unnecessary audio inputs). This does not disable your virtual MIDI keyboard.
5. In Audio → Driver Settings, set Default Sample Rate back to 48000. Apply/OK.
6. Create a brand-new empty project without importing media. Recheck the project rate and actual buffer. Insert a fresh instrument instance and test it before adding video.
7. If your hardware offers buffer control, choose a multiple of 8 (256 or 512 is a good starting example). If you have an audio interface with a native ASIO driver, select that driver instead and configure its buffer using its control panel.
8. If it still fails, consult the audio device or plug-in support team rather than repeatedly changing unrelated settings. Keep a record of the driver, sample rate and reported buffer.

![Changed default, unchanged buffer](screenshots/05-rate-not-applied.webp)
*The default was changed to 48 kHz but the actual buffer remained 441 samples. This was NOT a working configuration.*

![Rate reverted](screenshots/06-rate-reverted.webp)
*The rate later reverted to 44.1 kHz with the microphone still selected. After closing the project, disabling the unused input, resetting the rate and starting fresh, SkyWaves produced sound. We cannot prove which individual change solved it; the final driver mode and buffer were not independently captured.*

## 4. Find missing VST plug-ins

### Confirm installation and scan folders

1. Install the Windows 64-bit VST3 plug-ins with their official installers and complete any required activation.
2. Press P → File → VST Settings.
3. Verify that the actual installation directory is in VST Scan Paths. Common paths include:
   - `C:\Program Files\Common Files\VST3`
   - `%LOCALAPPDATA%\Programs\Common\VST3`
   - `C:\Program Files\Cakewalk\Vstplugins`
   - Other vendor-specific folders for VST2 plug-ins, such as `C:\Program Files\VSTPlugins`, only if used.
4. Add the correct missing folder if necessary. On our system Aeronaut was at `C:\Program Files\Common Files\VST3\Aeronaut.vst3` and the path was already included.
5. Click Scan and wait for completion. Avoid launching several scans at once.

![VST preferences](screenshots/07-vst-settings.webp)
*Scan paths and controls. Sandbox is shown enabled here; leave it enabled normally, but see the hung-scan workaround below.*

### Confirm registration and category

1. Open Utilities → Cakewalk Plug-in Manager.
2. Select VST3 Instruments (VST3i) for playable instruments or VST3 Audio Effects (VST3) for effects.
3. Check the Show Enabled list. If missing, check Show Excluded. Investigate why an excluded plug-in failed before enabling it.
4. Select the plug-in to check its vendor, filename and properties.
5. In the Browser (B), select Plugins and choose Instruments or FX as appropriate. Clear any search filter. If available, try a standard layout sorted by manufacturer or type instead of a restricted custom layout. Insert → Soft Synth is another route for instruments.
6. If only BandLab instruments are visible, the third-party scan may be incomplete, even if the folders are correct.

![Aeronaut correctly classified](screenshots/08-plugin-category.webp)
*Aeronaut was correctly registered as an audio effect from the beginning.*

### If the scan is already running, frozen or incomplete

Our symptoms: only BandLab instruments appeared; Plug-in Properties reported that a scan was already running; a full rescan appeared stuck on Fabric Electric Piano.

![Scan already running error](screenshots/09-scan-running.webp)
*The error encountered when trying to open Plug-in Properties.*

1. A full scan may take minutes. Give it time while the plug-in name, CPU/disk activity or scan progress is changing. There is no fixed timeout.
2. Use Alt + Tab to look for a hidden license/activation prompt. Complete any legitimate authorization dialog.
3. If progress remains unchanged and CPU/disk activity stays near zero for several minutes, attempt Cancel Scan in VST Settings. Low CPU alone does not prove a hang.
4. Save any work, close Sonar, and use Ctrl + Shift + Esc to open Task Manager. If Cakewalk VST Scan (VstScan.exe) processes remain after Sonar closes, end those scanner processes only. Multiple scanner processes may be normal while sandbox scanning is active.
5. Relaunch Sonar. Set P → File → VST Settings → Scan Options to Manual Scan.
6. Try rescan failed plug-ins first. If the list remains incomplete, save your custom settings/layouts if applicable, then use Reset to rebuild the plug-in inventory and click Scan if it does not start automatically. Enable Rescan All Plug-Ins for a full scan if needed. Reset clears scan records and plug-in configuration; it does not uninstall plug-in files or delete projects.
7. If a full scan hangs again, cancel it, close Sonar, stop any remaining scanner processes, reopen Sonar and temporarily uncheck Scan in Sandbox. Scan again. This was the key workaround in our session, and the missing third-party instruments appeared afterward.
8. **Caution:** sandbox mode normally isolates faulty plug-ins; without it a problematic plug-in can crash the scan or application. Only scan trusted installed plug-ins, save first, and re-enable sandbox when practical for future scans. Manual Scan lets you choose when the next scan occurs. Uncheck forced-rescan options after the troubleshooting run.
9. If one plug-in still hangs, check its authorization or update/reinstall it via the vendor. If appropriate, temporarily move its VST file/bundle out of the scanned folder (do not delete it), then test scanning the remainder. Restore the file before using it. This isolation step was suggested but was not needed in our session.
10. If support requests it, enable Generate Scan Log; the log is located at `%APPDATA%\Cakewalk\Logs\VstScan.log`. Share only relevant details and remove private paths from public posts.

![Inactive scanner processes](screenshots/10-task-manager.webp)
*Task Manager during the apparent Fabric Electric Piano stall. Both scan processes had little or no activity.*

## 5. Load a real instrument and use your computer keyboard

1. Press B to open the plug-in Browser. Select Plugins → Instruments (keyboard icon).
2. Drag a genuine instrument (a piano or SkyWaves, for example) into an empty area of the track pane. Alternatively use Insert → Soft Synth; select Simple Instrument Track when offered. A simple instrument track combines MIDI input and the instrument's audio output in one track.
3. Open its interface and select an audible preset; complete activation if prompted.
4. Select the instrument track. Set its MIDI input to Virtual Controller → Omni (or an all-inputs/Omni choice that includes it). Omni accepts all MIDI channels.
5. Route its audio output to Master; route the Master bus to your selected speakers/headphones.
6. Turn on Input Echo. The control is beside the red Record Arm button; a blue A indicates automatic echo on the selected track. Hover to confirm the control's name and enable it if necessary. Ensure the track and Master are not muted, and check if another track is soloed.
7. Press Alt + 0 (zero), or choose Views → Virtual Controllers → Computer Keyboard. Give the window focus and play the letter keys displayed. Alt + Shift + 0 opens the alternate piano controller.
8. Use A S D F G H J K for the white-key positions and W E T Y U for black-key positions; use Z/X for octave down/up and C/V for velocity down/up as shown in your controller. Exact pitch depends on octave selection; follow the visible keyboard.
9. Arm the instrument track (red Record Arm), start recording with the transport Record button, focus the controller, perform a short test, then stop and play the MIDI clip back. Use the instrument track's meter and Master meter to confirm signal.
10. Disarm the track when not recording. MIDI is note/performance data, not sound itself; the instrument generates the actual audio.

![Virtual controller and track controls](screenshots/11-virtual-keyboard.webp)
*The virtual controller, red record arm and blue automatic input echo are visible in this earlier screenshot. Ignore the incorrectly named Aeronaut instrument track: use a real instrument here.*

### If you can record MIDI but cannot hear it

- If no MIDI clip is recorded: check controller focus, track input, arm and input echo.
- If MIDI records but the instrument meter does not move: open the instrument, choose a preset, check its activation and any buffer warning; test its own on-screen keys if present.
- If the instrument meter moves but Master does not: inspect track output, mute/solo and FX bypass.
- If Master moves but you hear nothing: check the Master hardware output, Playback Timing Master, Windows volume mixer, output device and headphone connection.
- Import a known-good audio file into an audio track (File → Import → Audio) as a playback test. In our session the WAV import did not work, but importing and playing an MP4 with its audio did; that confirmed speakers and general playback worked.
- Test a different genuine VST instrument before reinstalling anything. SkyWaves revealed our buffer problem and later worked with the new configuration.
- If an old plug-in instance remains silent after a driver fix, save the work, remove that instance from the synth rack and add a fresh one. Preserve any existing MIDI performance before removing tracks.

## 6. Add Aeronaut as an audio effect

1. If you previously enabled Configure as synth, undo that change: Utilities → Cakewalk Plug-in Manager → select Aeronaut (it may now be under VST3 Instruments) → Plug-in Properties → uncheck Configure as synth. Leave Enable as plug-in checked. Click OK. Restart Sonar if the browser does not refresh.
2. Remove any incorrect Aeronaut synth instance from the Synth Rack, preserving any MIDI clips you want to keep. Verify that Aeronaut is listed under VST3 Audio Effects.
3. Play your real instrument without effects and confirm you hear the dry signal.
4. In Plugins → FX, find Sampleson Aeronaut. Expand the instrument track or its Inspector to reveal the **audio FX bin**. Drag Aeronaut into that bin, not a MIDI FX bin. With separate MIDI/audio tracks, insert it on the synth's audio output track.
5. Open Aeronaut. Play or replay your instrument and experiment with its main transformation control and decay. Use Freeze/Eternize and the parallel looper if desired. Check the input and output, FX enable/bypass and mix controls; start with reasonable levels.
6. Compare the same performance with Aeronaut bypassed and enabled. Avoid clipping the Master. If the effect remains silent, bypass it first to verify dry sound.

![Aeronaut plug-in properties](screenshots/12-aeronaut-properties.webp)
*Correct classification: Configure as synth unchecked. Do not change unrelated options.*

![Aeronaut interface](screenshots/13-aeronaut-ui.webp)
*The effect processes incoming audio; its interface shows input/output, decay, Eternize and the parallel looper. This screenshot was taken during diagnosis, not as proof of the final routing.*

## 7. Import the film and record to picture

1. From your video editor (e.g. DaVinci Resolve), export a reference MP4: try 1080p H.264, matching the timeline frame rate, with 48 kHz audio if needed. This is a scoring reference, not the final delivery. Codec support varies, so try a smaller compatible export if necessary.
2. In Sonar, File → Import → Video. Select the reference file. If you need the dialogue or original sound, enable Import Audio Stream. Leave it off if you only need the picture.
3. Open Views → Video (Alt + Shift + 2) and position it alongside the Virtual Controller. Keep the original reference file in its location because the project references the video file.
4. Check the video begins at the intended timeline time and is synchronized during playback. Lower or mute the reference audio as appropriate.
5. Select the instrument track, enable input echo and arm it. Turn off the recording metronome if you prefer free timing (Project → Metronome).
6. Return to the start of the picture. Click transport Record, focus the virtual controller and perform while watching the film.
7. Stop and play back the take with the video. Repeat on additional tracks or edit your MIDI performance as desired.
8. MIDI captures notes and their timing; it does not necessarily capture mouse-driven Aeronaut freeze/loop gestures. For a reliable final result, record/automate supported FX parameters or render/capture the effected performance to audio and verify it. A realtime render may be necessary for live-dependent processing. Test the result before committing to a full take.
9. Save the project. Keep the source video and MIDI for future edits.

## 8. Export the score to your video editor

1. Mute the imported reference audio so you export the score only.
2. Set the export time range from the same picture start through the end (include silence at the beginning and enough room for the effect's decay or use an intentional fade).
3. Choose File → Export → Audio, select the Master/entire mix or the appropriate music bus, and export a stereo WAV at 48 kHz, 24-bit.
4. Listen to the exported WAV, especially any frozen layers or loops. If it differs from the live performance, render/capture the effect in real time and export that audio.
5. In Resolve, import the WAV and place it at the corresponding video/timeline start. Check synchronization throughout the film. Adjust the music level against dialogue and sound effects before delivering.

## Quick decision checklist

| Symptom | Check first |
| --- | --- |
| Only BandLab instruments appear | VST scan paths, scan completion, enabled/excluded list, browser category/layout |
| A VST scan is already running | Wait/check prompts, cancel, shut down and stop leftover scanner |
| Scan stuck on Fabric Electric Piano | Manual scan; supervised non-sandbox scan as a last troubleshooting step |
| Sampleson says buffer must be divisible by 8 | Actual buffer; 48 kHz fresh project; unused microphone input; driver mode |
| Rate says 48 kHz but buffer still says 441 | Default rate isn't the active configuration; close project, verify Windows and restart clean |
| MIDI is recorded but playback is silent | Test a real instrument, preset, meters and output routing |
| Aeronaut is absent from Instruments | Normal: look in FX; it is not a synth |
| Aeronaut is present but silent | Undo Configure as synth; feed it audio from a working instrument |
| Music export differs from live performance | Capture/render live FX behavior and verify the WAV |

## Reference links

- Cakewalk Sonar: https://www.cakewalk.com/sonar
- Cakewalk: VST settings — https://help.cakewalk.com/hc/en-us/articles/60344611784089-Configure-VST-Settings-in-Cakewalk-Sonar
- Cakewalk: driver modes — https://help.cakewalk.com/hc/en-us/articles/360034700013-Changing-Driver-Modes
- Cakewalk: computer keyboard — https://legacy.cakewalk.com/Documentation?help=NewFeatures.13.html&language=3&product=SONAR
- Cakewalk: video import — https://gaga.cakewalk.com/Documentation?help=Playback.42.html&language=3&product=CakewalkSonar
- Sampleson: Aeronaut — https://sampleson.com/aeronaut.html

Independent community guide by Cinematic DNA Lab. Product names and screenshots identify their respective software; no affiliation or endorsement is implied.
