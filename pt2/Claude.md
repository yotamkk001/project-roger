# Project Roger: Master Implementation Guide

## 1. Project Overview
**Project Roger** is a high-end, 2D spatial web experience that functions as an interactive event website. Disguised as a top-down nautical game inspired by the world of *One Piece*, it rejects traditional DOM-based scrolling. Instead, users act as pirate captains navigating a vast, beautifully illustrated 2D ocean map to uncover event details (scavenger hunt mechanics) while experiencing the adrenaline, FOMO, and chaos of a global race.

## 2. Master Design References
**Presentation Deck (Strategy & Flow):** [Project Roger Design Deck](https://www.figma.com/deck/WeUaBg3Wsq3CtqYPEkzIKq)
**Design Source File (Assets & Pixels):** [Project Roger Design Source](https://www.figma.com/design/LKJWxISxKJp5tV9XwEc2EC/one-piece-brief?node-id=0-1&t=nOKCdUy8BIbB6mQt-1)

*Note for AI/Implementation:* 
*   Use the **Presentation Deck** to understand the high-level user journey, narrative goals, and overall architecture.
*   The **Design Source File** is the absolute source of truth for all spatial layouts, UI components, typography scaling, 2D map assets, and visual direction. All generated code (Tailwind classes, CSS, etc.) must perfectly match the properties, spacing, and styling defined in this source file.

## 3. Narrative & Thematic Core
*   **The World:** The Great Pirate Era (*One Piece*).
*   **The Vibe:** "Race and Panic." A fusion of the Golden Age of Piracy (lawlessness, high stakes), the California Gold Rush (FOMO, claim-jumping, urgency), and NASCAR (high-speed telemetry, aggressive crew branding).
*   **The Goal:** Transform passive event registration into an immersive rite of passage. 

## 4. User Flow & Architecture
The experience is strictly gated to ensure narrative immersion.

1.  **The Prologue (Zero-UI Hook):** A black screen with ambient ocean audio. Text reveals Gol D. Roger’s legendary last words: *"My treasure? If you want it, you can have it. Seek it out! I left everything I gathered together in one place."*
2.  **The Tavern (Registration/Gate):** First-person desk view. The user registers their "Captain's Name," selects a "Jolly Roger," and solves a narrative riddle to proceed (e.g., Q: *"I wore a crown but I ruled no land. I died with a smile and forced the world's hand. Whose era is this?"* A: *"Gol D. Roger"*). 
3.  **The Eyecatch Transition:** Upon solving the riddle, a wax seal stamps the screen. To mask the loading of high-res map assets, a classic 2D anime "Eyecatch" sprite animation plays—the user's Wanted Poster slams onto the screen, holds, and blows away.
4.  **The Open Sea (Scavenger Hunt):** The 2D top-down map is revealed. The user steers their ship using keyboard kinematics (simulated momentum and water friction applied to 2D coordinates). 
5.  **Diegetic Information Delivery:** Users navigate to specific illustrated islands (e.g., Yonaguni ruins, Shipyards) to open 2D parchment modals containing exact event times, coordinates, and rules.

## 5. Design System & Tokens
The UI relies on tactile, nostalgic historical interfaces overlaid on a rich 2D map.

*   **Colors:**
    *   `bg-abyssal` (`#0A192F`): Deep ocean background.
    *   `bg-parchment` (`#EAE0C8`): Primary modal/card background.
    *   `text-kraken` (`#1A1124`): Primary text (purple-tinted black).
    *   `accent-brass` (`#D4AF37`): Interactive elements, borders.
    *   `alert-marine` (`#8A0303`): Urgent alerts, scarcity timers.
*   **Typography:**
    *   *Narrative/Display:* `IM Fell English` or `Caveat` (Used for clues, stage titles; simulates "message in a bottle" letterpress/handwriting).
    *   *Data/Body:* `Inter` or `SF Pro` (Used for exact event dates, times, system UI; ensures modern web accessibility).
*   **Materiality & Effects:**
    *   No soft drop-shadows. Use harsh, directional lantern lighting (`box-shadow: 4px 4px 0px #1A1124`).
    *   Borders should simulate torn paper or oxidized brass frames.

## 6. HUD (Heads-Up Display) Layout
*   **Top-Bar (The Ticker):** A live/simulated scrolling text feed of competitor updates to induce FOMO.
*   **Top-Right (Captain's Log):** A fallback accessible menu containing a standard list-view of the schedule.
*   **Bottom-Left (The Log Pose):** A 2D stylized compass. It points toward the user's next objective, vibrating with CSS animations to simulate ship telemetry.
*   **Center (Contextual Overlays):** Proximity-based prompts (e.g., "Press SPACE to dock") and event schedule modals.

## 7. Technical Implementation Notes
*   **2D Map Environment:** The ocean is a large, draggable/navigable 2D spatial canvas. This can be implemented via a 2D WebGL library (like PixiJS or Phaser) for high-performance sprite rendering, or through advanced DOM manipulation (e.g., a massive `div` moved with Framer Motion) depending on asset weight.
*   **UI Layer:** Standard HTML/Tailwind CSS floating strictly above the map canvas (`z-index` layering).
*   **Animations:** Use CSS sprite sheets for the Eyecatch transition and CSS transforms for ship movement/turning to ensure smooth 60fps performance.