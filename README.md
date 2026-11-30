
<p align="center">
  <img src="https://i.imgur.com/kOg2ZDB.png" alt="logo" />
</p>  
<br>


<p align="center">  A ChromeOS installer for enabling sudo in crosh natively. Requires Developer Mode. </p><br> <br> <br>

Please try `shell --isolated` before this tool, and see if `sudo` works in the isolated shell! <br>
Open Crosh shell (ctrl-alt-t), enter `shell`, copy paste, and run: 
<br>

<pre>bash <(curl -s "https://raw.githubusercontent.com/shadowed1/sudoCrosh/main/sudocrosh_downloader.sh?$(date +%s)")</pre>

<br>


<br>
<br>

<p align="center">
  <img src="https://i.imgur.com/mrUgSLN.png" alt="logo" />
</p> 



<br>

*Each time ChromeOS is updated these changes are reverted*. To re-enable:
1) log in as root in VT-2 and run: <br>
`bash /usr/local/sudocrosh` <br>
2) Run step 1, reboot and re-run above command.
3) Run step 2 and reboot. sudo will be re-enabled. <br>

__Credits:__

Original Guide: https://gist.github.com/velzie/a5088c9ade6ec4d35435b9826b45d7a3 <br>
Created by velzie: https://github.com/velzie <br>
GUI inspired by CRAP: https://github.com/chrultrabook/crap <br>
Update Commands based on: https://github.com/jay0lee/cros-scripts/blob/master/disable_cros_updates.sh <br>

