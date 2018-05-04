# FAQ
## What does EDR stand for?
Ed’s Didn’t Rebuy plugin ;) ED Recon is the original meaning.

## What is Cobra Kai?
[Cobra Kai](https://inara.cz/wing/2035/) is a group of cmdrs whose goal is to protect non-combatants and disrupt the players who are on the "wrong side" of the law. Our main focus is on Community Goals, but we perform our duties at other places in the Galaxy as well.

## How does EDR work?
EDR is composed of a plugin and a server.

The EDR plugin relies on the events sent by EDMC whenever an update is made to the Player Journal. This allows EDR to understand where you are and what is happening.

The EDR server provides insights to bounty hunters and law enforcers: where the action is, who committed a crime, where wanted cmdrs are, etc. It also provides the evidence required to adjust a cmdr’s karma and warn other players accordingly.

## Which platforms are supported by EDR?
Windows at the moment. On Mac OS X, the overlay will not work.

## Which game modes are supported by EDR?
EDR only works when you play in Open. It does not send anything when you play in Solo or Private. As a consequence, it will not warn you when you play in Private (and Solo but that would be ridicule in itself ;D).

## What information does EDR collect?
Currently, the following information is collected:

 - traffic information: EDR sends a blip whenever you meet another cmdr, or when a cmdr signals their presence through comms.
 - crimes information: EDR sends a crime report for interdictions and death. It currently does not report stations rams, stray shots and other events without casualties.
 - player status: EDR sends a blip whenever your location changes.

## My antivirus blocked the execution of EDMCOverlay.exe What's going on?
EDR relies on EDMCOverlay to show you information in-game. It's an overlay made for EDMC plugins. I've fixed an issue with scaling, you can [check the code if you want](https://github.com/lekeno/EDMCOverlay). I also [got it scanned by popular antivirus engines](https://www.virustotal.com/#/file/7c6194f7df06f746d1ed076deb63429da837dd2719e888e534f40860e052e61a/detection) and none of them found it to be a threat. Recommendations:
 1. Scan EDMCOverlay.exe and file a bug if it's flagged as a threat by your antivirus software.
 2. Run EDMCOverlay.exe once, and if your antivirus complains, tell it that the file is fine.
 3. Relaunch EDMC.

## The overlay layout is a bit off-centered. Can I tweak it?
Yes. You can change the layout by editing the igm_config.ini file in config/ and test with the ```!overlay``` command (after re-launching EDR). Read the instructions in config/igm_config.ini.

## Can I turn off the audio cues?
Yes. You have 2 options.

 - With EDMC, in File > settings, click on EDR and disable the audio feedback option.
 - With the in-game comms, send the following commands:
   - !audiocue off : to disable the audio feedback
   - !audiocue on : to enable the audio feedback

## The audio cues are too loud.
Send !audiocue soft on local/wing/... chat to pick a softer set of sound. To revert: !audiocue loud.

## How does EDR decide to warn about a cmdr?
The server gives EDR a cmdr profile which contains a karma value. The karma value has been set for a small set of cmdr who have been known to behave as outlaws.

## EDR didn’t warn me about cmdr X. Why?
Dynamic karma is still a work in progress. Early take is that there isn't enough information in the player journal. In the meantime, mark them as outlaws (```#! <cmdrname>```) if they attacked you for no legal reason, i.e. you weren't wanted nor pledged to an enemy power. 

## EDR wrongly called out cmdr X as an outlaw / …
Mark them as neutral with ```#= <cmdrname>```.

## EDR’s status displays the status of my friends. Is this information sent as well?
No. The plugin only keeps track of your friends locally. This information is used to determine if a direct message is to one of your friend or a stranger. In the latter case, the plugin can infer that the stranger is in the same location as you are and can report a blip. In the former case, your friend could be anywhere in space so the plugin does not report a blip.

## Does EDR send the content of text comms?
No. EDR has no interest in the content of text comms. It would also be a lot of data to deal with.

## Does this repository contains all the files and dependencies?
No. It doesn't include the configuration info (e.g. API keys, hosts).

# Known bugs
## The overlay stays on top when I switch away from Elite.
This is a known issue with [EDMC Overlay](https://github.com/inorton/EDMCOverlay). The author is aware of it. In the meantime, switch back to Elite and wait until the overlay disappear.

## The audio cue stutters when multiple warnings are sent at once.
The audio cue implementation is a bit simplistic. It shouldn’t occur too often though.
