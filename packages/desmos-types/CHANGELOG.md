# Changelog

Each version records the Desmos commit its internal types were generated from.

## 1.13.64 (2026-12-18)

Regenerated for Desmos v1.13-prerelease, commit `5d177e1f6a1ee53675da93103a21608be44527a1`.

### Members added (53)

- `Controller.getDarkModeControl`
- `Controller.measuresAnglesInDegrees`
- `Controller.rewriteGeometryPoints`
- `Controller.toolsMakeComplexNumbers`
- `ExpressionModel.placeImageBehindGraph`
- `GrapherSettings.measureAnglesInDegrees`
- `GrapherSettings.toolsCreateComplex`
- `Grapher3D.contextLives`
- `MathFieldController.finishBlur`
- `MathFieldController.resetCursorForBlur`
- `BasicCalculatorController.focusLocation`
- `BasicCalculatorController.keypadAttentionManager`
- `BasicCalculatorController.areKeypadModeTabsEnabled`
- `BasicCalculatorController.canToggleKeypadFocus`
- `BasicCalculatorController.focusExpression`
- `BasicCalculatorController.focusFirstExpression`
- `BasicCalculatorController.getColorMode`
- `BasicCalculatorController.getConfiguredThemeColors`
- `BasicCalculatorController.getDarkModeControl`
- `BasicCalculatorController.getEditExpression`
- `BasicCalculatorController.getEditExpressionId`
- `BasicCalculatorController.getEditFocusLocation`
- `BasicCalculatorController.getEditMathquill`
- `BasicCalculatorController.getFocusableKeypadKeys`
- `BasicCalculatorController.getFocusedKeypadKey`
- `BasicCalculatorController.getKeyFocusHelper`
- `BasicCalculatorController.getKeypadBlocks`
- `BasicCalculatorController.getKeypadEntryKey`
- `BasicCalculatorController.getLastExpressionLocation`
- `BasicCalculatorController.getSelectedKeypadModeTab`
- `BasicCalculatorController.getThemeColors`
- `BasicCalculatorController.hasKeypadModeTabs`
- `BasicCalculatorController.isFocusInKeypad`
- `BasicCalculatorController.isKeypadElement`
- `BasicCalculatorController.isKeypadKeyFocusable`
- `BasicCalculatorController.isUnderKeypadAttention`
- `BasicCalculatorController.moveKeypadFocusPastEdge`
- `BasicCalculatorController.restoreState`
- `BasicCalculatorController.setFocusLocation`
- `ControllerGeoModel.isOtherKindThanToolsMake`
- …and 13 more

### Members removed (7)

- `Controller.getAllGeometryConstructionIds`
- `GrapherSettings.getConfiguredThemeColors`
- `GrapherSettings.isKeptLightByThemeColors`
- `MathFieldController.focusState`
- `MathFieldController.getFocusState`
- `BasicCalculatorController.getFocusedMathquill`
- `Grapher2DPoiLabelsLayer.stubBrailleController`

### Members with a different type (11)

- `Evaluator.readEvaluatorConfig`
- `BasicCalculatorController.areStatesDifferentEnoughForUndoRedo`
- `ControllerImageStore.load`
- `ControllerWizardModel.getEvaluationInfoForDistributionProp`
- `PrivateFragile.mathquillFocusHelper`
- `PrivateMathtools.Label`
- `PrivateMathtools.colorHelpers`
- `PrivateMathtools.replaceIdentifierWithLatex`
- `PrivateFragileKeys.basicCalculatorHotkeys`
- `TooltipProps.excludeFromTabOrder`
- `ExpressionViewMembers.getMathFieldFocusHelper`

### Actions added (16)

- `Action: "clear"`
- `Action: "clear-history"`
- `Action: "close-settings-menu"`
- `Action: "degrees"`
- `Action: "focus-last-expression"`
- `Action: "handle-braille-keyboard-event"`
- `Action: "open-settings-menu"`
- `Action: "return-focus-from-keypad"`
- `Action: "set-color-mode"`
- `Action: "set-item-place-image-behind-graph"`
- `Action: "set-state-from-api"`
- `Action: "toggle-keypad-focus"`
- `Action: "update-latex"`
- `Action: "update-options"`
- `MathFieldAction: "set-externally-edited"`
- `BasicCalculatorAction: "sync-keypad-focus"`

### Actions removed (38)

