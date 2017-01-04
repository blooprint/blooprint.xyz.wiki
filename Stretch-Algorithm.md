#Image Processing

This page is for mathematical details powering the stretch() algorithm.

Pixel manipulation is used to precisely align input image to output orientation.  Projector lens and camera lens are not perfectly in line, so the output image needs to account for the transformation from the input image.  More documentation on its derivation to come, but for now, know it just works.  This transformation is what turns the marker on the whiteboard into an exact replicated image but from the perspecive of the projector.  The projector then turns around and simply displays pure white space plus whatever hand-drawn designs in their exact physical location on the whiteboard where it was drawn by the user.