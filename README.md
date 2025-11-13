
<img width="1190" height="595" alt="Screenshot 2025-11-13 095605" src="https://github.com/user-attachments/assets/001dccd2-3026-4e7a-92aa-a63578ce031b" />

# MissileGuidanceSim
Missile Guidance Simulator with an Evading Target
## 🎯 Guidance Algorithms

### 1. Proportional Navigation (PN)

**Formula:** `a = N × Vc × λ̇`

**How it works:**
- Measures the rate of rotation of the line-of-sight (LOS) to the target
- Applies acceleration proportional to this rate
- Maintains constant LOS angle → collision course

**Best for:**
- Non-maneuvering targets
- Long-range intercepts
- Energy-efficient interception

**Real-world use:**
- AIM-9 Sidewinder
- RIM-7 Sea Sparrow
- Most air-to-air missiles

```
Missile ─────→ Target
         ↖     ↗
          ╲LOS/
           ↓ λ̇ (LOS rate)
If λ̇ = 0 → Collision course!
```

### 2. Augmented Proportional Navigation (APN)

**Formula:** `a = N × Vc × λ̇ + (N/2) × a_target`

**How it works:**
- Standard PN plus compensation for target acceleration
- Anticipates target maneuvers
- Reduces miss distance against evasive targets

**Best for:**
- Maneuvering targets
- Close-range intercepts
- High-agility threats

**Real-world use:**
- AIM-120 AMRAAM
- PAC-3 Patriot
- Modern anti-ballistic missiles

### 3. Pure Pursuit (PP)

**Strategy:** Always point directly at the target

**How it works:**
- Continuously adjusts heading to point at current target position
- Creates curved pursuit path (like a dog chasing a ball)
- Simple but inefficient

**Best for:**
- Slow-moving targets
- Situations where missile is much faster than target
- Simple autopilot systems

**Limitations:**
- Large lead errors at high crossing rates
- Wastes energy on curved paths
- Can miss fast-moving targets

```
Target ──→

   ↗  Missile follows curved path
  ↗   (inefficient)
 ↗
Missile
```

### 4. Command Guidance (CG)

**Strategy:** Predict intercept point and fly to it

**How it works:**
- Solves collision triangle to find intercept point
- Aims ahead of target (lead pursuit)
- Uses quadratic equation to compute intercept time

**Best for:**
- Predictable target trajectories
- Long-range planning
- Fuel-efficient intercepts

**Limitations:**
- Requires accurate velocity estimates
- Less effective against unpredictable maneuvers
- Needs frequent updates

**Mathematical approach:**
```
Given: r_missile, v_missile, r_target, v_target
Find: Time t when positions coincide

Solve: |r_target + v_target×t - r_missile - v_missile×t| = 0
```

---

## 🎮 Controls & Parameters

### Main Controls

| Control | Function | Default |
|---------|----------|---------|
| **Guidance Algorithm** | Selects guidance law | Proportional Navigation |
| **Target Behavior** | Sets evasion pattern | Constant Velocity |
| **Navigation Constant (N)** | PN aggressiveness | 4 |
| **Max Acceleration** | Missile g-limit | 20g |
| **Start Simulation** | Begins engagement | - |
| **Reset** | Clears and resets | - |

### Parameter Guide

#### Navigation Constant (N)

| Value | Behavior | Use Case |
|-------|----------|----------|
| **2-3** | Conservative, smooth | Long-range, non-maneuvering |
| **4** | Optimal (most common) | Standard intercepts |
| **5-6** | Aggressive, responsive | Close-range, evasive targets |

**Effects:**
- **Higher N:** Faster response, more aggressive turns, higher g-loads
- **Lower N:** Smoother trajectory, less overshoot, lower g-loads

#### Max Acceleration (g)

| Value | Description | Real-world Equivalent |
|-------|-------------|----------------------|
| **10g** | Low agility | Early missiles, large SAMs |
| **20g** | Standard | Modern air-to-air missiles |
| **30g** | High agility | Short-range dogfight missiles |
| **40g** | Extreme | Theoretical/experimental |

**1g = 9.81 m/s²**

### Target Behaviors Explained

#### 1. Constant Velocity
- Straight-line motion
- No evasion
- Tests basic intercept geometry
- **Difficulty:** ⭐☆☆☆☆

#### 2. Sinusoidal Evasion
- Smooth oscillating path
- Predictable pattern
- Mimics weaving aircraft
- **Difficulty:** ⭐⭐⭐☆☆

**Pattern:**
```
  ∧   ∧   ∧
 / \ / \ / \
/   ∨   ∨   \
```

#### 3. Random Maneuvers
- Unpredictable direction changes
- 5% chance per frame
- Tests adaptability
- **Difficulty:** ⭐⭐⭐⭐☆

#### 4. Jinking Pattern
- Rapid alternating maneuvers
- 0.5s period
- Hardest to intercept
- **Difficulty:** ⭐⭐⭐⭐⭐

**Pattern:**
```
UP → DOWN → UP → DOWN
 ↑     ↓     ↑     ↓
```

---
