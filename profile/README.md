We have developed a number of software tools for fNIRS and have started to expand these to data collection and real-time methods.  Rather than packaging these all within a giant repository, I have created this GitHub organization and am using this to keep the latest stable versions of this code.  

# Toolboxes
<dl>
<dd>
  
  ## [pyNIRStoolbox](https://github.com/fNIRS-Analysis-Tools/pyNIRS_toolbox)
  The Python based pyNIRStoolbox is our newest version of the NIRS-toolbox.  This package moved over most of the structure of our Matlab NIRS-toolbox into python and built these tools on top of Cedalion toolbox developed by the IBS lab.  The new python toolbox has more of a focus on user experience and tries to make much of the pipeline construction and analysis more visual.  We will be producing a series of training videos for these tools in the near future for these new tools.  

  ## [Cedalion](https://github.com/fNIRS-Analysis-Tools/cedalion)

  ## [NIRS-toolbox](https://github.com/fNIRS-Analysis-Tools/nirs-toolbox)

</dd>  
</dl>


# LSL tools 
We have also developed a new suite of tools to work with Lab Streaming Layer (LSL).  One of the steps in fNIRS analysis that often causes trouble is marking up the events in the data and these tools try to help with that.  In particular, for fNIRS analysis, we often need event marks with both onset times and durations.  However, the existing LSL marker framework (which was intended for EEG) only marks single time points.  We have developed tools and notations using JSON messaging sent through LSL to allow us to now mark bookended event blocks.  The is a viewer for LSL events in the PsychoPy LSL Plugin repo that works with all these other tools.

<dl>
  <dd>
    
  ### [PsychoPy LSL fNIRS Plugin](https://github.com/fNIRS-Analysis-Tools/pychoPy-LSL-fNIRS-plugin)
  This repo is for a plugin that can be used with PsychoPy which allows bookended messages (start and stop signals) to be sent via LSL.  This also allows metadata to be added to the messages, such as reaction time, accuracy, condition categories and sub-type labels, etc.  This plugin creates a graphical way to define event structures in PsychoPy.  Each event is tagged with a UUID code, which allows us to also send information about a particular event afterward and retrospectively add metadata to an event.  For example, adding reaction time information back to the event once the subject has repsonded.

  ### [iPhone LSL Bridge](https://github.com/fNIRS-Analysis-Tools/iPhone_LSL_BLEbridge)
  This repo is for an iPhone app that I wrote that uses the same LSL messaging as the PyschoPy plugin.  This app connects to a computer via bluetooth and uses that to send stimulus event messages.  The app allows the user to create and save task profiles, which allows them to program a set of event mark buttons or toggle buttons in the app.  In run-mode, the profile is used to send custom messages to the computer over bluetooth from the iPhone, which means that the lab assistant can freely move in the lab, walk behind the subject in gait studies, etc.  The iPhone BLE has a typical range of about 10m (although that is in ideal conditions).  The app also let's you send metadata to retrospectly add comments/metadata about events.  For example, you can use the app to mark events as "mistakenly pressed button" or to add custom text which is then logged with the event.

</dd>  
</dl>

# NIRS Recording Apps

<dl>
  <dd>
    
  ## [iOS PsychoPy Presentor](https://github.com/fNIRS-Analysis-Tools/iOS_PsychoPy)
  This is an app (work in progress) that allows us to run a PsychoPy Java script file (created in PsychoPy Builder and then copy/pasted on the the iPad or iPhone).  The app doubles as a data collection tool for a MUSE-ATHENA or MENDI-NIRS device, which allows us to both present a custom task on an iPad and collect (and analyze in realtime) the evoked brain signals from fNIRS.  This is a work in progress and most of the code/methods have not been fully validated yet.

  ## [iPhone fNIRS RecordIR](https://github.com/fNIRS-Analysis-Tools/iPhone-fNIRS-RecordIR)
  This is an iPhone app that allows the participant to collect their own brain signals using a MUSE or Mendi NIRS device.  This app has a few cognitive tasks as well as some "Somanetics syle" baseline StO2 assessments using the multi-distance fNIRS sensors.  This code remains largely scientifically unvalidated and is a work-in-progress.

  </dd>
</dl>