- `BasicCalculatorAction: "ABC"`
- `BasicCalculatorAction: "audio-trace-command"`
- `BasicCalculatorAction: "blur-focus-location"`
- `BasicCalculatorAction: "clear"`
- `BasicCalculatorAction: "clear-history"`
- `BasicCalculatorAction: "close-settings-menu"`
- `BasicCalculatorAction: "degrees"`
- `BasicCalculatorAction: "disable-settings-menu"`
- `BasicCalculatorAction: "enable-settings-menu"`
- `BasicCalculatorAction: "focus-first-expression"`
- `BasicCalculatorAction: "focus-last-expression"`
- `BasicCalculatorAction: "functions"`
- `BasicCalculatorAction: "handle-braille-keyboard-event"`
- `BasicCalculatorAction: "keypad/123"`
- `BasicCalculatorAction: "keypad/abc"`
- `BasicCalculatorAction: "keypad/audio"`
- `BasicCalculatorAction: "keypad/functions"`
- `BasicCalculatorAction: "keypad/set-minimized"`
- `BasicCalculatorAction: "keypad/shift"`
- `BasicCalculatorAction: "main"`
- `BasicCalculatorAction: "open-settings-menu"`
- `BasicCalculatorAction: "redo"`
- `BasicCalculatorAction: "set-blank"`
- `BasicCalculatorAction: "set-braille-mode"`
- `BasicCalculatorAction: "set-evaluation-copy-callback"`
- `BasicCalculatorAction: "set-replace-round-with-reciprocal"`
- `BasicCalculatorAction: "set-show-evaluation-copy-buttons"`
- `BasicCalculatorAction: "set-six-key-input"`
- `BasicCalculatorAction: "set-state-from-api"`
- `BasicCalculatorAction: "toggle-complex-allowed"`
- `BasicCalculatorAction: "toggle-complex-mode"`
- `BasicCalculatorAction: "toggle-fraction-evaluation"`
- `BasicCalculatorAction: "ui/container-resized"`
- `BasicCalculatorAction: "undo"`
- `BasicCalculatorAction: "update-degree-mode"`
- `BasicCalculatorAction: "update-language"`
- `BasicCalculatorAction: "update-latex"`
- `BasicCalculatorAction: "update-options"`

## 1.13.63 (2026-11-27)

Regenerated for Desmos v1.13-prerelease, commit `f60f9d5e53dd67c74d95be4923474b5e1638f9c7`.

No changes to the generated types.

## 1.13.62 (2026-11-26)

Regenerated for Desmos v1.13-prerelease, commit `5bc36c514a3b2ac666bbd2e703b6bf6663d6c045`.

No changes to the generated types.

## 1.13.61 (2026-11-26)

Regenerated for Desmos v1.13-prerelease, commit `d3546a19a8b8cd6939231cfa0d371aa0a6c36635`.

No changes to the generated types.

## 1.13.60 (2026-11-24)

Regenerated for Desmos v1.13-prerelease, commit `56395433c65c70555dbb91b7d20d804406ac42c7`.

### Members added (6)

- `Grapher2D.isSketchColoredByExpression`
- `Grapher3D.sentColorMode`
- `Grapher3D.darkModeBranches`
- `Grapher3D.displayGraphDataChanges`
- `Grapher3D.drawScreenshotToCanvas`
- `Grapher3D.isSketchColoredByExpression`

### Members removed (1)

- `Grapher2D.isColoredByExpression`

### Members with a different type (3)

- `Controller.getNoteTypingShortcut`
- `Grapher3D.getWorkerData`
- `PrivateMathtools.colorHelpers`

## 1.13.59 (2026-11-24)

Regenerated for Desmos v1.13-prerelease, commit `0de3e367b7c94d1fb87b551c70bbd0de63a50653`.

### Members with a different type (3)

- `ControllerImageStore.onImageDataLoaded`
- `ControllerImageStore.add`
- `ControllerImageStore.load`

## 1.13.58 (2026-11-24)

Regenerated for Desmos v1.13-prerelease, commit `097ed87d2ac0aa33b521685832dbbeb9e849ba66`.

### Members added (4)

- `Controller.legacyVectorUpdate`
- `Controller.getLegacyVectorMode`
- `Controller.isKeypadActivated`
- `GrapherSettings.legacyVectorMode`

### Members with a different type (1)

- `Evaluator.readEvaluatorConfig`

### Actions added (2)

