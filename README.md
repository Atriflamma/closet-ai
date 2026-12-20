# Closet AI (demo)

A phone-friendly web app that turns outfit photos into a digital closet.

- **Scan**: take or choose a photo. A free AI model running on your phone
  (SegFormer clothes model via Transformers.js) finds tops, bottoms, dresses,
  shoes, hats, bags, belts, scarves and sunglasses, and cuts each one out.
- **Fill in hidden parts**: fabric covered by an arm, hair or a bag is filled in
  so each piece shows whole.
- **Draw around it**: trace jewelry, socks or anything the AI missed.
- **Closet**: browse saved pieces by category. Photos stay on the device.
- **Body** (coming next): an estimated 3D body to try outfits on.

Everything is one file (`index.html`) with the AI model in `models/`. No build step.
