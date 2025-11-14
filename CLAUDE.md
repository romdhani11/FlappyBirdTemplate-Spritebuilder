# CLAUDE.md - FlappyBird SpriteBuilder Project

## Project Overview

This is a **FlappyBird clone** built with **SpriteBuilder 1.3.6** and **Cocos2D 3.4.3** for iOS (with Android support via Apportable). The project demonstrates a hybrid development approach combining visual scene design in SpriteBuilder with Objective-C game logic.

**Technology Stack:**
- SpriteBuilder 1.3.6 (Visual scene editor)
- Cocos2D-iPhone 3.4.3 (2D game framework)
- Objective-C (All application code)
- Chipmunk Physics 7 (2D physics simulation)
- Apportable SDK (iOS to Android cross-platform)

**Key Features:**
- Physics-based character movement
- Infinite scrolling parallax backgrounds
- Procedural obstacle generation
- Touch-based controls
- Score tracking system

---

## Repository Structure

```
FlappyBirdTemplate-Spritebuilder/
├── .git/                           # Git repository
├── .gitignore                      # Git exclusion rules
├── README.md                       # Project documentation
├── GamePreview.gif                 # Preview animation
└── FlappyBird.spritebuilder/      # Main project directory
    ├── FlappyBird.xcodeproj/      # Xcode project
    ├── FlappyBird.ccbproj         # SpriteBuilder project config
    ├── FlappyBird.approj/         # Apportable Android config
    ├── Source/                     # Application source code
    │   ├── main.m                 # iOS entry point
    │   ├── AppDelegate.h/m        # App lifecycle
    │   ├── GamePlayScene.h/m      # Base gameplay scene
    │   ├── MainScene.h/m          # Main game implementation
    │   ├── Character.h/m          # Player character
    │   ├── Obstacle.h/m           # Pipe obstacles
    │   ├── Goal.h/m               # Score triggers
    │   ├── Resources/             # App resources & published assets
    │   │   ├── Info.plist         # iOS configuration
    │   │   ├── Published-iOS/     # Compiled SpriteBuilder assets
    │   │   ├── Published-Android/ # Android assets
    │   │   └── Icons/             # App icons
    │   └── libs/                  # Third-party libraries
    │       └── cocos2d-iphone/    # Cocos2D framework (18MB)
    ├── SpriteBuilder Resources/   # Visual scene files (source)
    │   ├── Character.ccb          # Character scene (XML)
    │   ├── MainScene.ccb          # Main scene (XML)
    │   ├── Obstacle.ccb           # Obstacle prefab (XML)
    │   ├── FlappyBirdArtPack/     # Game art assets (PNG)
    │   └── ccbResources/          # SpriteBuilder UI components
    └── Packages/                  # Packaged resources (.sbpack)
```

---

## Core Components

### 1. Application Entry & Lifecycle

**`Source/main.m`**
- Standard iOS application entry point
- Launches `UIApplicationMain` with `AppController`

**`Source/AppDelegate.h/m`**
- Class: `AppController : CCAppDelegate`
- Configures Cocos2D using `configCocos2d.plist` settings
- Handles platform-specific setup (iOS/Android)
- Loads initial scene via `CCBReader loadAsScene:@"MainScene"`
- Location: FlappyBird.spritebuilder/Source/AppDelegate.m:27

### 2. Game Scene Architecture

**`Source/GamePlayScene.h/m`**
- Class: `GamePlayScene : CCNode <CCPhysicsCollisionDelegate>`
- Base class for gameplay scenes
- Defines drawing order enum for z-ordering:
  - `DrawingOrderPipes` (back)
  - `DrawingOrderGround` (middle)
  - `DrawingOrderHero` (front)
- Declares interface: `initialize`, `addObstacle`, `showScore`
- Location: FlappyBird.spritebuilder/Source/GamePlayScene.h:12

**`Source/MainScene.h/m`**
- Class: `MainScene : GamePlayScene`
- Main game implementation (primary gameplay logic)
- Key responsibilities:
  - Game loop management (60 FPS update cycle)
  - Infinite scrolling system (ground & obstacles)
  - Physics collision handling
  - Obstacle spawning and removal
  - Score tracking and UI updates
  - Game over detection and restart