- `Action: "apply-legacy-vector-update"`
- `Action: "update-legacy-vector-behavior"`

## 1.13.57 (2026-11-20)

Regenerated for Desmos v1.13-prerelease, commit `ece5222f87957e953f9397883764b58020d3d8d9`.

### Members added (14)

- `Controller.imageStore`
- `Controller.getImageStore`
- `Controller.insertUploadedImage`
- `ControllerImageStore.byKey`
- `ControllerImageStore.onImageDataLoaded`
- `ControllerImageStore.add`
- `ControllerImageStore.anyLoading`
- `ControllerImageStore.entries`
- `ControllerImageStore.getImageData`
- `ControllerImageStore.getSnapshot`
- `ControllerImageStore.load`
- `ControllerImageStore.restore`
- `ControllerImageStore.serialize`
- `ControllerImageStore.updateToState`

### Members with a different type (5)

- `Controller.getUndoRedoDiffState`
- `Controller.getUndoRedoFullState`
- `Evaluator.readEvaluatorConfig`
- `Grapher2D.getImageData`
- `Grapher3D.getImageData`

## 1.13.56 (2026-11-20)

Regenerated for Desmos v1.13-prerelease, commit `e1b566b8b1fecb3e2bd8c3279c6b6276ce8db5be`.

### Members added (1)

- `MathFieldController.selectedContentForCopy`

### Members removed (1)

- `MathFieldController.selectedLatex`

### Actions added (1)

- `MathFieldAction: "paste"`

## 1.13.55 (2026-11-19)

Regenerated for Desmos v1.13-prerelease, commit `10328ba0f54d274d4558ecc80096728068a11449`.

### Members added (1)

- `ControllerTokenController.getColorMode`

### Members with a different type (1)

- `PrivateMathtools.colorHelpers`

## 1.13.54 (2026-11-19)

Regenerated for Desmos v1.13-prerelease, commit `f6aa1eb3bae0e935f8f00d2574f474a660f8db17`.

### Members with a different type (1)

- `BasicCalculatorController.raw`

## 1.13.53 (2026-11-19)

Regenerated for Desmos v1.13-prerelease, commit `bb2225aa11765dd2fa7df49e8f618eaf38b5aaa4`.

No changes to the generated types.

## 1.13.52 (2026-11-18)

Regenerated for Desmos v1.13-prerelease, commit `8bf1ab7b51d3c8834a1ee5e99a8e53c93bb3f073`.

No changes to the generated types.

## 1.13.51 (2026-11-18)

Regenerated for Desmos v1.13-prerelease, commit `ff6400ef9aa98a37563ef4014e1fa3b122ad9229`.

No changes to the generated types.

## 1.13.50 (2026-11-18)

Regenerated for Desmos v1.13-prerelease, commit `708cae05bc1791060d18ee355f4fb29e9ae090a9`.

### Members added (10)

- `Controller.getColorMode`
- `Controller.getCurveDisplayColor`
- `Grapher2D.drawScreenshotToCanvas`
- `Grapher2D.isColoredByExpression`
- `GrapherSettings.getColorMode`
- `GrapherSettings.getConfiguredThemeColors`
- `GrapherSettings.getCurveDisplayColor`
- `GrapherSettings.getThemeColors`
- `GrapherSettings.isKeptLightByThemeColors`
- `GrapherSettings.whileTakingScreenshot`

### Members removed (3)

- `GrapherSettings.getConfiguredAccentColor`
- `GrapherSettings.getConfiguredBackgroundColor`
- `GrapherSettings.getConfiguredTextColor`

### Members with a different type (3)

- `Grapher2D.screenshotToCanvas`
- `Grapher2D.updateSketch`
- `PrivateMathtools.colorHelpers`

## 1.13.49 (2026-11-17)

Regenerated for Desmos v1.13-prerelease, commit `5301a3e6ba49ededbf2d90a1e8922cdc3fed85db`.

No changes to the generated types.

## 1.13.48 (2026-11-17)

Regenerated for Desmos v1.13-prerelease, commit `ac92d69416ec6ca4ee54516d4013416698261092`.

No changes to the generated types.

## 1.13.47 (2026-11-17)

Regenerated for Desmos v1.13-prerelease, commit `438701f09f154299db82743dc3a749a275e6b814`.

No changes to the generated types.

## 1.13.46 (2026-11-16)

