Apartment-Centric Urban Simulation

If it’s not fun to watch, it’s not ready to scale.

This slice answers one question only:
Is it compelling to watch a city live, decay, and misbehave on its own?

1. Core Fractal: Apartment Buildings

Apartment buildings are the atomic generator of the city.

They are:

Dense

Vertical

Socially mixed

Historically accurate

Perfect for emergent behavior

Everything else grows outward from them.

2. Apartment Building as a System Node
typedef struct {
    int id;
    int capacity;              // max residents
    int occupancy;             // current residents
    int stability;             // 0–100
    int heat;                  // attention level
    int access;                // proximity to roads/highways
    int decay;                 // structural + social decay
} ApartmentBuilding;


Apartments:

Spawn citizens

Accumulate heat

Generate incidents

Seed neighborhood personality

3. Citizen Archetypes (v1 Only)

No ethnicity. No caricatures.
Archetypes are behavioral, not representational.

3.1 Classic GTA3 Dude

Wanders

Fights occasionally

Responds strongly to chaos

High visibility

Low planning

Exists to make the city feel alive immediately.

3.2 Distribution Network Operatives (Mask Wearers)

Handled carefully and respectfully.

Design framing:

They wear masks to anonymize, not intimidate

Masks are procedural, not symbolic

Behavior is logistical, not violent

Behavior:

Travel along corridors

Use abandoned structures

Reduce volatility locally

Increase long-term influence

This mirrors real-world anonymity practices without naming or stereotyping.

3.3 Civilians (Background)

Commute

Idle

Flee

Absorb stress

Affect media perception

They are the audience of the city.

4. Abandoned Houses (Chaos Catalysts)

Abandoned houses are unstable nodes.

typedef struct {
    int flammability;
    int rumor_value;
    int decay;
} AbandonedHouse;

Emergent Rule (v1)

Some citizens randomly firebomb nearby abandoned houses

This is not player-triggered

It creates:

Heat spikes

Media events

Neighborhood fear

This makes the city feel dangerous without the player doing anything.

5. Warehouses & Corridors (Zoning Truth)

Warehouses never spawn randomly.

They exist in:

Clusters

Corridors

Adjacent to highways

At neighborhood edges

typedef struct {
    int active;        // in use or abandoned
    int traffic_level;
    int storage_value;
} Warehouse;


Warehouses:

Attract distribution archetypes

Lower neighborhood cohesion

Increase long-term attention

This respects Detroit zoning reality and prevents visual nonsense.

6. Highways as Conway’s Game of Life Operators

Highways are hard dividers.

Effects:

Split neighborhoods

Reduce cohesion across sides

Increase decay over time

Funnel movement

This is literally:

Conway’s Game of Life with concrete and asphalt.

Highways:

Kill neighborhoods slowly

Create dead zones

Spawn abandonment

Increase corridor behavior

7. Neighborhood Evolution (Emergent, No UI)

From these rules alone, you get:

Apartment clusters that thrive

Blocks that hollow out

Corridors that heat up

Zones that become infamous

Places no one goes anymore

No scripts.
No quests.
No dialogue.

8. Player Role in v1

The player:

Does nothing initially

Observes

Watches incidents ripple

Learns city logic

Develops intuition

This is intentional.

If it’s not fun before interaction, it won’t be fun after.

9. Visual Style (Locked)

Low-poly

Orthographic / isometric

Flat colors

Clear silhouettes

No textures required

Buildings should be readable from 10 seconds of watching.

10. Success Criteria (Very Important)

This slice is successful if:

✅ You can leave it running and keep watching
✅ Neighborhoods visibly diverge
✅ Fires cause lasting change
✅ Highways kill cohesion
✅ Warehouses feel “wrong” inside neighborhoods
✅ You feel stories forming without narration

If any of those fail, stop and fix.

11. Why This Is the Correct Starting Point

Minimal content

Maximum emergence

Detroit-specific without exploitation

Scales naturally into Red Gang / Purple Network / Media / Feds

Watchable (streamable, gif-able, pitchable)

This is the kind of prototype that makes people stop scrolling.

12. One-Line Summary

Apartment buildings are the seed.
Highways are the knife.
Everything else is consequence.