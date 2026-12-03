<h1 align="center">On1 Nonoir 2026 - AI Photo Noise Reduction Editor for Windows 10/11</h1>

<p align="center"><i>On1 Nonoir 2026 is a photo editing application built around noise reduction and detail recovery. It is made for photographers who shoot in low light, work with RAW files, and want cleaner images without losing texture or tone.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-1668b0?style=flat" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="On1 Nonoir 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://arkady35.github.io/on1-nonoir-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About On1 Nonoir 2026

On1 Nonoir 2026 is a Windows photo editor from On1 that focuses on removing digital noise from photographs, especially in low-light scenes and high-ISO RAW captures. What separates it from general-purpose editors is that noise reduction is the center of the workflow rather than an afterthought buried in a filter menu, and the AI models are tuned to clean up grain while keeping fine detail like skin pores, fabric texture, and hair strands intact. It also bundles tone recovery tools so shadow and highlight work happens alongside denoising instead of in a separate pass.

The program was built for photographers who come home from a dim wedding reception, a night street shoot, or a concert venue with hundreds of files that all need the same treatment. It opens RAW files from the major camera brands along with JPEG, TIFF, and PNG, and it handles batch queues so a whole card can be processed without clicking through images one by one. On a Windows machine it sits alongside a catalog tool or a pixel editor as the first stop for cleanup, or as a standalone editor for shooters who do not want a heavier suite.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit, version 1909 or later) | Windows 11 (64-bit, current release) |
| CPU | Intel Core i5 or AMD Ryzen 5, 4 cores | Intel Core i7 or AMD Ryzen 7, 8 cores or more |
| RAM | 8 GB | 16 GB or more for RAW batches |
| GPU | DirectX 12 compatible with 2 GB VRAM | Dedicated GPU with 6 GB VRAM or more |
| Storage | 10 GB free for install and cache | SSD with 30 GB free for scratch and previews |
| Camera support | Common RAW formats from major brands | Current camera RAW profiles via in-app update |

## What It Does

* Removes digital noise from RAW and JPEG photos using trained AI models that separate grain from real image detail.
* Recovers shadow and highlight information in underexposed or backlit frames without flattening contrast.
* Preserves fine texture in skin, hair, and fabric so portraits do not turn waxy after denoising.
* Processes folders of images in a batch queue with the same noise profile applied across the set.
* Previews edits at full resolution so you can judge grain removal before committing to an export.
* Exports finished files to JPEG, TIFF, or PNG with control over color space and output size.
* Reads camera metadata and applies lens and ISO information automatically when opening a file.

## Why It's Useful

If you have ever shot a portrait at ISO 6400 because the room was dark and the moment was not going to wait, you know the problem. The image is usable but the shadows are speckled and the skin looks rough. On1 Nonoir 2026 lets you pull that grain out without the smeared, plastic look that generic denoise sliders produce, because the model is trained to tell the difference between noise and actual detail.

Batch work is where it saves the most time. A wedding or event shoot can mean several hundred files with the same lighting conditions. Instead of opening each one and adjusting noise settings by hand, you set a profile once and let the queue run. The tone recovery tools also mean you are not bouncing between two applications to fix exposure and clean up noise in the same image.

The other quiet benefit is file handling. RAW files from newer cameras are heavy and often not supported by older editors. On1 Nonoir 2026 opens them directly and keeps the editing non-destructive, so the original file on disk is never touched. That matters when you are working from a card backup and do not want to risk the only copy.

## Getting Started

1. Download the installer from the On1 website and run it, accepting the default install location unless you have a reason to change it.
2. Launch On1 Nonoir 2026 and sign in with your On1 account, or start the trial if you have not purchased a license yet.
3. Open Settings > Performance and confirm the GPU acceleration toggle is on so previews render at full speed.
4. Drag a single noisy photo onto the canvas, then move the Noise Reduction slider until the grain fades but skin and fabric texture remain.
5. Press Export and save a JPEG to your desktop, then open it to confirm the cleanup looks right at 100 percent zoom.

## Common Tasks

**Clean up a low-light portrait.** Open the file, switch to the Noise Reduction panel, and raise the luminance slider while watching the skin preview. The detail slider underneath lets you bring texture back if the face starts to look smooth.

**Batch process a folder from an event shoot.** Go to File > Batch, add the folder, apply the noise profile you saved from a test image, and press Start. The queue runs through the folder and writes exports to the output path you set.

**Recover shadows in a backlit RAW file.** Open the image, go to the Tone panel, and lift the Shadows slider while pulling Highlights down. The denoise settings stay applied, so you can judge both fixes together.

**Export a TIFF for further editing.** Choose File > Export, set the format to TIFF, pick Adobe RGB if you plan to continue in another editor, and save. The original RAW stays untouched on disk.

## FAQ

### Does On1 Nonoir 2026 modify my original RAW files?

No. Edits are stored as instructions and the source file on disk is never overwritten. Exports create new files at the path you choose.

### Can I apply the same noise reduction settings to a whole folder?

Yes. Save a profile from a test image in the Noise Reduction panel, then load that profile in the batch queue and it applies to every file in the run.

### Does it work with RAW files from newer mirrorless cameras?

It supports RAW from the major brands, and On1 ships camera profile updates through the app. Run the update check under Help if a new camera body is not recognized.

### Can I use On1 Nonoir 2026 as a plugin inside Photoshop or Lightroom?

It installs as a standalone editor and also registers as a plugin for common host applications during setup. Check the plugin option in the installer if you want to round-trip files.

## Notes

On1 and Nonoir are trademarks of On1, Inc. Windows is a trademark of Microsoft Corporation. Camera brand and format names belong to their respective owners. Feature availability may differ between license tiers.