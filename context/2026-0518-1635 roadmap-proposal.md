# Roadmap Proposal

- Created: 5/18/2026 16:35

## Purpose

This document proposes potential future roadmap items for the project based on onboarding observations, testing activity, and the current structure of the codebase. These items are not commitments; they are candidate directions for future development.

## Guiding Themes

Several themes emerged as likely priorities for future work:
- preserve the project’s approachable, lightweight structure
- improve interaction clarity and consistency
- expand gameplay variety without overcomplicating the codebase
- make balancing and maintenance easier over time
- improve the experience across both desktop and touch input paths

## Near-Term Opportunities

### 1. Interaction and Input Polish

The project supports keyboard, mouse, and touch, which is a strong feature, but also creates more opportunities for interaction edge cases.

Potential work:
- centralize interaction handling more clearly
- align all interaction prompts with actual gameplay conditions
- review mechanics that behave differently across desktop and touch
- improve interruption feedback for actions such as rescue

Value:
- reduces player confusion
- improves consistency across input modes
- makes future interaction work safer to implement

### 2. Mobile-Specific UX Improvements

Because the game includes touch support, mobile usability is a meaningful part of the roadmap.

Potential work:
- add touch-specific prompts where appropriate
- make interaction cues clearer for tap-and-hold actions
- refine touch movement and targeting behavior
- improve button sizing or placement if needed for smaller screens

Value:
- strengthens support for non-desktop play
- improves usability without changing the game’s core rules

### 3. Manual QA and Regression Checklist

The project appears well-suited to a lightweight manual testing process.

Potential work:
- define a small checklist for movement, shooting, rescue, level transitions, weapon switching, and touch interactions
- document core behaviors that should be verified after changes
- include cross-input checks for desktop and mobile

Value:
- reduces regressions in interaction-heavy systems
- provides a practical testing approach without requiring a large automation effort

### 4. Documentation Improvements

The project benefits from its simplicity, but documentation would make onboarding and maintenance easier.

Potential work:
- document game state transitions
- document file responsibilities
- document level configuration structure
- create a short interaction flow reference

Value:
- lowers future onboarding cost
- improves maintainability
- makes balancing and feature work easier to reason about

## Mid-Term Opportunities

### 5. Difficulty and Balance Pass

The project already includes level-based progression and numerical scaling, which creates a good foundation for targeted balance work.

Potential work:
- tune enemy counts, speed scaling, and health scaling by level
- smooth difficulty spikes between adjacent levels
- review weapon unlock pacing and ammo availability
- verify that rescue pressure feels fair alongside enemy pressure

Value:
- improves pacing
- makes progression feel more intentional
- helps preserve challenge without frustration

### 6. Expanded Enemy Variety

The game already has multiple enemy types, which makes it a strong candidate for further variety.

Potential work:
- add new enemy movement or attack patterns
- introduce stronger variants of existing enemies
- create milestone enemies or mini-boss encounters
- add enemy behaviors tied to specific map themes

Value:
- increases replayability
- adds tactical variety
- helps later levels feel distinct beyond numeric scaling

### 7. Expanded Weapon and Reward Systems

Weapons and chests already provide progression structure, so they offer a natural area for growth.

Potential work:
- add more weapon types
- add alternate weapon behaviors or tradeoffs
- introduce new chest reward categories such as healing or temporary buffs
- improve reward pacing by level or theme

Value:
- makes progression more satisfying
- adds build-style variety without requiring a full RPG system
- increases the strategic role of exploration and pickups

### 8. UI and HUD Polish

The project already includes a title screen, HUD, overlays, and credits, so presentation can be improved incrementally.

Potential work:
- add clearer weapon feedback in the HUD
- improve visibility of important status changes
- polish rescue feedback and interruption feedback
- consider minor visual enhancements such as icons or more distinct indicators

Value:
- improves readability
- strengthens player understanding of game state
- enhances perceived polish

## Long-Term Opportunities

### 9. More Content Modes

The current level-based structure could support larger content additions over time.

Potential work:
- add more levels
- add an endless or survival mode
- add challenge runs or themed variants
- add boss-focused stages or milestone encounters

Value:
- extends replay value
- broadens the project beyond the current campaign structure

### 10. More Biomes and Environmental Variety

Themes are already part of level configuration, which makes expanded world variety a natural future direction.

Potential work:
- add new biome themes
- create unique obstacle sets by theme
- introduce environmental hazards or map-specific pressure
- use environment design to support distinct level identities

Value:
- increases visual and gameplay variety
- strengthens progression identity across levels

### 11. Accessibility and Settings

As the project grows, player comfort and configurability become more important.

Potential work:
- add a pause/settings menu
- add sound and music controls
- explore remappable controls
- consider higher-contrast options or larger UI scaling

Value:
- improves usability
- broadens the range of players who can comfortably engage with the game

### 12. Developer Tools and Debug Support

Simple internal tools could provide outsized value for balancing and maintenance.

Potential work:
- add a debug overlay showing ranges, stats, and entity information
- add quick level select or weapon unlock toggles for testing
- expose balancing values in an easier-to-audit format

Value:
- speeds up testing and tuning
- reduces the cost of future iteration

## Suggested Prioritization

A practical prioritization could be:

### Phase 1: Stability and clarity
- interaction/input polish
- mobile UX improvements
- manual QA checklist
- documentation improvements

### Phase 2: Balance and depth
- difficulty tuning
- enemy variety expansion
- weapon/reward expansion
- HUD/UI polish

### Phase 3: Larger feature growth
- more levels or endless mode
- more biomes
- accessibility/settings
- developer/debug tools

## Recommendation

The strongest near-term roadmap direction is to focus on interaction clarity, mobile usability, and lightweight documentation/testing support. These areas offer a high return on effort because they improve the reliability of existing mechanics without requiring a major architectural rewrite.

After that, the next most natural area of growth is gameplay depth through enemy variety, balance passes, and progression expansion.

## Summary

The project already has a solid foundation: multiple enemy types, weapon progression, touch support, level themes, and a clear rescue-driven gameplay loop. The most promising roadmap strategy is to first strengthen clarity and maintainability, then expand gameplay variety and progression depth, and finally invest in larger content additions and quality-of-life systems.
