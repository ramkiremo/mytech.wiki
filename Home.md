Ansible_Intrw_quetions:

http://tekslate.com/ansible-interview-questions/

1)What are the Advantages of Ansible?

   -Agent-less

   -Verylow overhead

   -Good performance
   
2) How Ansible Works?

There are many similar automation tools available like Puppet, Capistrano, Chef, Salt, Space Walk etc, but Ansible categorize into two types of server:
controlling machines and nodes.

The controlling machine, where Ansible is installed and Nodes are managed by this controlling machine over SSH. The location of nodes are specified by
controlling machine through its inventory.

The controlling machine (Ansible) deploys modules to nodes using SSH protocol and these modules are stored temporarily on remote nodes and communicate
with the Ansible machine through a JSON connection over the standard output.



Ansible is agent-less, that means no need of any agent installation on remote nodes, so it means there are no any background daemons or programs are
executing for Ansible, when it’s not managing any nodes.

Ansible can handle 100’s of nodes from a single system over SSH connection and the entire operation can be handled and executed by one single command
‘ansible’. But, in some cases, where you required to execute multiple commands for a deployment, here we can build playbooks.

Playbooks are bunch of commands which can perform multiple tasks and each playbooks are in YAML file format.


3) What is a playbook?
    where you required to execute multiple commands for a deployment, here we can build playbooks

4) In which language Ansible is developed?

   Ansible is developed by Python language.
   
5)How do I access shell environment variables?

     If you just need to access existing variables, use the ‘env’ lookup plugin. For example, to access the value of the HOME environment variable on
	 management machine:

     ---
     # ...
     vars:
        local_home: "{{ lookup('env','HOME') }}"
     If you need to set environment variables, see the Advanced Playbooks section about environments.

     Ansible 1.4 will also make remote environment variables available via facts in the ‘ansible_env’ variable:

{{ ansible_env.SOME_VARIABLE }}
 
6) What is Ansible Role?

     Ansible can interact with configured clients from the command line with the ansible command, and how you can automate configuration with playbooks run through the ansible-playbook command.

     The first step in creating a role is creating its directory structure. To create the base directory structure, we’re going to use a tool bundled
	 with Ansible called ansible-galaxy:

     $ ansible-galaxy init azavea.packer
       azavea.packer was created successfully
     That command will create an azavea.packer directory with the following structure:

├── README.md
├── defaults
│ └── main.yml
├── files
├── handlers
│ └── main.yml
├── meta
│ └── main.yml
├── tasks
│ └── main.yml
├── templates
└── vars
└── main.yml

Can you please explain the Components of  a Role:
=================================================
1) Defaults:  Data about the role/application. Default variables

2) Files:  put the files here. Files will then be copied on remote machines. 

3) Handlers : Tasks which are based on some actions. Triggers.  Example: In case my httpd.conf changes, it should trigger service restart.

4) Meta     : Information about the role, author, supported patforms etc , dependencies , if any. 
5) Vars     :vars and defaults house variables, but variables in vars have a higher priority, which means that they are more difficult to override. Variables 
             in defaults have the lowest priority of any variables available, which means they’re easy to override
			 
6) tasks   : Core logic or code. Installing package, copying files etc 
7) Templates = similar to files except that templates support dynamic files. Jinja2 - template language


7) How to syntaxt errors of a playbook?
   Testing
   Use the --syntax-check and -list-tasks options, plus the dummy inventory file to do a full syntax check, including all includes roles and task files:

   ansible-playbook --syntax-check --list-tasks -i tests/ansible_hosts ./example-playbook.yml