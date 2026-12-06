# Open Sap Meter Imaging Plan

**Status, December 2026:** Draft. In Phase 1, imaging is capture only. We collect consistent photos alongside every sap sample so we have a matched dataset before we analyze anything.

## Goal

Learn whether an affordable camera or phone can estimate leaf nitrogen well enough to tell a grower when to take a sap reading, using sap and lab results as the reference.

## Phase 1: capture with every sap sample

- **Photograph each sampled leaf before it is cut**, so every image matches a sap reading and, for some samples, a lab result.
- **Use two cameras:** a phone and a Raspberry Pi or Arduino camera.
- **Keep conditions consistent:** a gray and color reference card in every frame, the same distance and angle, and shade or a simple light box to avoid direct sun.
- **Photograph test strips** after each strip reading, to check whether a camera can read strip color.
- **Name files by sample ID**, so images, readings, and lab results link without extra work.
- **Store everything locally first**, on the phone and a farm laptop, then publish to this repository.

## Ground truth

- **Lab tissue nitrogen is the primary reference.**
- **Same leaf, every time:** each photographed leaf is the leaf sampled for sap and, on a subset, sent to the commercial lab.
- **One sample ID** links every photo, sap reading, and lab result.
- **Sap nitrate and handheld leaf-meter readings** support validation and flag confounds such as water stress, disease, variety, and time of day.

## Hardware testing

- **Cameras, Raspberry Pi, and Arduino boards**, compared for resolution and cost
- **Cases for weather protection** in the field
- **Battery and storage requirements**

## Phase 2: analysis

- Compare simple color measures from the images with sap nitrate and lab results.
- Test optical filters on the Raspberry Pi or Arduino and phone camera, starting from the light bands published research links to leaf nitrogen.
- Track what confuses the readings, such as water stress, disease, variety, and time of day.
- Publish the method, the dataset, and the results, including what did not work.

## What done looks like for Phase 1

- At least one season of matched photos, sap readings, and lab results from at least four of our seven test sites
- A one-page photo setup guide any grower can follow
