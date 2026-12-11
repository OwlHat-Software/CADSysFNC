<!-- Copied from VisualPlannerFNC\docs\library-changes\cadsysfnc_changes.md (its master), 2026-12-11.
     The status of each item is kept here. -->

| ID | Change | Priority | Status |
|---|---|---|---|
| CS-U1 | A layer can go back to not modified | Low | Done (ffed297) |
| CS-U2 | A hidden layer is hidden on paper too | High | Done (c97dd5e) |
| CS-U3 | A PDF whose pages differ by more than their sheet | Medium | Done (fa60770) |
| CS-U4 | The drawing's extension beyond 100 km | Medium | Done (db3f0b4) |
# CADSysFNC - changes wanted by VisualPlanner

Specified here, made in the CADSysFNC repository. Numbers `CS-Un` are VisualPlanner's own, to keep them apart from the
`CS-nn` numbers in Masterplanner's list.

## CS-U1 - A layer can go back to not modified

**Why:** `TLayers.SaveToJSON` writes the layers whose private `fModified` is set, and nothing clears it. Undo of the first
change to a layer (decision 0010, VP-044) can give the layer its default values back, but the layer stays in what the document
writes. The drawing looks and works the same; the file has one more layer entry than before the edit, so after that undo the
JSON is not exactly what it was. `uvp.undo.SetLayersText` works around it, and the test `NewLayerGoesBackInValue` records this
behaviour.

**Wanted:** `TLayers.Reset(const AIndex: Byte)`, or `TLayer.Reset`: the defaults of `TLayer.Create` and `fModified` False.

**Exit check:** a test in CADSysFNC; in VisualPlanner `SetLayersText` calls it, and `NewLayerGoesBackInValue` then checks the
whole document with `CheckStep`.

**Priority:** low. Nothing is wrong for the user.

**Status:** done in CADSysFNC, ffed297 (`TLayers.Reset`, `TLayer.Reset`). In VisualPlanner (2026-11-16): `SetLayersText`
resets a layer that is not in the image, and `NewLayerGoesBackInValue` checks the whole document with `CheckStep`.

## CS-U2 - A hidden layer is hidden on paper too

**Why:** Jacco (2026-11-16): in a paper view every layer is shown, also the ones switched off. The model view draws an object
only when `TLayers.SetCanvas` returns True (`TLayer.SetCanvas` answers the layer's `Visible`). On paper the answer is
dropped:

- `DrawSheetViewport` (`FMX.FNCCADSys4`, the model seen through a viewport) draws every object that is in the window and not
  in the view's `HiddenLayers` override, whatever the layer's own `Visible`;
- `CADDrawSheet` draws the sheet's own objects the same way.

Both go to the screen (the paper view), the print preview, the printer and the PDF writer, so a layer switched off in the
drawing still prints.

**Wanted:** in both loops `if ACAD.Layers.SetCanvas(ACanvas, TmpObj.Layer) then TmpObj.Draw(...)`, as the model view does.
A viewport's layer override (`UseLayerOverride`, `HiddenLayers`) keeps hiding more on top of that. Whether an override should
also be able to *show* a layer that is off in the drawing is not asked here (today it cannot either way on paper).

**Exit check:** a test in CADSysFNC: a sheet with a viewport and an object on a hidden layer draws nothing for it, on the
viewport and on the sheet; with the layer visible it does. In VisualPlanner: a paper view and its PDF of a drawing with a layer
switched off do not show that layer.

**Priority:** high. What is printed differs from what the user switched off.

**Status:** done in CADSysFNC, c97dd5e (2026-11-16): the two loops and also the page route and `CopyRectToCanvas`, with tests;
CADSysFNC keeps VisualPlanner's list in `docs\visualplanner-changes.md`. Checked in VisualPlanner (2026-11-16, `/titletest`
on Uithoorn): with the layer with the most objects switched off, its objects are gone from the paper view as PNG and as PDF
(both smaller; the PNG looked at), the rest of the paper view unchanged.

## CS-U3 - A PDF whose pages differ by more than their sheet

