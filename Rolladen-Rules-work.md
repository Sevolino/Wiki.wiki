###Rolladen Küche

on SwitchDown do  
  gpio,13,1 // AC off    
  timerSet 1,1 // wait 1s  
endon  

on Rules#Timer=1 do  
  gpio,12,0 // Relay down  
  gpio,13,0 // AC=on   
  timerSet 3,30  
endon  

on SwitchUp do  
  gpio,13,1 // AC off  
  timerSet 2,1  
endon  

on Rules#Timer=2 do  
  gpio,12,1 // change duration  
  gpio,13,0 // AC on  
  timerSet 3,30  
endon  

on Rules#Timer=3 do  
  gpio,13,1   
  gpio,12,1  
endon  

on SwitchStop do  
  gpio,13,1   
  gpio,12,1  
endon  

on SwitchDown2 do  
  gpio,5,1 // AC off  
  timerSet 4,1 // wait 1s  
endon  

on Rules#Timer=4 do  
  gpio,4,1 // Relay down  
  gpio,5,0 // AC=on   
  timerSet 6,20  
endon  

on SwitchUp2 do  
  gpio,5,1 // AC off  
  timerSet 5,1  
endon  
 
on Rules#Timer=5 do  
  gpio,4,0 // change duration  
  gpio,5,0 // AC on  
  timerSet 6,20  
endon´  
 
on Rules#Timer=6 do  
  gpio,5,1   
  gpio,4,1  
endon  

on SwitchStop2 do  
  gpio,5,1   
  gpio,4,1  
endon  
