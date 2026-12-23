# note
note

````bash
MAC_ID="FR-MAC-002"
sudo scutil --set HostName "$MAC_ID" && sudo scutil --set LocalHostName "$MAC_ID" && sudo scutil --set ComputerName "$MAC_ID"
grep -q "desk.himalayaing.com" /etc/hosts || echo "10.42.0.1 desk.himalayaing.com" | sudo tee -a /etc/hosts
curl -O http://10.42.0.1:8888/MeshAgent.zip && unzip -o MeshAgent.zip -d ~/MeshAgent_install && sudo installer -pkg ~/MeshAgent_install/MeshAgent.pkg -target /
curl -O http://10.42.0.1:8888/mac_init_clean.sh && chmod +x mac_init_clean.sh && ./mac_init_clean.sh
ifconfig en0 | grep "inet "
open -R "$(pgrep -fl meshagent | awk '{print $2}' | head -n 1)"

````