**Why:** decision 0013 (WP-10.1): VisualPlanner writes its scenes into one PDF, a page per scene. A scene is the same sheet (or
the same model window) on another date: the objects' appearance changes between pages. `CADSaveSheetsToPDF` and
`CADSavePagesToPDF` draw all pages in one call, with no moment for the caller to change the drawing between two pages, and
`CADSaveSheetsToPDF` takes each sheet once.

**Wanted:** a way to write a PDF page by page, the caller changing the drawing in between. For example a callback before each
page (`ABeforePage: reference to procedure(const AIndex: Integer)`) on both calls, and a way to give the same sheet (or the
same page setup) several times - or a small writer object: `Begin(AFileName)`, `AddSheet(ASheet)` /
`AddModelWindow(ARect, ASetup)` any number of times, `Finish`. The writer is the more general; either serves.

**Exit check:** a test in CADSysFNC: three pages of one sheet, the caller changing an object's colour before each, give a PDF
of three pages with the three colours. In VisualPlanner: *Scenes - Export...* to PDF writes one file with a page per scene.

**Priority:** medium. Until it is in, VisualPlanner writes a PDF per scene.

**Status:** done in CADSysFNC, fa60770 (`TCADPDFWriter`). In VisualPlanner (2026-11-16): *Scenes - Export...* to PDF writes
one file, a page per scene (`TVPScenePDF` in `uvp.scenes.output`); `/scenetest` on Uithoorn: one PDF of 4 pages for 4
scenes, on the model and on paper.

## CS-U4 - The drawing's extension beyond 100 km

**Why:** georeferencing (WP-16.1, decision 0021): a drawing in RD New in millimetres lies at x 0-300 km, y 300-620 km, so its
coordinates are 1.5E8 to 6.2E8. `TFNCCADCmp2D.GetExtension` (`DrawingExtension`) starts its union at
`Rect2D(MaxCoord, MaxCoord, MinCoord, MinCoord)`, and `MaxCoord`/`MinCoord` are +-1.0E8 (`FMX.FNCCS4BaseTypes`). A box whose
left edge is beyond 1E8 never lowers the start value, so the extension always reaches down to (1E8, 1E8):
`ZoomToExtension` showed hundreds of kilometres with the drawing a speck in a corner, and `TCADSheetViewport.EffectiveWindow`
falls back on the same wrong box.

**Wanted:** the union starts from the first counted object's box (or from +-`MaxDouble`), not from +-1E8. Worth a look while
there: other places that take `MaxCoord`/`MinCoord` as "beyond any drawing".

**Exit check:** a test in CADSysFNC: two lines at (155 000 000, 463 000 000) - (155 100 000, 463 075 000) and
(155 050 000, 462 990 000) - (155 060 000, 463 000 000) give exactly that box; Zoom all on such a drawing shows it with its
margin. In VisualPlanner: `uvp.cad.extent` and its callers go back to `DrawingExtension` / `ZoomToExtension`.

**Priority:** medium. VisualPlanner works around it (`VPDrawingExtension`, `VPZoomToDrawing` in `uvp.cad.extent`; test
`ExtentInRDCoordinates`); a paper viewport that frames nothing still falls back on the wrong box.

**Status:** done in CADSysFNC, db3f0b4 (2026-12-11). `DrawingExtension` (2D and 3D) starts its union from the first object that counts; with nothing counted it is inside out, as before (callers read that as empty), and now also with no objects at all, where it was left unset. `ZoomToExtension` with every layer off leaves the view alone instead of zooming to that inside-out box, and gives a single point a margin. Tests in `CADSys4.Tests.Sheets` (`TCADDrawingExtensionTests`): the two RD lines give exactly their box, in 2D and 3D, through a viewport that frames nothing, a page setup without a window and Zoom all. Looked at and left: `MaxCoord` as the pick distance when nothing is hit and as the snap origin's "not set" value (neither is a coordinate of the drawing), and the box a 3D object has between loading and its first `UpdateExtension` (+-1E8). Left for VisualPlanner: `uvp.cad.extent` and its callers back to `DrawingExtension` / `ZoomToExtension`.
