---
- host: all
  become: yes
  tasks:
# To Check the status of the discovery agent..
   - name: check the status of agent
     command: /etc/init.d/ddmi.agent status
# To stop the discovery agent.
   - name: To stop the agent
     command: /etc/init.d/ddmi.agent stop
# To remove the directories beloging Discovery agent using the file module..
   - name: Removing Agent directories
     file:
      path: "{{ item }}"
      state: absent
     with_items:
     - /opt/DDMIagent
     - /var/DDMIdata  
     - /etc/init.d/ddmi.agent
# To delete the user using which is using for Discovery agent.
   - name: ucmdbu user removal
     ansible.builtin.user:
        name: ucmdbu
        state: "absent"
        remove: true
  # To validate the directories post uninstall the Discovery agent.. ( We can see this while executing the playbook)
   - name: Check the directories   
  command: "{{ item }}"
  register: output
  with_items:
     - ls -ld /opt/DDMIagent
     - ls -ld /var/DDMIdata 
     - ls -ld /etc/init.d/ddmi.agent
     - /etc/init.d/ddmi.agent status
     - netstat -pan |grep 2738

     - name: Validation
       debug: 
        var=Validation.stdout
