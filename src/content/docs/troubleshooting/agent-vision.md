---
title: "Agent Image Processing Failure"
description: Step by step guide to fix issues when an agent fails to process images in Evonic.
---

When using an agent with vision capabilities (image recognition), you may encounter a situation where the agent fails to process or "see" images you send. This guide will help you diagnose and fix the issue systematically.

## Common Symptoms

Before diving into fixes, recognize these symptoms:

- The agent replies as if it never received an image at all
- The agent responds with text like "I cannot see the image you sent"
- The agent only reads text but ignores image attachments
- No visible errors, but the agent does not describe the image content

---

## Root Cause

This issue is almost always caused by **vision configuration not being enabled** in one (or more) of these three places:

1. **Model Settings**: the model you are using must support and have vision enabled
2. **General Settings**: vision must be enabled at the system level
3. **Agent Settings**: each individual agent must have image processing enabled

All three settings must be **enabled**. If even one is off, the agent will not be able to process images.

---

## Step 1: Check Model Settings

Make sure the model you are using supports vision and the feature is enabled.

### How to Check:

1. Open the **Model Settings** page in the Evonic dashboard
2. Select the model your agent is using (e.g. Mimo v2.5, GPT-4 Vision, Claude, etc.)
3. Look for the toggle or checkbox for **Vision** or **Image Processing**
4. Make sure the toggle is set to **Enabled**

> **Note**: Not all models support vision. Models like GPT-4o, Claude 3.5 Sonnet, Gemini 1.5 Pro, and Llama 3.2 Vision have this capability. Text-only models like GPT-3.5 or Llama 3.1 (non-vision) cannot process images.

### If Your Model Does Not Support Vision:

- Switch to a vision-capable model from the available model list
- For local models, make sure you are using the vision variant (e.g. `llava` or `llama3.2-vision` instead of the text-only variant)

---

## Step 2: Check General Settings

After the model is enabled, make sure vision is also enabled at the system level.

### How to Check:

1. Open the **General Settings** page in the Evonic dashboard
2. Find the section related to **Vision**, **Image**, or **Multimodal**
3. Make sure the toggle or option for image processing is set to **Enabled**

This setting applies globally. If disabled here, no agent will be able to process images even if the model and agent settings are correct.

---

## Step 3: Check Agent Settings

The last and most commonly missed step: make sure the specific agent you are using has image processing enabled.

### How to Check:

1. Open the **Agents** page in the Evonic dashboard
2. Select the agent that is having the issue
3. Open the **Settings** or **Configuration** tab
4. Find the setting for **Image Processing**, **Vision**, or **Attachment Handling**
5. Make sure the option is set to **Enabled**

> **Tip**: If you are using multiple agents, check this setting for every agent that needs to process images. Vision settings are per-agent.

---

## Step 4: Verify After Fixing

After confirming all three settings above are enabled:

1. **Restart the agent** if needed (some changes require a restart)
2. Send a test image to the agent through the channel you normally use
3. Ask the agent to describe what is in the image
4. If the agent successfully describes the image, the issue is resolved

---

## Quick Checklist

Use this checklist to make sure nothing is missed:

- [ ] Model supports vision (GPT-4o, Claude, Gemini Vision, Llama Vision, etc.)
- [ ] Vision is enabled in **Model Settings**
- [ ] Vision is enabled in **General Settings**
- [ ] Image processing is enabled in **Agent Settings**
- [ ] Agent has been restarted after changes
- [ ] Test image was processed successfully

---

## How a Vision-Capable Model Receives Images

When the agent's model has **Vision Supported** enabled **and** the agent has **Vision enabled** switched on, Evonic attaches recent images to the request itself: the image is sent to the model as an `image_url` content part on a copy of the conversation. The model therefore sees the picture directly, in the same turn, and the attachment note does not ask it to call `describe_image`. The stored conversation keeps only the textual attachment note (`Attachment ID: N`), so history stays text-only.

Both switches must be on. Native image input is used only when:

- the selected model's **Vision Supported** flag is set in **System › Models**, and
- the agent's **Vision enabled** setting is on in the agent detail page, and
- the image belongs to one of the last three user turns.

The `describe_image` tool is the fallback for every other case:

- **The model does not support vision.** The image bytes are never sent, the attachment note asks the model to call `describe_image`, and that tool forwards the image to a vision model and returns a text description.
- **The agent's Vision enabled setting is off.** Native image input is skipped even when the model could see images, so no image part is attached. Any image part that still reaches the request is replaced by a note telling the model that image processing is disabled for this agent. `describe_image` is gated by the same flag and returns an error.
- **The image is older than the last three user turns.** Only recent images are attached inline; call `describe_image` again for an older attachment.

If a vision-capable model answers as if it never received the image, check both **Vision Supported** on the model and **Vision enabled** on the agent — native attachment needs both.

### The `image_input_mode` agent variable

Earlier releases also honoured an `image_input_mode` agent variable that could force the `describe_image` path (`image_input_mode=describe`) even for a vision-capable model. That variable was never exposed in the Variables editor and has been removed: the model's **Vision Supported** flag together with the agent's **Vision enabled** setting now fully decide how an image is delivered. A leftover `image_input_mode` entry in an agent's variables has no effect.

If a vision-capable model reports that it cannot see an image, make sure the agent's **Vision enabled** setting is on; that flag is checked before any image is attached.

---

## Vision Pipeline Fallbacks

*Introduced in v1.1.0. Reworked into a model chain in v1.8.0.*

Evonic includes a multi-layered vision fallback system to ensure image and video processing never stalls, even when the primary vision model is unavailable or rate-limited.

### How It Works

The tools try models in this order:

1. **The agent's own vision model**, when one is set on the agent
2. **The main model of the Vision chain** — configured in **System › General › Models & Routing**
3. **The Vision chain's fallbacks**, in order (up to five)
4. **The agent's current model**, if it supports vision
5. **Any enabled vision-capable model**, as a last resort

Models that are disabled, deleted or do not support vision are skipped, so one stale slot does not break the rest.

The `describe_image` and `describe_video` tools cascade through these automatically, so an agent does not return a "cannot see image" error because a model is temporarily unavailable.

### Configuration

Set the **Vision models** chain in **System › General › Models & Routing**. The picker only offers models with **Vision Supported** enabled, and the card shows an `n/max` fallback count.

See [Models: Main-Plus-Fallback Model Chains](/system/models#main-plus-fallback-model-chains) for the picker details.

### Auto-Conversion & Compression

- **Format conversion** — non-JPEG/PNG images (WebP, HEIC, BMP, etc.) are automatically converted to JPEG before being sent to the vision model, ensuring broad format compatibility
- **Image compression** — large images are automatically compressed to stay within model-specific size limits, preventing "image too large" errors

:::tip
If your agent still fails to process images after enabling all three settings, try sending a smaller or JPEG-format image to rule out conversion issues. The fallback system handles most transient failures, but persistent errors usually point to a configuration gap in Steps 1–4 above.
:::

---

## Still Having Issues?

If all three settings above are correct but the agent still cannot process images:

- **Check image format**: Make sure the image format is supported (JPEG, PNG, GIF, WebP are generally supported; special formats like HEIC may not be)
- **Check image size**: Some models have image size limits. Try sending a smaller resolution image
- **Check model connection**: If using a cloud model (API), make sure the internet connection is stable and the API key is valid
- **Check agent logs**: Open the agent logs to see if there are any specific errors related to image processing
- **Try a different channel**: If you are using WhatsApp, try sending the image through Telegram or web chat to isolate whether the issue is with the channel or the agent

