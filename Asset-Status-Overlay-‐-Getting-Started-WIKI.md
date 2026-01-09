Welcome to the Asset-Status-Overlay wiki!

<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/52ab3e8b-4842-4b2f-af67-3bee7a47c9cc" />

<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/fced3302-b6d4-444a-97b7-6c6d81bf8cef" />

**Quick Links:** [FAQ](https://github.com/ianistor/Asset-Status-Overlay/wiki/Frequently-Asked-Question) | [Bug Reporting](https://github.com/ianistor/Asset-Status-Overlay/blob/main/report_bug_process.md) | [Feature Request](https://github.com/ianistor/Asset-Status-Overlay/blob/main/feature_request_process.md) | [Fab Link](https://fab.com/s/d783d916db7e)

# Overview

The Asset Status Overlay plugin adds visual status indicators to assets in the Unreal Editor's Content Browser and also comes with a level debug vizualization to see those statuses as color overlays. It allows content creators and teams to track the production status of assets through customizable text overlays that appear directly on asset thumbnails.
![ViewportStatusDebug](https://github.com/user-attachments/assets/aa4eeacc-d7d0-4977-9fba-f4740a6c6de3)


# Installation
Enable the plugin in Edit → Plugins → Editor → Asset Status Overlay

# Configuration
In Project Settings → Asset Status Overlay
You have access to customize the following:

<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/5138766c-914c-4aa9-8cb6-fb6be15034c2" />

# Features
## Thumbnail Overlay (text on thumbnail)
* Customizable status labels with colors
* Configurable font size for overlays

<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/610f5290-5fe8-4d1a-a953-b395addd09ae" />  

## Metadata/Status Management
* Status persistence via asset metadata  
* Quick actor status assignation in Content Browser via context menu
<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/6c077a69-4da3-41ed-9956-8b5b71218cee" />

* Bulk assign status / or removal is supported
* Quick status removal via context menu
 
<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/4393e30d-bbcc-49ec-b65b-e86a24c53188" />

* Quick actor status assigning from level selection
<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/330b8844-3b39-4c66-885c-554996d30ed6" />

![setStatusContextOp-ezgif com-optimize](https://github.com/user-attachments/assets/4f0fc80a-b192-41c2-9ad2-d1b7914fb614)

## Level Visualization
* Level Viewport Status Visualisation for both actor status and material status

<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/dfa40971-0b93-40a2-90c8-8eeb940c8dc9" />

! Considering the actor overlay is done on actor level when it comes to multiple materials the overlay does an average of all material statuses colors.

<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/4cc05bac-efd8-40fb-a7fe-619490011a96" />

# Tips and best practices

* To refresh thumbnail overlay display: Change folders and come back or refresh the Content Browser view style (this will force the thumbnail overlay to refresh)
![refreshCB](https://github.com/user-attachments/assets/f694fbc9-8de6-4733-a673-12e3a1988f8c)

* Establish consistent status naming conventions
* Use distinct colors for different status levels
* Update statuses as assets progress through pipeline
* Configure status options before wide team usage 


# Technical Details

Status is stored as "AssetStatus" metadata tag
No additional files or databases required
Clean removal via metadata tag deletion

# Requirements
Unreal Engine 5.6 and 5.7 (Tested only on these two)
Editor Scripting Utilities plugin (auto-enabled)





 
 