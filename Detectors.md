### Current detector files
* adsc.py
* adsc_q315.py
* dectris_pilatus6m.py
* mar.py
* redis_monitor.py
* rayonix_mx300.py
* rayonix_mx300hs.py
* necat_adsc_q315.py
* necat_adsc_q315_test.py
* sercat_rayonix_mx300.py
* sercat_rayonix_mx300hs.py

### How detector files work in RAPD

### What's in detector files

### How to make your own detector file

### Where are the detector files?
Detector files currently exist in two different locations in the src directory.
* `src/detectors` Contains subdirectories by manufacturer. Currently, detector files must be in a subdirectory of `src/detectors` to be properly recognized by RAPD.
* `src/sites/detectors` Contains site-specific detector files. Currently, detector files must be in `src/sites/detectors` to be properly recognized by RAPD.