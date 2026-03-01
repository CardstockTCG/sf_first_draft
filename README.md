# DashTCG — Draft + Play Rules (20 Vitality)

## Deck Construction (Draft)

- **Main Deck:** 30 cards (from the cards you drafted)
- **Sideboard:** Any drafted cards not in your main deck
- No other cards may be added.

---

## Game Setup

- Determine the first player by dice roll. The first player skips their Battle Phase on their first turn.
- Each player starts with **20 Vitality**.
- Each player shuffles their deck and draws **4 cards**.

---

## Field Layout (Per Player)

- 3 **Champion Zones**
- 3 **Charm/Ward Zones** (the backrow)
- 1 **Arena** (for Stadiums)

---

## Card Types

### Champion

Has:

- Stage (1, 2, or 3)
- Element
- Lineage
- ATK
- DEF

> **Note:** Element and Lineage interact with upgrade costs and card effects as specified on individual cards.

### Charm (Stage 1)

- **Instant:** Resolves immediately, then goes to discard.
- **Gear:** Stays in a Charm/Ward Zone, attached to a Champion.
- **Stadium:** Stays in the Arena. Each player may have one Stadium active at a time. Both Stadiums affect all cards on the field for both players.

### Ward (Stage 1)

- Set face-down in a Charm/Ward Zone.
- Revealed and resolved when its **Requirement** condition is met (as written on the card). Wards with no Requirement can be activated freely.
- Goes to discard after resolving.

---

## Keywords

### Retire

Send a card from the field to the discard pile.

### Release

Retire a Champion you control to pay a cost.

---

## Turn Structure

1. **Draw Phase:** Draw until you have 5 cards in hand. If you already have 5 or more cards, draw exactly 1.
2. **Main Phase:** Deploy Champions, play Charms, set Wards face-down, switch Champion modes.
3. **Battle Phase:** Attack with Champions. _(Skipped by the first player on their first turn.)_
4. **End Phase:** End your turn.

---

## Deployment

### Champions

- **Stage 1:** Deploy from hand to a Champion Zone (unlimited per turn). Champions enter play in **Attack Mode** by default.
  - If all 3 Champion Zones are occupied, you may still deploy — but you must first Retire one of your existing Champions to make room.

- **Stage 2 (Upgrade):**
  Release 1 Champion you control, then deploy the Stage 2 Champion to a Champion Zone.

- **Stage 3 (Upgrade):**
  Release either:
  - 1 Stage 2 Champion, **or**
  - 2 Stage 1 Champions

  Then deploy the Stage 3 Champion to a Champion Zone.

> Released Champions can be of any Stage unless a card's text specifies otherwise. Cards may also require a specific Lineage or Element to Release. A Champion in Defense Mode can still be Released.

### Charms

- **Instants:** Play from hand into a Charm/Ward Zone — resolves immediately, then goes to discard. Can only be played during your Main Phase.
- **Gears:** Play to a Charm/Ward Zone — stays in play, attached to a Champion. Multiple Gears may be attached to the same Champion. When a Champion is retired, all attached Gears go to discard.
- **Stadiums:** Play to your Arena. If you already control a Stadium, discard it first. Each player may have one Stadium active. Both Stadiums affect all cards on the field for both players.

### Wards

- Set face-down in a Charm/Ward Zone during your Main Phase.
- Revealed and resolved when the Requirement written on the card is met. Wards with no Requirement can be activated after meeting activation requirements and first being set face down. A ward can not be activated the turn it is set.
- Goes to discard after resolving.

---

## Champion Modes

Each Champion on the field is either in **Attack Mode** or **Defense Mode**.

- Champions enter play in **Attack Mode** by default.
- During your Main Phase, you may switch a Champion's mode once per turn.
- **Attack Mode:** The Champion can attack during your Battle Phase.
- **Defense Mode:** The Champion cannot attack. When attacked, DEF is used instead of ATK.

---

## Battle

Each of your Champions in **Attack Mode** may attack **once per turn** during your Battle Phase.

When a Champion attacks, choose one:

- Attack a Champion your opponent controls, **or**
- Attack directly (only if your opponent controls no Champions)

### Resolving a Champion Attack

Battle resolution depends on the **defending Champion's mode**:

| Defending Mode   | Resolution | Outcome                                                                  |
| ---------------- | ---------- | ------------------------------------------------------------------------ |
| **Attack Mode**  | ATK vs ATK | Higher ATK wins; losing Champion is Retired. On a tie, both are Retired. |
| **Defense Mode** | ATK vs DEF | If ATK > DEF, defender is Retired. If ATK ≤ DEF, nothing happens.        |

---

## Damage Calculation

### Direct Attack

The attacking Champion deals **Stage + 1** damage to the opponent.

### Retiring an Attack Mode Champion

If the attacker Retires an Attack Mode Champion (and is not itself Retired):

- Attacker deals damage equal to its **Stage**.

### Retiring a Defense Mode Champion

If the attacker Retires a Defense Mode Champion:

- **No Vitality damage is dealt.**

### Both Champions Retired (ATK Tie)

If both Champions are Retired simultaneously in an ATK vs ATK battle:

- The player whose Champion had the **higher Stage** deals damage equal to the **difference** in Stages.
- If both Champions are the same Stage, no Vitality damage is dealt.

### Damage Examples

| Scenario                                | Damage                       |
| --------------------------------------- | ---------------------------- |
| Stage 3 direct attack                   | 4 damage to opponent         |
| Stage 2 retires an Attack Mode champion | 2 damage to opponent         |
| Stage 1 direct attack                   | 2 damage to opponent         |
| Stage 3 retires a Defense Mode champion | No damage                    |
| Stage 3 vs Stage 1 tie (both retired)   | 2 damage to Stage 1's player |
| Stage 2 vs Stage 2 tie (both retired)   | No damage                    |

---

## Winning

You win if:

- Your opponent's Vitality reaches **0**, **or**
- Your opponent cannot draw a card when required.