Regenerated for Desmos v1.13-prerelease, commit `14ef502de97fac7e64ccd5ad55362021592c0244`.

No changes to the generated types.

## 1.13.45 (2026-11-13)

Regenerated for Desmos v1.13-prerelease, commit `98dce59b56b1b5ece1191f774d3621b4232db9fa`.

No changes to the generated types.

## 1.13.44 (2026-11-13)

Regenerated for Desmos v1.13-prerelease, commit `5961715d399df7a7187bf41dfdfa2168c42f22de`.

No changes to the generated types.

## 1.13.43 (2026-11-13)

Regenerated for Desmos v1.13-prerelease, commit `5caf2529052234f49732ce65216aed739c688732`.

No changes to the generated types.

## 1.13.42 (2026-11-12)

Regenerated for Desmos v1.13-prerelease, commit `27fe28e5bdcb0b7ecedcf691fcf9b946588ea194`.

### Members removed (1)

- `MathquillViewProps.noFadeout`

## 1.13.41 (2026-11-11)

Regenerated for Desmos v1.13-prerelease, commit `63083922a6ce7ceda07c2896580def5453c333bb`.

No changes to the generated types.

## 1.13.40 (2026-11-11)

Regenerated for Desmos v1.13-prerelease, commit `e20741624f6b3c9e3d25c4cadd8c8687d6a01623`.

No changes to the generated types.

## 1.13.39 (2026-11-10)

Regenerated for Desmos v1.13-prerelease, commit `e125a7cac927de02d513c45e9f7a41b3b8747e26`.

No changes to the generated types.

## 1.13.38 (2026-11-09)

Regenerated for Desmos v1.13-prerelease, commit `01c49dbed0ed05025dbb7926fb3044bc86ae1cbc`.

No changes to the generated types.

## 1.13.37 (2026-11-07)

Regenerated for Desmos v1.13-prerelease, commit `6dcca21b0561e707c27b377bb8b6bc637b412987`.

No changes to the generated types.

## 1.13.36 (2026-11-06)

Regenerated for Desmos v1.13-prerelease, commit `a438ce4084dbdf81405ceaed6788e00d14ca0071`.

No changes to the generated types.

## 1.13.35 (2026-11-06)

Regenerated for Desmos v1.13-prerelease, commit `1fe3567784bbbb5a48ed3198edfe4281a3df87b2`.

No changes to the generated types.

## 1.13.34 (2026-11-06)

Regenerated for Desmos v1.13-prerelease, commit `1d4e29b2b018e47662bb5c4aa63d4b820d81ce6c`.

No changes to the generated types.

## 1.13.33 (2026-11-05)

Regenerated for Desmos v1.13-prerelease, commit `abb95b355a45a0ebab6617fa2705c0ddd0803377`.

### Members removed (2)

- `Controller.areArrowsEnabled`
- `ControllerGeoModel.createTools`

## 1.13.32 (2026-11-04)

Regenerated for Desmos v1.13-prerelease, commit `9b9d55b574465884ba593cd077e37d76670544f2`.

No changes to the generated types.

## 1.13.31 (2026-11-04)

Regenerated for Desmos v1.13-prerelease, commit `7273abc4e2238602c9c5876a657895186ae3578e`.

No changes to the generated types.

## 1.13.30 (2026-11-03)

Regenerated for Desmos v1.13-prerelease, commit `22e2c3471120bfc9abd39305de79871f657e0c9a`.

### Members with a different type (1)

- `ControllerGeoModel.getOrCreatePointNearMouse`

## 1.13.29 (2026-11-03)

Regenerated for Desmos v1.13-prerelease, commit `f77d74ed4c9997c357b80ee6a6f9a65902d520a3`.

No changes to the generated types.

## 1.13.28 (2026-11-03)

Regenerated for Desmos v1.13-prerelease, commit `43a98842bdee46047401ead42e56ca4d8a16ecd9`.

No changes to the generated types.

## 1.13.27 (2026-11-03)

Regenerated for Desmos v1.13-prerelease, commit `b223c41543ad3b5edfbed978aea687eee9391938`.

No changes to the generated types.

## 1.13.26 (2026-11-02)

Regenerated for Desmos v1.13-prerelease, commit `8dbc4cd03671c7ff2e3eac15cdab354dbd5cebd3`.

No changes to the generated types.

## 1.13.25 (2026-11-01)

