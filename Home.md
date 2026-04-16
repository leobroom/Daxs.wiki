## How to Get Started

### Step 1: Install Daxs

* Open Rhino 
* launch the Package Manager via "_Packagemanager" command inside the Rhino commandline.
* Search for "Daxs", install the plugin
* Restart Rhino once the installation is complete.

**Alternative:**
* Download it via [food4rhino](https://www.food4rhino.com/en/app/daxs)

### Step 2: Connect your gamepad

* First, make sure your gamepad is already connected to your PC. You can check this in your **_Bluetooth & devices_** settings in Windows if you are using a wireless controller.

### Step 3: Start navigating

* After starting Rhino, turn on your gamepad.
* That should be enough to get control of the currently selected viewport.

In some cases, especially right after Rhino starts, you may need to click once into the viewport with your mouse before controller navigation becomes active.

After that, it should work normally.

And that is it.

# Documentation

## Toolbar
<img src="https://raw.githubusercontent.com/leobroom/Daxs/main/Resources/Wiki/Daxs_Toolbar.png" alt="Daxs Toolbar" width="200">

### <img src="https://raw.githubusercontent.com/leobroom/Daxs/main/Resources/StartStop.png" alt="Daxs Start/Stop" width="24"> Start/Stop Daxs Runtime

Starts or stops the Daxs Runtime. The default is, that Daxs is running automatically after a Rhino Instance started.<br/>
You can turn this off inside the Daxs Settings -> Settings -> General -> [ ] Autostart

### <img src="https://raw.githubusercontent.com/leobroom/Daxs/main/Resources/Settings.png" alt="Daxs Settings" width="24"> Daxs Settings
<img src="https://raw.githubusercontent.com/leobroom/Daxs/main/Resources/Wiki/Daxs_Settings.png" alt="Daxs Toolbar" width="200"><br/>
Global Settings for the Daxs Plugin. 

### Input
#### Input Response
| Name  | Description |
| ------------- | ------------- |
| YawSensitivity  |   |
| PitchSensitivity  |   |
| InvertY-axis  |   |
| Deadzone|   |
| FlySpeed|   |
| WalkSpeed|   |
| ElevateSpeed|   |
| FlySpeedFactor |   |
| WalkSpeedFactor |   |

#### Input Layout

comming soon...

### Settings
#### General
#### HUD
#### WalkMode
#### Lens+-
### Custom
comming soon...
### About
About the Autor and Licence of the Daxs plugin 

---
### <img src="https://raw.githubusercontent.com/leobroom/Daxs/main/Resources/fly.png" alt="Daxs Fly Mode" width="24"> Daxs Fly Mode
<img src="https://raw.githubusercontent.com/leobroom/Daxs/main/Resources/Wiki/Daxs_FlyMode2.gif" alt="Daxs Fly Mode" width="450">

Fly through your model
### <img src="https://raw.githubusercontent.com/leobroom/Daxs/main/Resources/Walk.png" alt="Daxs Walk Mode" width="24"> Daxs Walk Mode
<img src="https://raw.githubusercontent.com/leobroom/Daxs/main/Resources/Wiki/Daxs_WalkMode2.gif" alt="Daxs Flywalk Mode" width="450">

Walk through your model, or a plane - depending if a navigation mesh is selected. (first-person view)

### <img src="https://raw.githubusercontent.com/leobroom/Daxs/main/Resources/SetCollision.png" alt="Daxs SetNavigationMesh" width="24"> Daxs SetNavigationMesh
Set a Navigation Mesh for the Walk Mode.
_**CAUTION**_ Pick a mesh with a low vertice count - A Rule of thumb is less then 10.000 vertices. Once picked, a reference guid is saved inside the Rhino file.

## Change Log
[Go to Change Log](https://github.com/leobroom/Daxs/wiki/Changelog)

## Performance

Please note that Rhino, while moving the viewport, reduces the render quality in render mode. Daxs **can not do that (right now). So your GPU need to work more.

Minimum requirements to run Daxs smoothly in render mode should be around a GeForce 2060 - depending of course the complexity of the model, the choice of render materials and your screen/viewport resolution.

Please try to minimize the size of the navigation mesh as much as possible. As a rule of thumb it should have under 10000 vertices. Think about that the plugin does multiple times each second a mesh-ray intersection.