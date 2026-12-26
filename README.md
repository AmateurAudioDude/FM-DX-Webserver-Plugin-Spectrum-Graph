# Spectrum Graph plugin for FM-DX Webserver

This plugin scans the FM radio band in under 1.5 seconds, then displayed in a spectrum window.  
Installed on hundreds of FM-DX Webservers worldwide.

![spectrum_graph](https://github.com/user-attachments/assets/1dc91573-ffb1-414e-a3de-cd204422a40c)

## Instructions

* [Download the latest zip file](https://github.com/AmateurAudioDude/FM-DX-Webserver-Plugin-Spectrum-Graph/archive/refs/heads/main.zip)
* Extract `SpectrumGraph` folder, and `SpectrumGraph.js` to **FM-DX Webserver** `plugins` folder
* Restart **FM-DX Webserver** if required
* Login to **Adminstrator Panel** and enable plugin
* Restart **FM-DX Webserver** again if required
* Configuration options accessed via admin Settings button

> [!IMPORTANT]
> For full compatibility, **TEF668X radio** requires **TEF6686_ESP32 v2.20.9** or newer firmware, available from the [FMDX.org Discord server](https://discord.gg/ZAVNdS74mC), [PE5PVB's GitHub](https://github.com/PE5PVB/TEF6686_ESP32), or alternatively, download my latest personal fork [here](https://github.com/AmateurAudioDude/TEF6686_ESP32/releases). It is strongly recommended that TEF radios with older firmware be updated for optimal performance.

> [!NOTE]
> 
> To configure **Progressive Scan**, see the [**Progressive Scan wiki**](https://github.com/AmateurAudioDude/FM-DX-Webserver-Plugin-Spectrum-Graph/wiki/Progressive-Scan)

> [!TIP]
>
> Wanting to set up a **Si4732 ATS Mini Pocket Receiver**? See the [**Si4732 ATS Mini Radio Receiver wiki**](https://github.com/AmateurAudioDude/FM-DX-Webserver-Plugin-Spectrum-Graph/wiki/Si4732-ATS-Mini-Radio-Receiver)

v1.6.1
------
* "Hide Extra Buttons" can now show the buttons on mouse hover
* Faster "Open on Page Load"
* Compatibility with unlocked TEF668X modules up to 327.1 MHz
* Fixed buttons looking clipped during the fade in Firefox
* Minor fixes

v1.6.0
------
* Added Hold Peaks markers to show signal changes
* Added Increases/Decreases options in the Settings menu
* Added Tooltip to show dB change from held peaks
* Fixed accidental taps near the graph buttons retuning
* Fixed graph getting stuck after connecting mid-scan
* Fixed settings menu flickering when toggling options
* Tuned-frequency highlight can match bandwidth (credit to ODX)
* Band switches can update the graph (credit to ODX)
* Scans follow the live server tuning limits (credit to ODX)
* Improved 'Enhanced Tuning' plugin integration

v1.5.1
------
* Added XDR filter widths
* Added Si47XX filter widths, step warning and scan time estimates
* Added unsupported bandwidth warning
* Added 'Send Both Bandwidth Commands' option
* Added 'Disable HF Scanning' option
* Fixed 'Auto' bandwidth setting

v1.5.0
------
* Added Progressive Scan, graph updates live as a scan sweeps
* Added right-click menu overhaul with Language, Settings and About submenus
* Added "Open on Page Load", "Hide Extra Buttons" and "Color Style" settings
* Added admin settings page control of most client-side settings
* Added Custom Ranges table editor with estimated scan times
* Added settings page notices for Progressive Scan problems and available updates
* Fixed graph not recovering after a server restart until the page was reloaded
* Improved mobile menu and tooltip behaviour
* Minor fixes

v1.4.1
------
* Improve background blur and graph padding
* Fix for S-units/unknown units compatibility
* Minor fixes

v1.4.0
------
* Added LW, MW, SW and OIRT band support with supported firmware (thanks to @Overland-DX and @HyperDX)
* Added admin settings page
* Axis labels shown in kHz for LW/MW bands
* Axis label alignment corrected for narrow scan ranges
* Scroll wheel respects MW 9/10 kHz step preference
* Minor fixes

v1.3.0
------
* Added mouse right-click option to mark frequencies on graph
* Added option to show notice for outdated scans
* Added language menu accessible by right-clicking the icon
* Added animated notification while scan is active
* Added `pluginSpectrumGraph.js` option to select from various colour schemes
* Added `SpectrumGraph.json` option to configure custom frequency range scans
* Fixed scan button not working for admins when server was locked
* Fixed graph not appearing during slow page load
* Minor visual changes

v1.2.7
------
* Added `pluginSpectrumGraph.js` option to correct inconsistent signal-peak tooltips caused by FM and 50 kHz scan steps
* Reduced unnecessary startup time when using antenna switch
* Relocated `fmLowerLimit` to `SpectrumGraph.json` config file
* Minor visual fixes

v1.2.6
------
* Added noise floor value to bottom-left corner of graph (click to show/hide)
* Added notice for incomplete scans and initialisation errors
* Improved `aria-label` attributes
* Improved handling of blocking scan attempts below 64 MHz
* Improved handling of Signal Meter plugin integration
* Minor visual changes
* Minor 'Move Above Signal Graph' fixes

v1.2.5
------
* Fixed blurry gridlines
* Fixed displaying values below 0 dBf
* Added button to show spectrum graph above signal graph if screen space allows
* Fix for FM-DX Webserver v1.3.7 compatibility issue
* Minor fixes

v1.2.4
------
* Spectrum Graph matches canvas container size

v1.2.3
------
* Minor visual improvements and fixes

v1.2.2
------
* Minor fixes

v1.2.1
------
* Fixed compatibility issues with FM-DX Webserver v1.3.5
* Added visual animation effects
* Minor fixes

v1.2.0
------
* Added 'Hold' button
* Implementation of Scanner plugin code by Highpoint
* Minor visual fixes and changes

v1.1.7
------
* Added `SpectrumGraph.json` option to display incomplete/invalid data
* Changed handling of incomplete data

v1.1.6
------
* Added mouse click to tune option
* Relocated JSON data to reduce FM-DX Webserver excessive data usage

v1.1.5
------
* Slight graph height increase
* Graph width adjusts dynamically
* Fixed graph not loading on page load for servers using a subpath

v1.1.4
------
* Added 'Auto Baseline' button
* Repositioned graph peak
* Reduced browser CPU usage on mouse movement

v1.1.3
------
* Added frequency marker decimal round off setting
* Fixed signal unit not being displayed in some cases
* Minor visual tweaks

v1.1.2
------
* Added bandwidth setting
* Backend TEF module/radio firmware detection for bandwidth setting
* Improved startup antenna sequence
* Minor bug fixes

v1.1.1
------
* Improved handling of incomplete scans
* Minor visual improvements

v1.1.0
------
* Individual band scans stored for each antenna
* Signal unit matches user preference
* Missing options in `SpectrumGraph.json` are automatically added
* Fixed backend code that was sending commands multiple times

v1.0.0
------
* Official release

<details>
  <summary>BETA history</summary>

v1.0.0b10
------
* Added tooltips
* Backend code improvements

v1.0.0b9
--------
* Fixed webpage movement while using mouse scroll wheel
* Fixed tooltip element alignment

v1.0.0b8
--------
* Added fixed/dynamic vertical graph button
* Added ability to use mouse scroll wheel to tune
* Fixed tooltip causing scrollbars

v1.0.0b7
--------
* Added user configurable graph smoothing option
* Added retry delay option to configuration
* Added check for update option
* Configured plugin to not open while signal graph is hidden
* Minor visual fixes

v1.0.0b6
--------
* Added configuration file
* Visual improvements and fixes

v1.0.0b5
--------
* Create graph on page load if data exists
* Minor fixes

v1.0.0b4
--------
* Fixed slight flicker that might occur

v1.0.0b3
--------
* Added configurable graph smoothing option

v1.0.0b2
--------
* Graph output fix for TEF radio firmware

v1.0.0b1
--------
* First beta release

</details>
