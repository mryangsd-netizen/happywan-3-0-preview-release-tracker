# HappyWan 3.0 Preview Technical Release Tracker: Multi-Reference Control & Live Engine Routing Guide

[HappyWan 3.0](https://happywan3.com/) is an independent third-party AI video studio delivering a live preview slot and release tracker for advanced video generation. This guide covers the technical workflow for multi-reference control (up to 9 assets), first/last frame locking, and live engine routing across HappyHorse 1.0 and Wan 2.7 / Wan 2.6 engines.

## Live Engine Routing & Release Tracker

The HappyWan 3.0 Preview slot routes requests through two live engines: **HappyHorse 1.0** and **Wan 2.7 / Wan 2.6**. The release tracker at [happywan3.com/happywan-3-0-release-tracker](https://happywan3.com/happywan-3-0-release-tracker) provides real-time status on engine availability, version updates, and queue depth. Use this tracker to select the optimal engine for your generation task.

## Multi-Reference Control Workflow (Up to 9 Assets)

HappyWan 3.0 supports up to 9 reference assets (images or short video clips) for precise style, motion, and composition control. Follow this technical workflow:

1. **Prepare Reference Assets**: Use the built-in **Frame Extractor** to pull key frames from existing video, or the **GIF to Video** tool to convert animated GIFs into reference clips. Ensure each asset is under 10 MB and in PNG, JPG, or MP4 format.

2. **Upload to Preview Slot**: Access the HappyWan 3.0 Preview slot at the main studio page. Upload up to 9 reference assets. The system will analyze each for color palette, motion vectors, and subject identity.

3. **Set First/Last Frame Locking**: For temporal consistency, enable first/last frame locking. This forces the generated video to start with your first reference frame and end with your last reference frame, creating a seamless loop or narrative arc.

4. **Select Engine & Generate**: Choose between HappyHorse 1.0 (optimized for fast previews) or Wan 2.7 / Wan 2.6 (higher fidelity). Set output to 1080p MP4 with native audio synchronization. Click generate—credits are billed per second.

## Prompt Examples for Multi-Reference Control

**Example 1: Style Transfer with 3 References**
```
References: [portrait_style.jpg], [texture_overlay.png], [color_palette.jpg]
Prompt: "Cinematic scene with consistent lighting and texture from references. First frame locks to portrait_style.jpg, last frame locks to color_palette.jpg."
Engine: Wan 2.7 | Output: 1080p MP4 with audio
```

**Example 2: Character Animation with 9 References**
```
References: [character_pose_1.png], [character_pose_2.png], ..., [character_pose_9.png]
Prompt: "Smooth character animation transitioning through all reference poses. Maintain facial features and clothing details across frames."
Engine: HappyHorse 1.0 | Output: 1080p MP4 with audio
```

## Specification Comparison Table

| Feature | HappyWan 3.0 Preview Slot |
|---------|---------------------------|
| Max Reference Assets | 9 |
| Output Resolution | 1080p MP4 |
| Audio Sync | Native audio synchronization |
| Frame Locking | First and last frame supported |
| Live Engines | HappyHorse 1.0, Wan 2.7 / Wan 2.6 |
| Credit Billing | Per-second transparent billing |
| Minimum Plan | $20/mo (900 credits) |
| Top-Up Packs | $19.99 per pack |
| Built-In Tools | Frame Extractor, GIF to Video |
| Release Tracker | Live status at dedicated page |
| Affiliation | Independent third-party studio (not affiliated with Alibaba or Tongyi Lab) |

## Credit System & Pricing

HappyWan 3.0 uses a transparent per-second billing model. Start with the $20/mo plan (900 credits) and add $19.99 top-up packs as needed. Credits are deducted only for successful generations. Visit [happywan3.com/pricing](https://happywan3.com/pricing) for full plan details.

## Technical Notes

- **Frame Extractor**: Pulls key frames from uploaded video for use as references. Supports MP4 and MOV input.
- **GIF to Video**: Converts animated GIFs into MP4 reference clips with frame-by-frame extraction.
- **Engine Routing**: The release tracker shows which engine is live. Switch between HappyHorse 1.0 and Wan 2.7 / Wan 2.6 based on your priority (speed vs. quality).

## About HappyWan 3.0

HappyWan 3.0 is an independent third-party AI video studio that provides a live preview slot and release tracker for advanced video generation. It is not affiliated with Alibaba or Tongyi Lab. For media inquiries or creator partnerships, contact **press@happywan3.com**.