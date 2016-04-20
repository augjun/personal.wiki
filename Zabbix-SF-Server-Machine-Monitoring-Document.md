Zabbix SF Server Machine Monitoring - SF1-LBZBX701;

Contents
Zabbix SF Server Machine Monitoring - SF1-LBZBX701;
Agent Installation Steps
Agent Install
Zabbix Configuration
Creating a Host Group
Cloning a Template
Adding a Host
Custom Templates
Macros
Agent Installation Steps
Agent Install

The agent install files are here - \\sf1-wgers206\data\zabbix 

 To install, simply run the bat file as an administrator (choose x86 if not a 64bit system). Installer compatible with all OS's.
  


 It will install in seconds (it's very quick!). Check it works by looking at the service on the machine, it will be running a "Zabbix Agent"


 


 Done! In future, puppet or something may handle this. The basic manifest would look like this, though this example is unparamaterized for simplicity;

package { "Zabbix Aent":source => '\\sf1-wgopsh203\e$\software\Zabbix\zabbix_agent-2.4.7.1_x64.msi', ensure => '2.4.7.1', install_options => [ "HOSTNAME=%COMPUTERNAME%", "SERVER=sf1-lbzbx701", "RMTCMD=1",
"SERVERACTIVE=sf1-lbzbx701", "/qn", ], }

 

 
Zabbix Configuration

Login to Zabbix - http://sf1-lbzbx701/zabbix/index.php


 


 I have performed these steps already, but so it is possible to see how the server is in it's current state I recorded the process. It can be amended for new templates/groups etc…
Creating a Host Group

We should add some host groups before adding actualy hosts. This is very simple, Configuration then Host Groups and Create Host Group

 

 


 Call it Windows Servers and click Add (ignore the right hand pane, we won't add anything to it yet). Don't add any templates to it, we will create one next. This group will hold ALL windows servers regardless of where they are located. It is our base group to hold all the windows systems in one place for easy management.
 
Cloning a Template

Zabbix comes with many built-in templates. The problem is they are too comprehensive for normal use. We will copy the existing template and then change the parameters to be simpler, less aggressive and data hungry. We will create a Windows Base template that can be used on any machine and monitor basic items like CPU usage, free memory, disk space etc….
Go to Configuration and then Templates and then click Template OS Windows


 Click Full Clone at the bottom

Simply change the name to CT_OS_Windows (CT = Custom Template) and click Add at the bottom


 We can now edit the Items on this to be sensible. Each item is something being monitored. We want to change them all to be as follows. Simply click the item name and edit the item. Or, select multiple items and mass update them as shown


 You can then click the relevant part and update many items in one go.


 Fore reference, these are the current settings. Basically, active agent checking and changed update times to be mostly every 2.5 minutes.


 The reason for using Zabbix Agent (Active) is below. From the Zabbix Performance Tuning book by Packt Publishing.

The default templates released with Zabbix sources don't use active items. Why? It's too simple and obvious: active items are not so simple to configure. They are not "plug-and-play". Passive items are "plug-and-play", and that is better for new Zabbix users to get to know about Zabbix's features.

Let's think a little about data gathering using the Zabbix agent (with active or passive items). When we are trying to gather some data using the Zabbix agent, we can choose between the Zabbix agent and Zabbix agent (active) item types. Each one has its pros and cons.

Let's say that you have 1,000 hosts and each host has 10 passive items for gathering data. In this scenario, the Zabbix server will manage a 10,000 item queue.

Let's say you have 1,000 hosts and each host has 10 active items for gathering data. In this scenario, the Zabbix server will send a 10 item queue to each host.

Of course, it is cheaper to let each Zabbix agent manage a little queue with 10 items than let a Zabbix server manage a huge queue with 10,000 items.

Another goal of active items is to create a buffer on the Zabbix agent side before sending the values to the Zabbix server. In this way, we'll have a lower number of TCP connections. The network managers will thank you for this.

The active agent buffer is very useful in the event of network errors. Your gathered values aren't lost, as in the case of passive items, but the agent will retry to send them.

 
Adding a Host

Now we have a base template for Windows machines, we need a system to monitor. Choose to create a host from Configuration and then Hosts


 Add in the host details.

VERY IMPORTANT – For Active Checks to work the Host Name in the field must exactly match the actual hostname of the machine (echo $HOSTNAME%) in name and case. Otherwise, when the system being monitored sends its data to the Zabbix server, the server will not realise that this is the machine the data belongs to, as the names won't match, and the data will be refused. This name has to be unique in zabbix for this to work also (this should always be the case however as AD won't allow duplicate computer names to exist).

Note, add the Agent Interface name as the fully qualified name just as best practice. Also, choose DNS as the monitoring type. It is much less likely the machine name will change, but the IP address could. The downside of this is that if the DNS server goes offline we will get many host down alerts as zabbix will not be able to reach the systems. Hopefully this won't happen, and if it did we would obviously know as every system in the domain would break with it.


 We also need to link the host to our CT_Windows_OS template for monitoring. This applies the template to the host, what the template monitors is applied to this machine.


 Choose CT_OS_Windows and click Select


 Click the small Add to move it into Linked Templates above


 We can now click Add


 The machine is now monitored! Check in Monitoring and Graphs. Then choose the group, host and metric to see.
Custom Templates

We can import templates from the zabbix share website - https://share.zabbix.com
I have imported the following;

Template
	

Notes

https://share.zabbix.com/databases/microsoft-sql-server/sql-server-2005-2012-multi-instance
	

Handles default instances and up to 9 named instances, clustered and non clustered instances. Define user macros {$SQL1} to {$SQL9} with your SQL Server Instance names, import the template, and add hosts to it!

https://share.zabbix.com/cat-app/web-servers/template-windows-2008-r2-iis-server
	

Monitors IIS on Windows Servers

 
	

 

 
	

 


To import a template simply go to Configuration -> Templates and click Import


 Choose the file and import it


 The template should appear (somewhere!), rename to something you prefer and use as you would any other template. Don't be afraid to disable any monitored items or and update intervals etc… This should be a base item. Inidividual machines can override any setting the default template has. So disabled items can be enabled and update intervals changed. Go for a broad base first that suits 99% of systems as much as possible.
Macros

Macros are variables we can assign to hosts in order to override a default value in a template or a trigger. For example, most SQL servers have the instance called MSSQLSERVER but some are custom. We would define a custom Macro with the host to ensure the correct value is passed. THIS IS CASE SENSITIVE!!

	typeperf –qx | findstr "mystring_value"


 Then test it works using something like below.

	typeperf "\SQLServer:Buffer Manager\Database pages"


 In Zabbix we can add this item to monitor a performance counter (Database Pages);

 


 And in the host add this Macro. Done!


 We can add sensible default in the template so that most machines work without having to do this, but it is a very good way of keeping tempaltes flexible and almost a requirement for non-standard items.
SSL Checks

We can do SSL checks on websites to monitor when the page expires. This is very useful to know as it can be easily forgotten! The link below explains the process.

http://www.zabbix.org/wiki/Docs/howto/ssl_certificate_check


We will use the shell script. Simply copy to the zabbix machine external scripts folder (in the zabbix_server.conf file) and run like this;

	sudo cp Zext_ssl_cert.sh /usr/lib/zabbix/externalscripts 


Check the file has world readable permissions. It was not have by default so zabbix could not read it

	rwxr-x--. 1 root root 1.7K Jan 20 05:41 zext_ssl_cert.sh
	sudo chmod 775 zext_ssl_cert.sh

 


Then import the template into Zabbix using the normal method.

ENSURE THE ITEM CHECKING THE CORRECT FILENAME! THE ITEM CHECK ITSELF MAY BE DIFFERENT!