- Key instance variables:
  - `_ground1`, `_ground2` - Scrolling ground sprites
  - `_obstacles` - Mutable array of active obstacles
  - `_gameOver` - Game state flag
  - `points` - Current score
- Location: FlappyBird.spritebuilder/Source/MainScene.m

### 3. Game Entities

**`Source/Character.h/m`**
- Class: `Character : CCSprite`
- Player character controller
- Initial position: (115, 250)
- Physics: Rigid body with collision type "character"
- Key method: `flap()` applies upward impulse (400 units)
- Lifecycle: `didLoadFromCCB` for initialization after scene load
- Location: FlappyBird.spritebuilder/Source/Character.m:13

**`Source/Obstacle.h/m`**
- Class: `Obstacle : CCNode`
- Procedurally positioned pipe obstacles
- Contains `_topPipe` and `_bottomPipe` nodes
- Random Y positioning: 200-380 range
- Physics: Sensor bodies (trigger collisions, don't block)
- Collision type: "level"
- Location: FlappyBird.spritebuilder/Source/Obstacle.m:19

**`Source/Goal.h/m`**
- Class: `Goal : CCNode`
- Invisible scoring trigger between pipes
- Physics: Sensor body with collision type "goal"
- Triggers score increment when character passes through
- Location: FlappyBird.spritebuilder/Source/Goal.m:13

---

## Development Workflows

### SpriteBuilder Workflow

1. **Visual Scene Design** (SpriteBuilder Editor)
   - Edit `.ccb` files in `SpriteBuilder Resources/`
   - Design layouts, position sprites, configure physics
   - Save changes to `.ccbproj` project

2. **Publishing Assets**
   - SpriteBuilder compiles `.ccb` → `.ccbi` (binary format)
   - Published to `Source/Resources/Published-iOS/`
   - Auto-generates multiple resolutions for different devices

3. **Code Integration**
   - Load scenes: `[CCBReader loadAsScene:@"SceneName"]`
   - Load prefabs: `[CCBReader load:@"PrefabName"]`
   - Implement `didLoadFromCCB` for post-load initialization

### Xcode Development Workflow

1. **Code Changes**
   - Edit Objective-C files in `Source/`
   - Follow existing patterns (see Code Conventions below)
   - Use Xcode project at `FlappyBird.xcodeproj/`

2. **Build & Test**
   - Target: FlappyBird (iOS 8+)
   - Scheme: `FlappyBird.xcscheme`
   - Run in iOS Simulator or device

3. **Asset Updates**
   - Add/modify art in `SpriteBuilder Resources/FlappyBirdArtPack/`
   - Republish in SpriteBuilder
   - Assets auto-sync to `Published-iOS/`

### Git Workflow

**Current Branch:** `claude/claude-md-mhy69w2jsz00fqec-01QRVh5mKCZbTZRLUVgBpQ7Q`

**Branch Naming Convention:** `claude/claude-md-{session-id}`

**Commit Guidelines:**
- Write clear, descriptive commit messages
- Focus on "why" rather than "what"
- Stage relevant files only (avoid committing build artifacts)

**Push Command:**
```bash
git push -u origin claude/claude-md-mhy69w2jsz00fqec-01QRVh5mKCZbTZRLUVgBpQ7Q
```

---

## Code Conventions & Patterns

### 1. SpriteBuilder Integration Pattern

**Lifecycle Hook:**
```objc
- (void)didLoadFromCCB {
    // Initialization after scene/node loaded from SpriteBuilder
    // Called automatically by CCBReader
}
```

**Scene Loading:**
```objc
// Load entire scene
CCScene *scene = [CCBReader loadAsScene:@"MainScene"];
[[CCDirector sharedDirector] replaceScene:scene];

// Load prefab/node
Obstacle *obstacle = (Obstacle *)[CCBReader load:@"Obstacle"];
[_physicsNode addChild:obstacle];
```

### 2. Physics Collision Pattern

**Collision Types:**
- `"character"` - Player character
- `"level"` - Obstacles and ground
- `"goal"` - Scoring zones

**Delegate Implementation:**
```objc
@interface MainScene : GamePlayScene <CCPhysicsCollisionDelegate>

// Method naming: ccPhysicsCollisionBegin:typeA:typeB:
-(BOOL)ccPhysicsCollisionBegin:(CCPhysicsCollisionPair*)pair
                     character:(CCSprite*)character
                         level:(CCNode*)level {
    // Handle collision
    return YES;  // Process collision
}
```

**Sensor Bodies:** Use for trigger zones (non-blocking):
```objc
physicsBody.sensor = YES;
physicsBody.collisionType = @"goal";
```

### 3. Drawing Order Management

**Z-Order Enum:**
```objc
typedef NS_ENUM(NSInteger, DrawingOrder) {
    DrawingOrderPipes,      // Back layer
    DrawingOrderGround,     // Middle layer
    DrawingOrderHero        // Front layer
};
```

**Usage:**
```objc
character.zOrder = DrawingOrderHero;
obstacle.zOrder = DrawingOrderPipes;
```

### 4. Infinite Scrolling Pattern

**Two-Sprite Loop:**
```objc
// Use two ground sprites for seamless scrolling
_grounds = @[_ground1, _ground2];

// In update: method
for (CCNode *ground in _grounds) {
    CGPoint groundScreenPosition = [_physicsNode convertToWorldSpace:ground.position];
    if (groundScreenPosition.x <= (-1 * ground.contentSize.width)) {
        ground.position = ccp(ground.position.x + 2 * ground.contentSize.width,
                             ground.position.y);
    }
}
```

**Apply Pattern To:**
- Ground sprites
- Background layers (clouds, bushes)
- Obstacle management

### 5. Procedural Generation Pattern

**Random Positioning:**
```objc
CGFloat random = ((double)arc4random() / ARC4RANDOM_MAX);
CGFloat range = maximumYPosition - minimumYPosition;
CGFloat yPosition = minimumYPosition + (random * range);
```

**Safe Ranges:** Define min/max constants to ensure playability:
- Obstacle Y range: 200-380 (hardcoded in Obstacle.m:19)

### 6. Object Management Pattern

**Dynamic Spawning:**
```objc
// Add to scene and tracking array
Obstacle *obstacle = (Obstacle *)[CCBReader load:@"Obstacle"];
[obstacle setupRandomPosition];
[_physicsNode addChild:obstacle];
[_obstacles addObject:obstacle];
```

**Dynamic Removal:**
```objc
// Remove off-screen obstacles
NSMutableArray *offScreenObstacles = nil;
for (CCNode *obstacle in _obstacles) {
    CGPoint obstacleWorldPosition = [_physicsNode convertToWorldSpace:obstacle.position];
    if (obstacleWorldPosition.x < -obstacle.contentSize.width) {
        if (!offScreenObstacles) offScreenObstacles = [NSMutableArray array];
        [offScreenObstacles addObject:obstacle];
    }
}
for (CCNode *obstacle in offScreenObstacles) {
    [obstacle removeFromParent];
    [_obstacles removeObject:obstacle];
}
```

### 7. Scene Reset Pattern

**Full Scene Reload:**
```objc
- (void)restart {
    CCScene *scene = [CCBReader loadAsScene:@"MainScene"];
    [[CCDirector sharedDirector] replaceScene:scene];
}
```

**Note:** No explicit state reset needed - entire scene reloaded fresh.

### 8. Input Handling Pattern

**Touch Events:**
```objc
- (void)touchBegan:(UITouch *)touch withEvent:(UIEvent *)event {
    if (!_gameOver) {
        [_character flap];
    }
}
```

**Error Handling for Super Calls:**
```objc
@try {
    [super touchBegan:touch withEvent:event];
}
@catch(NSException* ex) {
    // Silently ignore - prevents crashes from base class
}
```

### 9. UI Update Pattern

**Direct Property Modification:**
```objc
_scoreLabel.string = [NSString stringWithFormat:@"%d", points];
_scoreLabel.visible = YES;
```

**No MVC/MVVM:** Simple direct UI updates for game simplicity.

---

## Asset Management

### Asset Pipeline

```
[SpriteBuilder Resources] (Source Assets)
         ↓
    SpriteBuilder Publishing
         ↓
  [Published-iOS/Android] (Compiled Assets)
         ↓
      Xcode Build
         ↓
    [App Bundle] (Runtime)
```

### Asset Locations

**Source Assets:**
- Path: `SpriteBuilder Resources/`
- Formats: `.ccb` (XML), `.png`, `.ccbLang`

**Published Assets:**
- iOS: `Source/Resources/Published-iOS/`
- Android: `Source/Resources/Published-Android/`
- Formats: `.ccbi` (binary), `.plist`, `.png`

**Runtime Loading:**
```objc
// CCBReader automatically searches Published-{Platform}/ directories
[CCBReader loadAsScene:@"MainScene"];  // Loads MainScene.ccbi
```

### Art Assets

**FlappyBirdArtPack Contents:**
- `background.png` - Background scenery (25.6KB)
- `bush.png` - Foreground bushes (9KB)
- `clouds.png` - Cloud layer (12.7KB)
- `fly1.png`, `fly2.png` - Character animation frames (4.6KB each)
- `ground.png` - Scrolling ground texture (7.7KB)
- `pipe_bottom.png`, `pipe_top.png` - Obstacle sprites (6.4-6.6KB)

**Resolution Scaling:**
- Auto-generated by SpriteBuilder for different device resolutions
- Configured in `FlappyBird.ccbproj` (scale factor: 2)

---

## Configuration Files

### SpriteBuilder Configuration

**File:** `FlappyBird.ccbproj` (Property List)

**Key Settings:**
- Engine: Cocos2D
- Exporter: ccbi (binary)
- Version: 1.3.6
- Publishing Directories:
  - iOS: `Source/Resources/Published-iOS`
  - Android: `Source/Resources/Published-Android`
- Resource Paths: `Packages/SpriteBuilder Resources.sbpack`
- Auto-Scale Factor: 2

### Cocos2D Configuration

**File:** `Source/Resources/Published-iOS/configCocos2d.plist`

**Key Settings:**
- Screen Mode: `CCScreenModeFlexible`
- Default Orientation: Portrait
- Tablet Scaling: 2x enabled
- Fixed Update Interval: 60 FPS

### iOS Configuration

**File:** `Source/Resources/Info.plist`

**Key Settings:**
- Bundle ID: `com.apportable.${PRODUCT_NAME}`
- Required Device Capabilities: `accelerometer`, `opengles-2`
- Supported Orientations:
  - iPhone: Portrait only
  - iPad: Landscape Left/Right
- Status Bar: Hidden
- Launch Images: Multiple resolutions supported

### Apportable Configuration (Android)

**File:** `FlappyBird.approj/configuration.json`

**Key Settings:**
- Format Version: 2
- Default Target: FlappyBird (Release)
- Required Features: OpenGL ES 2.0
- ICU Config: "normal"

---

## Common Tasks for AI Assistants

### Task 1: Modifying Game Difficulty

**Files to Edit:**
- `Source/MainScene.m` - Adjust spawn timing, scroll speed
- `Source/Obstacle.m` - Modify Y position range, gap size
- `Source/Character.m` - Change flap impulse strength

**Example: Increase Scroll Speed**
```objc
// In MainScene.m update: method
CGFloat scrollSpeed = 80.0 * delta;  // Increase from default
```

**Example: Adjust Obstacle Gap**
```objc
// In Obstacle.ccb scene (SpriteBuilder)
// Adjust vertical spacing between _topPipe and _bottomPipe
```

### Task 2: Adding New Visual Elements

**Workflow:**
1. Add PNG asset to `SpriteBuilder Resources/FlappyBirdArtPack/`
2. Open `MainScene.ccb` in SpriteBuilder
3. Drag asset into scene, position as needed
4. Configure physics properties if needed
5. Publish in SpriteBuilder
6. If code interaction needed, add `@property` in MainScene.h and connect in SpriteBuilder

### Task 3: Implementing New Game Mechanics

**Example: Power-Up System**

1. **Create Power-Up Entity:**
   ```objc
   // Source/PowerUp.h/m
   @interface PowerUp : CCNode
   @property (nonatomic, assign) PowerUpType type;
   @end
   ```

2. **Design Visual in SpriteBuilder:**
   - Create `PowerUp.ccb` scene
   - Add sprite, configure physics (sensor)
   - Set collision type: `"powerup"`

3. **Add Collision Handling:**
   ```objc
   // In MainScene.m
   -(BOOL)ccPhysicsCollisionBegin:(CCPhysicsCollisionPair*)pair
                        character:(CCSprite*)character
                          powerup:(PowerUp*)powerup {
       [self applyPowerUp:powerup];
       [powerup removeFromParent];
       return NO;
   }
   ```

4. **Spawn Logic:**
   ```objc
   // In MainScene.m update:
   if (/* spawn condition */) {
       PowerUp *powerup = [CCBReader load:@"PowerUp"];
       [_physicsNode addChild:powerup];
   }
   ```

### Task 4: Debugging Physics Issues

**Enable Physics Debug Drawing:**
```objc
// In MainScene.m didLoadFromCCB
_physicsNode.debugDraw = YES;
```

**Check Collision Types:**
```objc
// Log collision events
NSLog(@"Collision: %@ <-> %@", pair.collisionTypeA, pair.collisionTypeB);
```

**Common Issues:**
- **Character falls through ground:** Check collision type matches
- **Collisions not triggering:** Ensure collision delegate set on physics node
- **Weird physics behavior:** Check physics body sensor flags

### Task 5: Modifying UI/HUD

**Files:**
- `Source/MainScene.h/m` - Score label, restart button
- `MainScene.ccb` - Visual UI layout in SpriteBuilder

**Example: Add High Score Display**
```objc
// In MainScene.h
@property (weak) CCLabelTTF *highScoreLabel;

// In MainScene.m
- (void)showScore {
    _scoreLabel.visible = YES;
    _scoreLabel.string = [NSString stringWithFormat:@"%d", points];

    int highScore = [[NSUserDefaults standardUserDefaults] integerForKey:@"highScore"];
    if (points > highScore) {
        [[NSUserDefaults standardUserDefaults] setInteger:points forKey:@"highScore"];
        highScore = points;
    }
    _highScoreLabel.string = [NSString stringWithFormat:@"Best: %d", highScore];
}
```

---

## Important Notes for AI Assistants

### What NOT to Do

❌ **Don't modify Cocos2D library files** (`Source/libs/cocos2d-iphone/`)
- These are external dependencies
- Changes will be lost on framework updates

❌ **Don't edit `.ccbi` files directly**
- These are compiled binaries
- Always edit source `.ccb` files in SpriteBuilder

❌ **Don't commit `Published-iOS/` assets to git**
- Already in `.gitignore`
- These are generated files

❌ **Don't use Swift or modern iOS APIs**
- Project uses Objective-C only
- Compatible with older iOS versions (8+)

❌ **Don't break SpriteBuilder connections**
- Properties with `@property (weak)` are connected in SpriteBuilder
- Renaming breaks connections - requires SpriteBuilder update

### What TO Do

✅ **Follow existing patterns**
- Use established conventions for consistency
- Reference existing code as examples

✅ **Test on iOS Simulator**
- Quick testing without device
- Supports iOS 8+ simulators

✅ **Use CCBReader for scene loading**
- Standard way to load SpriteBuilder scenes
- Handles asset path resolution automatically

✅ **Implement didLoadFromCCB**
- Required lifecycle hook for SpriteBuilder objects
- Initialize state, configure physics here

✅ **Use physics collision delegates**
- Proper way to handle game events
- Follow naming convention: `ccPhysicsCollisionBegin:typeA:typeB:`

✅ **Update todos and commit regularly**
- Track progress with TodoWrite tool
- Commit logical units of work

### Platform Considerations

**iOS Primary Target:**
- Test on iOS Simulator
- Portrait orientation only
- Touch input (tap to flap)

**Android Secondary (via Apportable):**
- May have rendering differences
- Limited testing recommended
- Configuration in `FlappyBird.approj/`

### Performance Considerations

- **Update Loop:** Runs at 60 FPS - keep `update:` method fast
- **Object Pooling:** Not implemented - consider for many objects
- **Memory:** Remove off-screen objects to prevent memory buildup
- **Draw Calls:** Use sprite sheets (auto-handled by SpriteBuilder)

---

## Troubleshooting

### Issue: SpriteBuilder Scenes Not Loading

**Symptoms:** App crashes with "Could not load scene" error

**Solutions:**
1. Check scene name matches exactly (case-sensitive)
2. Verify scene published to `Published-iOS/` directory
3. Ensure `configCocos2d.plist` exists in Published directory
4. Rebuild in SpriteBuilder

### Issue: Physics Not Working

**Symptoms:** Character falls through floor, collisions not detected

**Solutions:**
1. Verify physics node exists and is enabled
2. Check collision types match in both code and SpriteBuilder
3. Ensure collision delegate is set: `_physicsNode.collisionDelegate = self;`
4. Confirm physics bodies are not static when they should be dynamic

### Issue: Assets Not Appearing

**Symptoms:** Sprites invisible or showing placeholder

**Solutions:**
1. Verify assets published from SpriteBuilder
2. Check file paths in `fileLookup.plist`
3. Ensure image files in `Published-iOS/FlappyBirdArtPack/`
4. Clean build and rebuild Xcode project

### Issue: Touch Input Not Working

**Symptoms:** Taps don't trigger character flap

**Solutions:**
1. Verify `userInteractionEnabled = YES` on scene
2. Check `touchBegan:withEvent:` method implemented
3. Ensure not in game over state when testing
4. Verify method signature matches exactly

---

## Build & Deployment

### Building for iOS

```bash
# Open project in Xcode
open FlappyBird.spritebuilder/FlappyBird.xcodeproj

# Or build via command line
xcodebuild -project FlappyBird.spritebuilder/FlappyBird.xcodeproj \
           -scheme FlappyBird \
           -configuration Debug \
           -destination 'platform=iOS Simulator,name=iPhone 14'
```

### Building for Android (Apportable)

Requires Apportable SDK (separate installation):
```bash
cd FlappyBird.spritebuilder
apportable build
```

---

## Resources

### Documentation Links

- **Cocos2D 3.x API:** http://cocos2d.spritebuilder.com/docs/api/
- **SpriteBuilder Docs:** http://www.spritebuilder.com/docs (archived)
- **Chipmunk Physics:** https://chipmunk-physics.net/release/ChipmunkLatest-Docs/

### Related Files

- `README.md` - Project overview and tutorial info
- `FlappyBird.ccbproj` - SpriteBuilder project config
- `Source/Resources/Info.plist` - iOS app configuration

---

## Version History

**Current State:**
- SpriteBuilder: 1.3.6
- Cocos2D: 3.4.3
- iOS Target: 8.0+
- Last Updated: 2025-11-14

**Recent Commits:**
- `7efe6a8` - Updated Cocos2D to 3.4 & SpriteBuilder to 1.4
- `66158c4` - Fix orientation for iOS 8
- `d7137fd` - Update SpriteBuilder & Cocos2D
- `dcb1dff` - Initial commit

---

## Summary

This FlappyBird project is an excellent example of SpriteBuilder + Cocos2D game development. Key characteristics:

- **Hybrid Approach:** Visual design (SpriteBuilder) + Logic (Objective-C)
- **Physics-Based:** Realistic movement via Chipmunk physics
- **Procedural:** Infinite obstacle generation
- **Clean Architecture:** Clear separation of concerns
- **Cross-Platform:** iOS primary, Android via Apportable

**Total Codebase:** ~13 source files, ~500 lines of application logic (excluding libraries)

When working with this project, prioritize understanding the SpriteBuilder workflow and physics collision patterns. Follow established conventions and test changes in the iOS Simulator for quick iteration.
