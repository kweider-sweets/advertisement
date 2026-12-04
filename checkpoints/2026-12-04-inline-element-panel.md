# Inline element editing

Replaced the selected-element modal with an embedded inspector panel. Canvas selection already synchronizes controls. Added immediate content editing for base and custom text layers, rotation slider/numeric angle and zero reset for text, images and ornaments. Motion details collapse to keep the three-step workflow accessible. Existing locks and assets preserved.

Browser demo: changed headline to Luxury Breakfast, verified numeric rotation 25 survives selection changes, reset to zero. Preview remained visible. Node selected-element tests include content persistence, rotation bounds, ornament preservation and locked layers. No cloud data was changed. Previous export path uses the same saved layer content and rotation in the shared renderer.
