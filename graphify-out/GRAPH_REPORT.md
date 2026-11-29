# Graph Report - workspace  (2026-11-29)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 1241 nodes · 3077 edges · 51 communities (25 shown, 26 thin omitted)
- Extraction: 98% EXTRACTED · 2% INFERRED · 0% AMBIGUOUS · INFERRED: 72 edges (avg confidence: 0.83)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `a3a4d744`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9
- Community 10
- Community 11
- Community 13
- Community 14
- Community 15
- Community 16
- Community 17
- Community 18
- Community 19
- Community 22
- Community 23
- Community 24
- Community 25
- Community 26
- Community 27
- Community 28
- Community 29
- Community 30
- Community 31
- Community 32
- Community 33
- Community 34
- Community 35
- Community 37
- Community 38
- Community 39
- Community 40
- Community 41
- Community 42
- Community 43
- Community 44
- Community 45
- Community 46
- Community 47
- Community 48

## God Nodes (most connected - your core abstractions)
1. `StandViewModel` - 91 edges
2. `ContentRepository` - 39 edges
3. `StandScreen()` - 34 edges
4. `UploadManager` - 33 edges
5. `StandPlayer` - 26 edges
6. `StandUiState` - 18 edges
7. `UpdatePolicyTest` - 18 edges
8. `handler()` - 17 edges
9. `FakeApi` - 16 edges
10. `OnboardingState` - 16 edges

## Surprising Connections (you probably didn't know these)
- `StandScreen()` --calls--> `StageCoords`  [INFERRED]
  app/src/main/java/com/aerocell/stand/ui/StandScreen.kt → app/src/main/java/com/aerocell/stand/ui/MainMenu.kt
- `UploadManager` --calls--> `OwnTrackConfig`  [INFERRED]
  app/src/main/java/com/aerocell/stand/upload/UploadManager.kt → app/src/main/java/com/aerocell/stand/upload/OwnTrackReset.kt
- `UploadManager` --calls--> `UploadGate`  [INFERRED]
  app/src/main/java/com/aerocell/stand/upload/UploadManager.kt → app/src/main/java/com/aerocell/stand/upload/UploadGate.kt
- `WebPanelHost()` --calls--> `menuSpring()`  [INFERRED]
  app/src/main/java/com/aerocell/stand/ui/WebPanel.kt → app/src/main/java/com/aerocell/stand/ui/MainMenu.kt
- `StandScreen()` --calls--> `IdleOverlay()`  [INFERRED]
  app/src/main/java/com/aerocell/stand/ui/StandScreen.kt → app/src/main/java/com/aerocell/stand/ui/IdleScreen.kt

## Import Cycles
- None detected.

## Communities (51 total, 26 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.06
Nodes (52): delete_keys(), event_body(), event_headers(), event_method(), event_path(), event_query(), expired(), extension_of() (+44 more)

### Community 1 - "Community 1"
Cohesion: 0.05
Nodes (42): HintGesture, StandUiState, BackArrowButton(), ComparisonTileContent(), InsetRoundShape, MainMenu(), menuSpring(), PressableTile() (+34 more)

### Community 2 - "Community 2"
Cohesion: 0.07
Nodes (11): AudioFeed, rememberStageFx(), ShockShader, StageFx, BalanceShare, BassBand, KickDetector, KickEnvelope (+3 more)

### Community 3 - "Community 3"
Cohesion: 0.07
Nodes (20): NetworkCallback, CheckOrigin, BACKGROUND, MANUAL, STARTUP, QuietHours, RestartOutcome, EXPIRED (+12 more)

### Community 4 - "Community 4"
Cohesion: 0.09
Nodes (11): StandApplication, ApkInfo, ContentConfig, ContentFile, ContentManifest, ContentManifestParser, IdleConfig, ContentRepository (+3 more)

### Community 5 - "Community 5"
Cohesion: 0.08
Nodes (14): UploadPageHtml, UploadServer, CacheTempFileManager, TempFile, UploadDecision, Accept, Reject, UploadReject (+6 more)

### Community 6 - "Community 6"
Cohesion: 0.07
Nodes (9): AppScreen, COMPARISON, MENU, ScreenRules, UploadTokens, ScreenRulesTest, ContentManifestParserTest, IdleConfigParserTest (+1 more)

### Community 7 - "Community 7"
Cohesion: 0.05
Nodes (25): modalMessage(), OwnTrackModal(), activeStep(), CheckMark(), Holder2, Segment(), StepItem(), StepStatus (+17 more)

