![](https://github.com/user-attachments/assets/274b62b0-5bd7-493c-8737-4a6e5093e2ba)

---

Inverse kinematics (IK) lets you animate a hand, foot, or tail by moving a control point. BetterModel adjusts the bones in the chain so the end follows that point. For example, moving a hand control makes the shoulder and elbow adjust to the new wrist position.

BetterModel **3.6.0** added support for **IK Pole** and **Lock IK Target Rotation**. [Changelog](https://github.com/toxicity188/BetterModel/blob/4128f2cea38e06690626d8b81afedad014af525f/changelog/3.6.0.md)

## 🧩 Blockbench elements

- **Bone** forms part of the IK chain. Each bone rotates around its pivot and can have child bones. [Blockbench Wiki](https://blockbench.net/wiki/guides/blockbench-overview-tips/#terminology)
- **Null Object** is a control point with no visible geometry. Assign it an **IK Target**, then animate its position to move the end of the chain. A separate Null Object can serve as the pole.
- **Locator** marks a position. Use it as an attachment point for effects such as particles or as a pole to steer the bend. [Blockbench Wiki](https://blockbench.net/wiki/guides/minecraft-particles-sounds/#adding-effect-keyframes)

## ⚙️ IK settings

In Blockbench 5.2, select the control **Null Object** and open the **Element** panel. [Blockbench release notes](https://github.com/JannisX11/blockbench/releases/tag/v5.2.0#inverse-kinematics-ik-upgrades)

- **IK Target** selects the end bone. Its pivot follows the control Null Object.
- **IK Source** selects the first bone in the chain. Choose an ancestor of the target bone. If you leave it blank, BetterModel uses the root bone of the target’s hierarchy.
- **IK Pole** sets the direction the chain bends. Place a Locator or a separate Null Object on the side where the elbow or knee should bend.
- **Lock IK Target Rotation** keeps the end bone’s animated rotation while IK moves its position. Turn it off to let the direction of the final segment influence the end bone’s rotation. BetterModel treats this setting as enabled when the `.bbmodel` file omits it.

## ✋ Example: Rig an arm

Set up the bones and controls in the Outliner:

```text
body
├── shoulder
│   └── elbow
│       └── wrist
├── hand_ik       [Null Object]
└── elbow_pole    [Locator or Null Object]
```

1. Place the `shoulder`, `elbow`, and `wrist` pivots at their joints.
2. Place `hand_ik` at the wrist pivot. Set **IK Source** to `shoulder` and **IK Target** to `wrist`.
3. Place `elbow_pole` on the side where the elbow should bend, away from the line between the shoulder and wrist. Assign it as the **IK Pole**.
4. In **Animate** mode, add position keyframes to `hand_ik`. To animate the bend direction too, use a Null Object for `elbow_pole` and add position keyframes to it.
5. Enable **Lock IK Target Rotation** if you want the wrist to keep its animated rotation. Save the project as a `.bbmodel` file.

### 🧙 Example model: Blue Wizard

In `blue_wizard.bbmodel`, `ponytail_ik` controls the end bone `ponytail_4`, and `ponytail_pole` sets the bend direction. The separate `ponytail_locator` marks a point under the end bone. Open the `idle`, `walk`, or `death` animation to see the controls in use. [Example model](https://github.com/toxicity188/BetterModel/blob/fb79b37b0a3e750f22bd0f6fc6c85abe80be5138/core/src/main/resources/blue_wizard.bbmodel)

## 🔍 How BetterModel applies IK

BetterModel starts from the current animation pose. It keeps the first pivot in place and preserves the distance between adjacent pivots while bringing the end as close as possible to the control point. When the chain can bend toward the pole, BetterModel adjusts the intermediate joints while keeping both endpoints in place.

## 🛠️ Troubleshooting

- **The chain does not move.** Check that **IK Target** is set and **IK Source** is an ancestor of the target. Make sure the chain contains at least two bones and the control Null Object sits outside the chain it drives.
- **The elbow or knee bends the wrong way.** Move the pole to the desired side of the chain. If the chain is fully extended, bring the control closer so the joints have room to bend.
- **The end bone stops short of the control.** Move the control within reach. IK preserves joint spacing, which limits how far the chain can extend.
- **The wrist or foot turns as the chain bends.** Enable **Lock IK Target Rotation** to keep the end bone’s animated rotation.