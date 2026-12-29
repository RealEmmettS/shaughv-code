## Design motion around a visitor’s action

For CDN websites read `usage.site_defaults.motion_and_interaction` and follow
`usage.documentation.motion_and_interaction` to the [motion and interaction guide](https://cdn.shaughv.com/motion-and-interaction).
The [hosted mark and loader](https://cdn.shaughv.com/motion) keep their own
geometry, timing and reduced-motion behavior. Preserve the current site
requirements, typography, controls and footer whenever adopting a technique.

1. Strongly encourage bespoke interaction where it suits the audience, content
   and purpose. A reader might enjoy retracing a pencil line. Someone comparing
   figures may want the page to stay still. There is no minimum amount of motion
   or required pattern. For an interaction, explain what changes and what happens
   if someone interrupts it.
2. Design the desktop and phone compositions together. Keep the result available
   by touch and keyboard. Preserve focus and reading order, skip nonessential
   movement with reduced motion and provide useful initial HTML if scripts or
   artwork fail. Pause offscreen work and release resources on teardown.
3. Watch real clips in both directions, including a mid-gesture reversal.
   Inspect frames on either side of scene changes and at maximum reach. Check
   legibility, physical contact, responsiveness and frame pacing on mobile.
   Report what you tested and where gaps remain.

For original artwork, [Nano Banana](https://cdn.shaughv.com/recommended-skills/nano-banana/SKILL.md)
can prepare transparent elements, masks and depth maps.
[Nano Banana Parallax](https://cdn.shaughv.com/recommended-skills/nano-banana-parallax/SKILL.md)
helps plan layered scenes, reversible scroll and contrast checks. Both are
optional production tools. Use the [skills catalog](https://cdn.shaughv.com/recommended-skills/catalog.json)
for the matching ID, current download, digest, dependencies and setup notes.
Follow the approval process below. Keep credentials and generation calls out
of the delivered site. Keep official marks, live type and real UI intact.

### Study the puppets and the smaller responses

Look for a detail in the destination material that rewards close attention.
A quiet page can have an underline that follows focus, a small turn of an
illustrated dial or subtle feedback on a saved edit. The restraint can be
as specific to the subject as a fully animated scene.
Use the [rigging notes](https://cdn.shaughv.com/motion#inside-the-two-portfolios)
as examples. Their measurements belong to those drawings.

- In [Opening](https://cdn.shaughv.com/motion-studies#opening), inspect the
  eight strikes. Pin the three-part finger to the cap through 28 ms down,
  22 ms held and 32 ms up. Enter text once. Compare [Studio](https://cdn.shaughv.com/motion-studies#studio)
  with its 112 × 80 desktop on curved glass. Feed the display and cursor the same event.
- In [Contact desk](https://cdn.shaughv.com/motion-studies#contact-desk), aim
  from the shoulder through the index. Follow the target through a reversal.
  Let unreachable targets return the hand to work. Check the other arm and the mail window.
- At the [cutter](https://cdn.shaughv.com/motion-and-interaction#the-printmaker-at-work),
  use Joints and Close-up. Follow both cuffs, the grip, the cut across both
  margins and the pinch on one paper corner. Restore hidden layers before review.
- Isolate each [engraved joint](https://cdn.shaughv.com/motion-and-interaction#the-engraved-hand).
  In [Name](https://cdn.shaughv.com/motion-studies#name), compare a random
  adjustment, a poke with 120 ms of travel and a direct press. Take over from
  the visible pose, keep the letter targets still and let idle motion yield.
- Compare the [shop icons](https://cdn.shaughv.com/motion-studies#principles)
  and [archive prints](https://cdn.shaughv.com/motion-studies#archive-prints).
  Inspect each moving group, its axle, hover exit and keyboard focus. Let
  touch reveal the useful content without waiting for hover.

For detailed timing, grip and interruption examples, see the
[puppeteering notes and 45 examples](../references/motion.md).
A different subject needs its own response. In a music library, for example,
the selected track can drive a waveform, title and duration. Ignore late
callbacks for a track the listener has already left.

### Choose a working example

Open the [Motion player](https://cdn.shaughv.com/motion#try-the-motion-player).
Read `usage.motion_examples` in [tree.json](https://cdn.shaughv.com/tree.json).
Each key gives a direct `study` link, the source site in `url`, a visitor
`action` and three notes. The historical key `recreate` explains how the
original works. Use `adapt` to explore a different application and `verify`
to identify details worth checking. The scenes are examples of craft.
Derive the subject, composition and response from the new brief. If the
catalog predates this index, use [the full studies](https://cdn.shaughv.com/motion-studies)
and [rigs](https://cdn.shaughv.com/motion-and-interaction#extraction-rigging-and-puppeteering).
For a text-only client, read [the exported steps](https://cdn.shaughv.com/motion-studies.md).
Describe the source accurately and identify any untested behavior.

| Reference | Study keys | Relationship to preserve |
| --- | --- | --- |
| [Shaughv.com](https://shaughv.com/) | `opening`, `studio`, `printmaker`, `contact-desk` | Key travel, screen edit and finger meet on contact. Solve from the grip back to the elbow. Release the sheet only after both edges clear. |
| Print shop interactions | `principles`, `work-prints`, `drafting`, `shop-navigation`, `tasks`, `vintage-tasks` | Bind a drawing to reversible path distance or a single active item. Keep the finished marks and written status usable. |
| [Emmett’s portfolio](https://emmettshaughnessy.com/) | `hand`, `name`, `selected-work`, `toolkit`, `envelope`, `portfolio-navigation` | Nest moving joints inside fixed controls. Measure the type after loading fonts, propagate a press by distance and let input take over the visible pose. |
| Portfolio films and archive | `about-film`, `showreel`, `archive`, `archive-prints`, `projector` | Match poster and crop. Preserve selection across reflow. Pivot each moving SVG group on its actual axle or base. |
| Magic Pantry | `pantry-opening`, `pantry-tour`, `pantry-bag` | Keep real screens intact. Commit the latest decoded image with its caption. Let one selection set drive the illustration and count. |
| [Qork.me](https://qork.me/) | `paper-opening`, `paper-hinges`, `plane-and-wake`, `return-flight` | Hold type still, offset six overlapping sheets by depth and hinge local folds. Drive tail, wake, scale and unwrapped heading from the same path distance. |
| Qork state changes | `sealed-envelope`, `paper-passage`, `link-feedback`, `ink-and-light`, `lost-link` | Match the covered frame across views. Wait for real success. Roll only changed labels. Keep the HTML under masked light and stop the finite pointer trail. |
| [Giltpip](https://giltpip.shaughv.com/) · tools | `burnished-gold`, `binding-a-graft`, `picking-the-pear`, `pear-handoff` | Locate the contact first. Keep the polished patch on the surface, measure both ends of a cord, release a branch under load and keep one silhouette through a change of grip. |
| Giltpip · scale | `through-the-leaf`, `workshop-hoist`, `held-drawing`, `tilting-model` | Let a leaf become a mask. Derive wheel angle from rope travel. Match the four corners of the paper before changing cameras. Project feet and shadows with the model. |
| Giltpip · cause and timing | `pruning-shears`, `reading-stops`, `star-flight`, `watering-can` | Solve two wrists from one tool. Hand playback back to the reader. Measure a landing in actual type. Sample the earlier spout position for water already in flight. |

For [Giltpip](https://cdn.shaughv.com/motion#giltpip), select a pose and
scrub backward over the change of contact. Story shows position on the source
page. Time isolates a single gesture. [Trace the mechanics](https://cdn.shaughv.com/motion-and-interaction#giltpip)
from the driving object to the part that responds. Remeasure both after
layout changes. Preserve a complete painted pose until all its moving parts
are ready. An interaction as small as a line following a selected item can
use this approach.

Use [Qork’s frame studies](https://cdn.shaughv.com/motion-and-interaction#qorkme)
to inspect one depth at a time, scrub either side of the 960 ms seal and check
that only one glider appears during the flyby. These are local simulations.
Use sample data for demonstrations. Do not sign in, create links, or change
accounts to inspect a transition.

Follow [Make the technique repeatable](https://cdn.shaughv.com/motion#make-the-technique-repeatable).
Record the destination, visitor goal, permitted art, coordinate system, fixed
anchor, moving point, state owner, event that changes the result, limits and
interruption rule. Recompute anchors and travel on the new art. Keep the
example timings as references. Show editable source, desktop and phone clips
and frames just before, at and after contact. Include an interrupted pass,
keyboard, touch, reduced motion, missing artwork and what remains untested.

### Carry a technique into original work

Follow `usage.documentation.motion_studies` to [Motion studies](https://cdn.shaughv.com/motion-studies).
Read [How to use a study](https://cdn.shaughv.com/motion-studies#how-to-use-a-study)
and the individual study’s instructions. Choose the example by what the
visitor controls. Try it with labels on, then turn them off to judge whether
the effect explains itself. If only the written guide is available, identify
which behavior still needs a live check.

1. For a walkthrough, name the study and link to it. Explain the trigger,
   the changing value, the visible response and the rule that keeps the
   pieces together. Distinguish what you observed from how you would build it.
2. Prototype a response to a real action in the destination project.
   Use one state value to drive related outputs. Define its limits and what
   happens on release, reversal, resize and a second input during playback.
3. To invent a variation, keep the relationship and choose a new subject.
   The print shop’s reversible drawing could become a trail guide. As a
   visitor changes distance, reveal the route to that point and update
   the elevation label from the same distance. Use actual route data.
4. Verify the first, middle and last states in both directions. Stop halfway
   and change the input. Confirm that touch and keyboard reach the same
   results, reduced motion shows the selected state immediately and a
   useful static view survives missing assets or scripts.

### Extract and animate a character or prop

Read [Extraction, rigging and puppeteering](https://cdn.shaughv.com/motion-and-interaction#extraction-rigging-and-puppeteering).
For downloads, look up `nano-banana` and `nano-banana-parallax` in the catalog
and offer each entry’s current `download_url` with its digest. The
[picker](https://cdn.shaughv.com/recommended-skills) also lists setup options.

1. Preserve a complete still. At [Shaughv’s desk](https://shaughv.com/),
   Nano Banana SVG traces define the fingers and key tops. Use those outlines
   to cut shaded pixels from the art. Record each piece’s crop, original
   position and joint pins in a common coordinate system.
2. Move the piece aside. Paint what it uncovered on a separate layer aligned
   with the still. The printmaker’s shirt, far arm, board and bare handle
   need this repair so the moving hand leaves no hole or duplicate behind.
3. Pivot solid pieces around their pins, overlap the joins and drive both
   sides of a contact from one event. Depress the key and type on screen
   when the fingertip lands. Separate paper only after the blade crosses it.
   Check the reach, contact, release and return in slow motion.

For a simpler rig, [Emmett’s pointing hand](https://emmettshaughnessy.com/)
uses three overlapping CSS clips of one PNG engraving. The wrist, finger and
tip rotate around separate origins. Use that approach when a small bend
can stay within the overlap.
