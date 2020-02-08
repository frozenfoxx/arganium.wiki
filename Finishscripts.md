A _finishscript_ is a script that may be executed upon completion of a game of Arganium.  It is an optional component that can be set up using the `arganium/gloom/setup`script or specified manually as part of an input YAML configuration.  If it is not desired, simply leave as `null`.
 
# Specifications
Finishscripts, when executed by Gloom, will receive the following arguments:

> --total #{total} --time #{time} --par #{par} --kills #{kills} --secrets #{secrets} --challenges #{challenges}

They are described as follows:
* __total:__  score total (integer).
* __time:__  time in seconds to complete the level (integer).
* __par:__  par time to complete the level (integer).
* __kills:__  number of demons killed (integer).
* __secrets:__  number of secrets found (integer).
* __challenges:__  score for all completed challenges (integer).
