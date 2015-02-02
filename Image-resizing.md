Image resizing types:
* **0: NO_RESIZE**
* **1: FORCE_MEASURES.** Resize mode FORCE_MEASURES sets the image to the desired size. DOES NOT preserve original aspect ratio. Best for fixed size images like banners.
* **2: INSET.** Resize mode INSET sets the image to the desired size. Preserves original aspect ratio so it might not fill the box. Best for large thumbnails.
* **3: INSET_FILL_WHITE.** Resize mode INSET_FILL_WHITE sets the image to the desired size. Preserves original aspect ratio and adds white color to the background in order to fill the box. Best for small thumbnails.
* **4: OUTBOUNDS_FILL_WHITE.** Outbound resizing.
* **5: OUTBOUND_CROP.** Resize mode 5 sets the image to the desired size. Preserves original aspect ratio and crops image for only get this area.

Usage example:

```twig
<img 
    class="img-responsive center-block"
    alt="{{product.name}}"
    src="{{ product.images|length > 0 ? product.images.first|resize({
        'width': 372,
        'height': 291,
        'type': 5
    }) : 'http://placehold.it/372x291' }}"  >