### Community 9 - "Community 9"
Cohesion: 0.07
Nodes (14): WebPanelState, BlockedToast(), createKioskWebView(), WebChromeClient, WebViewClient, destroyAndWipe(), OfflineScreen(), stepBack() (+6 more)

### Community 10 - "Community 10"
Cohesion: 0.13
Nodes (5): DomainAllowlist, LinksConfig, WebLink, DomainAllowlistTest, LinksConfigParserTest

### Community 13 - "Community 13"
Cohesion: 0.11
Nodes (7): CloudUploadTransportTest, Listener, FakeApi, Listener, Listener, Listener, Listener

### Community 14 - "Community 14"
Cohesion: 0.08
Nodes (3): boundsIn(), lerpColor(), StageCoords

### Community 16 - "Community 16"
Cohesion: 0.10
Nodes (4): IdleBrandFallback(), IdleChrome(), IdleOverlay(), IdleVideoPlaylist()

### Community 19 - "Community 19"
Cohesion: 0.14
Nodes (4): ReadyApk, SyncState, UpdateFlagStore, Flag

### Community 22 - "Community 22"
Cohesion: 0.21
Nodes (7): Onboarding, OnboardingState, StandMode, COMPARE, HINT, IDLE, OnboardingTest

### Community 25 - "Community 25"
Cohesion: 0.24
Nodes (5): UploadGate, Decision, KeepQr, Show, UploadGateTest

### Community 26 - "Community 26"
Cohesion: 0.20
Nodes (4): CloudUploadApiClient, optText(), parseProgress(), CloudStatusParseTest

### Community 29 - "Community 29"
Cohesion: 0.23
Nodes (3): CloudStatus, CloudUploadApi, CloudUploadTransport

### Community 30 - "Community 30"
Cohesion: 0.24
Nodes (3): OwnTrackConfig, OwnTrackReset, OwnTrackResetTest

### Community 32 - "Community 32"
Cohesion: 0.29
Nodes (9): Fail(), Get-ApkPath(), Get-DeviceList(), Get-Prop(), Invoke-Adb(), Show-Diagnostics(), Start-AdbServer(), Wait-ForDevice() (+1 more)

### Community 35 - "Community 35"
Cohesion: 0.24
Nodes (9): UpdateScreenPhase, DONE, INSTALLING, PREPARING, UpdateScreenState, Holder, mutableHolder(), UpdateScreen() (+1 more)

### Community 37 - "Community 37"
Cohesion: 0.36
Nodes (3): LocalHttpUploadTransport, UploadLink, LocalHttpUploadTransportTest

### Community 39 - "Community 39"
Cohesion: 0.33
Nodes (4): StandTrack, Classical, Club, Rock

### Community 43 - "Community 43"
Cohesion: 0.67
Nodes (5): bind_role(), die(), json_id(), log(), deploy_upload_function.sh script

### Community 46 - "Community 46"
Cohesion: 0.50
Nodes (4): MenuTile, CALCULATOR, CATALOG, COMPARISON

## Knowledge Gaps
- **40 isolated node(s):** `KeepQr`, `BadToken`, `BadType`, `Empty`, `TooLarge` (+35 more)
  These have ≤1 connection - possible missing edges. (Counts symbols only; 240 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **26 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `StandViewModel` connect `Community 11` to `Community 33`, `Community 1`, `Community 3`, `Community 34`, `Community 4`, `Community 39`, `Community 7`, `Community 9`, `Community 44`, `Community 15`, `Community 17`, `Community 18`, `Community 19`, `Community 22`, `Community 23`, `Community 27`?**
  _High betweenness centrality (0.147) - this node is a cross-community bridge._
- **Are the 19 inferred relationships involving `StandScreen()` (e.g. with `.onLogoLongPress()` and `IdleOverlay()`) actually correct?**
  _`StandScreen()` has 19 INFERRED edges - model-reasoned connections that need verification._
- **What connects `KeepQr`, `BadToken`, `BadType` to the rest of the system?**
  _40 weakly-connected nodes found - possible missing edges._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.05842259006815969 - nodes in this community are weakly interconnected._
- **Why does `UploadManager` connect `Community 17` to `Community 33`, `Community 7`, `Community 11`, `Community 44`, `Community 25`, `Community 28`, `Community 30`, `Community 31`?**
  _High betweenness centrality (0.138) - this node is a cross-community bridge._
- **Are the 3 inferred relationships involving `UploadManager` (e.g. with `OwnTrackConfig` and `UploadGate`) actually correct?**
  _`UploadManager` has 3 INFERRED edges - model-reasoned connections that need verification._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.05109218807848945 - nodes in this community are weakly interconnected._