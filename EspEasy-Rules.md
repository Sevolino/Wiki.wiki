on SwitchUp do
  gpio,14,1
  gpio,16,1
  gpio,14,0
  timerSet 1,60
endon

on SwitchDown do
  gpio,14,1
  gpio,16,0
  gpio,14,0
  timerSet 1,60
endon

on SwitchUp#Switch=0 do 
  gpio,14,1
  gpio,16,1
  gpio,14,0
  timerSet 1,60
endon

on SwitchDown#Switch=0 do
  gpio,14,1
  gpio,16,0
  gpio,14,0
  timerSet 1,60
endon

on Rules#Timer=1 do
  gpio,14,1 // close valve
  gpio,16,1
endon

