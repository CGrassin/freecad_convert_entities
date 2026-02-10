# Sketch Convert Entity for FreeCAD

Macro for FreeCAD 1.0.2 to import all edges of a sketch’s support face. 

This macro mimics the SOLIDWORKS behavior by automatically importing all edges from the face a sketch is attached to.

## Installation

1. Copy Sketch_ConvertEntities.FCMacro to your FreeCAD macros folder:
    * Windows: `C:\Users\<YourUsername>\AppData\Roaming\FreeCAD\Macro\`
    * Flatpack: `~/.var/app/org.freecad.FreeCAD/data/FreeCAD/Macro/`
    * Linux Non-Flatpak: `~/.FreeCAD/Macro/`
2. *Optional: assign to a toolbar button or hotkey.*

## Usage

1. Enter sketch edit mode on a sketch attached to a face.
2. Run the macro using the Macro menu or the toolbar/hotkey (if set). Edges from the face will be imported into the sketch as external geometry.

**Limitation:** Only imports geometry from the attached face. Edges from upstream features require a manually created ShapeBinder.

## License

MIT License — free to use, modify, and distribute.