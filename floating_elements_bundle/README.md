# Floating elements (from the Gemini sheets), exact motion spec

Use ONLY these sprites. Do not draw or generate any other floating elements.
Each sprite is a transparent PNG at 2x of its display size. manifest.json lists, per event, per device ("laptop" base 1280x720, "phone" base 390x844):
 file, layer (0 far, 1 mid, 2 near), x, y (top-left in base px), w, h (display size in base px), rot0 (deg), spin, phase.
Scale every x, y, w, h by (viewportWidth/baseW) for laptop and by (viewportHeight/baseH) for phone. Use phone set when aspect < 3/4, else laptop set.

## Layers
- layer 0 (far): CSS filter blur(1.2px * scale), opacity 0.75, BEHIND banner/card.
- layer 1 (mid): behind banner/card.
- layer 2 (near): IN FRONT of banner/card and panel, at the screen edges.
- phere has only 2 pillar sprites on layer 1 (pillar:true): left and right edge, spin 0, sway 1.2deg instead of 4.

## Motion (t = seconds since the page became active, s = eased scroll progress through the page, 0..1)
SPEED = [0.35, 0.7, 1.15]
s = smoothstep(u) where u = scroll progress of this event page (0 at reveal, 1 at leave); on the way out ease back ~0.45 of it.
For each sprite, with l = layer:
 dy = -s * (pillar ? 0.35 : SPEED[l]) * D     in BASE px, where D = 330 on laptop and D = 165 on phone
 (then multiply by the viewport scale factor, like x, y, w, h)
 dy += sin(t*1.3 + phase) * (6 + 4*l)
 dx  = sin(t*0.9 + phase*2) * (5 + 3*l)
 rotation(deg) = rot0 + spin*s*70 + sin(t*1.1 + phase) * (pillar ? 1.2 : 4)
 opacity fade-in = clamp((t - 0.3 - 0.1*l) / 0.8, 0, 1)
Position = (x + dx, y + dy) in scaled px, transform-origin centre. Cap to ~14 sprites on phone (the phone set already has 14).
Respect prefers-reduced-motion: no idle sine, no scroll movement, just static at fade-in.

## Reveal between events
Circle reveal from the bottom centre: radius = p^1.5 * hypot(W/2, H) * 1.05, p 0..1 over 0.9 s.
