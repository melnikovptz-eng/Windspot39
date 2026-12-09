# BUFFY TASK 003 — Visual redesign and UI quality pass

**Project:** WINDSPOT 39  
**Priority:** High  
**Role:** Buffy is the Android implementation engineer. Product requirements and flight-safety semantics remain governed by the existing project specification.

## Goal

Turn the current visual concept into a polished, coherent Android interface for a free-paragliding weather application. Work visual-first: establish the visual language, implement the five primary screens consistently, then run UI verification and fix defects.

This task is not complete merely because an APK builds. It is complete only when the screens are visually coherent, all navigation works, screenshots have been reviewed, and the acceptance checklist below passes.

## Required documents and asset

Read before implementation:
- `README.md`
- `docs/TECHNICAL_SPEC.md`
- `docs/UX_AND_ARCHITECTURE.md`
- `docs/DESIGN_CONCEPT.md`
- `docs/RESEARCH_REPORT.md`
- `docs/OPEN_QUESTIONS.md`

Use the supplied vector asset sheet as the starting point for the visual language:
- `assets/design/WINDSPOT39_vector_assets.svg`

The SVG is a scalable vector reference containing a compass, wind-flow graphic, paraglider, terrain/start illustration, status indicators, spot marker, and weather/data micro-components. Reuse or faithfully translate these shapes into Android vector drawables/Compose Canvas as appropriate. Do not insert the entire presentation sheet as a screenshot or raster background.

## Visual issues to address in the current concept

These are design/concept risks, not claims that a completed APK has already been inspected:
1. The concept is still too schematic and generic; it needs a recognizable visual identity.
2. There is no consistent, finished icon/illustration family.
3. Information hierarchy is insufficiently defined for quick outdoor use.
4. Weather and spot cards need stronger composition and clearer grouping.
5. The compass is only a functional placeholder; it needs polished ticks, cardinal labels, heading indicator, and legible degrees.
6. The map concept lacks a defined visual treatment and clear distinction between verified locations and candidates.
7. Weather conditions need a coherent visual language without decorative clutter.
8. Loading, empty, stale, partial, error, and unverified states need deliberate designs.
9. Responsive behavior and text scaling are not fully specified.
10. The five screens must feel like one product, not unrelated mockups.

## Mandatory workflow

### Stage 1 — Design system
- Establish color, typography, spacing, shape, elevation, and icon rules.
- Keep the existing dark visual direction unless a documented reason supports a change.
- Suggested palette from the concept: background `#070B10`, card `#101821`, secondary surface `#16212C`, border `#23303D`, primary text `#EFF5FA`, secondary text `#8496A8`, wind accent `#4CC9F0`, verified match `#4ADE80`, needs-check `#F2B75C`, outside-range/error `#FB7185`.
- Define reusable components and consistent icon sizes.
- Maintain strong contrast and readable type in outdoor conditions.

### Stage 2 — Vector graphics
- Build a consistent set of compass, wind, paraglider, terrain/start, spot marker, weather, and status graphics.
- Use the supplied SVG as a visual reference.
- Provide distinct shapes and text labels for statuses; never communicate status by color alone.
- Keep decorative graphics subordinate to real weather information.

### Stage 3 — Today screen
- Make the primary weather opportunity and current conditions immediately understandable.
- Present wind speed, gusts, direction in degrees/cardinal form, relevant time window, source, and update time.
- Present spot cards with clear status and a short explanation.
- Ensure key information can be scanned quickly on a phone outdoors.
- Do not imply that a forecast is permission or a safety guarantee to fly.

### Stage 4 — Map screen
- Define a coherent map style and legible controls.
- Distinguish confirmed spots from unverified candidates by both marker shape and label.
- Do not invent markers or coordinates.
- Only enable navigation for confirmed coordinates.
- Design the selected-spot bottom sheet/card and its transition to spot details.

### Stage 5 — Spot details
- Present spot name, verified source/date, launch type, confirmed working sector, wind limits/parameters only when supported by evidence, and unknown fields honestly.
- Use a polished compass/sector visualization.
- Never substitute a town-center coordinate for a launch coordinate.
- Unverified configuration must never produce a positive green match.

### Stage 6 — Weather screen
- Design a readable hourly forecast and wind/gust/direction presentation.
- Include temperature, precipitation, cloud cover, and pressure where provided by the source.
- Separate forecast from observations.
- Show source and update time.
- Show altitude wind only if the selected source actually provides it.

### Stage 7 — Profile screen
- Make favorites, local notes/observations, settings, units, sources, and disclaimer easy to find.
- Account/login must not be required for core use.
- Keep the same component and typography system.

### Stage 8 — UI quality assurance
- Build and install the APK.
- Run the app in an emulator with hardware acceleration where available.
- Capture screenshots of all five primary sections and important states.
- Inspect clipping, overlaps, text scaling, contrast, touch targets, navigation, system bars, and different screen sizes.
- Fix every discovered visual or navigation defect.
- Repeat build → run → screenshots → review until the screens are consistent.
- Include a short QA report listing device/emulator, build result, tests performed, known issues, and screenshot locations.

## Product and data constraints — do not change

- The app is for free paragliding only.
- Do not add paragliding motor, social network, chat, or ratings features.
- Do not invent launch coordinates, sectors, limits, or verified status.
- Demo content must be explicitly labelled `DEMO`.
- Unverified spot/configuration data must result in `INSUFFICIENT_DATA`, never `MATCHES_CONFIG`.
- Keep forecast and observations separate.
- Keep the domain statuses `MATCHES_CONFIG`, `BORDERLINE`, `OUTSIDE_CONFIG`, and `INSUFFICIENT_DATA` with understandable text explanations.
- Preserve correct circular direction arithmetic across 0°/360°.
- Missing critical data, stale forecasts, or unverified launch parameters must not produce a positive match.
- The app informs; it does not authorize or certify a flight.

## Acceptance checklist

- [ ] Design tokens and reusable component rules are documented/implemented.
- [ ] Supplied SVG reference has been used appropriately as vector assets, not flattened into a screenshot.
- [ ] All five sections have a finished, consistent visual design.
- [ ] Compass and wind-direction visuals are legible and mathematically correct.
- [ ] Confirmed and unverified spots are visually distinct and labelled.
- [ ] No fabricated spot data or coordinates are shown as verified.
- [ ] All important states have designed UI: loading, empty, partial, stale, error, unverified.
- [ ] Bottom navigation and all screen transitions work.
- [ ] Text scaling, clipping, contrast, and touch targets have been checked.
- [ ] APK builds and installs successfully.
- [ ] Hardware-accelerated UI run performed where supported.
- [ ] Screenshots of all five sections and key states are committed or attached to the task report.
- [ ] QA report and remaining limitations are documented.

## Required delivery

Commit the implementation and supporting assets to the repository. In the completion report, provide:
1. commit SHA;
2. APK artifact location or release link;
3. screenshot locations;
4. QA/test results;
5. known limitations and any unresolved questions.

**Do not mark this task complete based only on documentation or a successful build.**
