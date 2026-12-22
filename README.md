# Iron Man HUD

Face-tracking Mark LXXXV (Mk85) Iron Man helmet HUD in the browser.

- 3D helmet fully enclosing your face, tracked with MediaPipe FaceMesh
- Expression tracking with neutral-face calibration
- Voice commands + wake mode ("Jarvis, ...")
- Procedural rock music and suit sound effects
- Repulsor, faceplate flip, snapshot
- FULL SUIT mode (button, B key, or "Jarvis, suit up"): the full CAD
  armour posed segment-by-segment from MediaPipe Pose body tracking, so
  it covers your torso, arms and legs and walks with you. Armour pieces
  fly in with servo/clank assembly sounds and an arc-reactor charge;
  footsteps clank as you walk. Step back so the camera sees your knees
  for the full effect. If a joint is occluded, that part falls back to
  a face-estimated body so coverage never collapses.

Open `index.html` or the live Vercel deployment, enable camera, and suit
up. All face/body processing is on-device.

Built by Isha Arjun — https://isha-arjun.vercel.app