Regenerated for Desmos v1.13-prerelease, commit `a7da43be7581f2ca5b090fc8fa14f01de8507389`.

No changes to the generated types.

## 1.13.24 (2026-10-31)

Regenerated for Desmos v1.13-prerelease, commit `7eaca6fd4f03b8cb8d26581748a639f5babe18af`.

No changes to the generated types.

## 1.13.23 (2026-10-30)

Regenerated for Desmos v1.13-prerelease, commit `5d489132ce7e53565bc68218d23857a3ba4d5020`.

No changes to the generated types.

## 1.13.22 (2026-10-30)

Regenerated for Desmos v1.13-prerelease, commit `976de55bb824144d25723d9e16d11e625dd8d3a2`.

### Members added (3)

- `Controller.areArrowsEnabled`
- `BasicCalculatorController.hasAccentColor`
- `ControllerGeoModel.createTools`

## 1.13.21 (2026-10-30)

Regenerated for Desmos v1.13-prerelease, commit `f82f43220c7f1f5431e57e431ace564953009e6b`.

No changes to the generated types.

## 1.13.20 (2026-10-29)

Regenerated for Desmos v1.13-prerelease, commit `a47de559ae5f033908f76884ffd32620b48c9caa`.

### Members removed (14)

- `ControllerGeoModel.applyTransformation`
- `ControllerGeoModel.areAnyObjectsHovered`
- `ControllerGeoModel.deleteSelectedObjects`
- `ControllerGeoModel.getAdditionalTools`
- `ControllerGeoModel.getEnabledAdditionalTools`
- `ControllerGeoModel.getSelectedObjectIdsSorted`
- `ControllerGeoModel.getSelectedObjectIdsUnsorted`
- `ControllerGeoModel.getSelectionBox`
- `ControllerGeoModel.isAnyAdditionalToolEnabled`
- `ControllerGeoModel.isCreatingNewTransform`
- `ControllerGeoModel.isCurrentToolComplex`
- `ControllerGeoModel.isObjectSelected`
- `ControllerGeoModel.setObjectSelected`
- `ControllerGeoModel.setObjectsSelected`

## 1.13.19 (2026-10-29)

Regenerated for Desmos v1.13-prerelease, commit `185c615c7d09fb32978e5760ffe05e565c8c6181`.

No changes to the generated types.

## 1.13.18 (2026-10-28)

Regenerated for Desmos v1.13-prerelease, commit `e0922bf70df9e4a8ec15cc7b8954592bd7ae3ed8`.

### Members with a different type (1)

- `Evaluator.readEvaluatorConfig`

## 1.13.17 (2026-10-28)

Regenerated for Desmos v1.13-prerelease, commit `b42d1e6fcc7c913494edbb54e29e4902e27498be`.

### Members added (1)

- `Controller.getNoteTypingShortcut`

## 1.13.16 (2026-10-28)

Regenerated for Desmos v1.13-prerelease, commit `38adf974b7e0e76ee18b0294ceae30c23ae44dd4`.

No changes to the generated types.

## 1.13.15 (2026-10-28)

Regenerated for Desmos v1.13-prerelease, commit `473689ef27aa526cc2568d69a5a3529ca90910cf`.

No changes to the generated types.

## 1.13.14 (2026-10-27)

Regenerated for Desmos v1.13-prerelease, commit `47c93288727b4e62943f8a6f75e82e4bc6d84d39`.

No changes to the generated types.

## 1.13.13 (2026-10-27)

Regenerated for Desmos v1.13-prerelease, commit `a089786553ac2767f67123a7c29138c10d2d52d3`.

No changes to the generated types.

## 1.13.12 (2026-10-27)

Regenerated for Desmos v1.13-prerelease, commit `81870a09d2a33f5ca8db64dd08ec2d818552fda8`.

No changes to the generated types.

## 1.13.11 (2026-10-27)

Regenerated for Desmos v1.13-prerelease, commit `903a251e79203ebefe1ed9d4adb42bf2c6df86ba`.

No changes to the generated types.

## 1.13.10 (2026-10-27)

Regenerated for Desmos v1.13-prerelease, commit `ce410f3066502dcec89f003c1f8c3a05a49bcad1`.

No changes to the generated types.

## 1.13.9 (2026-10-26)

Regenerated for Desmos v1.13-prerelease, commit `7f0bcd732b59def63b568d6e527e004258e53995`.

No changes to the generated types.
