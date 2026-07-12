ansible_master
ansible_server1
ansible_server2


ansible_master

sudo apt update
sudo apt install ansible -y

Save private key in ansible server 
cd .ssh
vim ansible_key

cd 


sudo ssh -i ~/.ssh/ansible_key ubuntu@publicipofserver1
exit 

mkdir ansible
cd ansible
vim hosts 

[servers]
server1 ansible_host= 
server2 ansible_host= 

[all:vars]
ansible_python_interpreter=/usr/bin/python3

esc:wq 

ansible-inventory --list -y -i /home/ubuntu/ansible/hosts

ansible all -m ping -i /home/ubuntu/ansible/hosts --private-key=~/.ssh/ansible_key


cd .. 

chmod 700 ~/.ssh
chmod 600 ~/.ssh/ansible_key

ansible all -m ping -i /home/ubuntu/ansible/hosts --private-key=~/.ssh/ansible_key

ansible all -a "free -h" -i /home/ubuntu/ansible/hosts --private-key=~/.ssh/ansible_key

ansible all -a "uptime" -i /home/ubuntu/ansible/hosts --private-key=~/.ssh/ansible_key



 





