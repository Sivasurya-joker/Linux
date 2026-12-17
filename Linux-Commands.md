--------------------------------------------------linux_Commands----------------------------------------------------- 

1.Directroy commands :

	whoami	 - username [your name]
	who 	 - logged in user 
	id 	 - Display the user and groups ID.
	group	 - Shows grps of current user. 
	pwd	 - current location.
	ls 	 - list files.
	cd 	 - change directory.
	cd folder- enter a diectory.
	cd..     - move to inital location (home)
	cd ~     - go to home directory.
	tree     - Display directory sturcture.


2.File commends :

	mkdir		 - create a directory.
	mkdir folder     - create a empty directory.
	rmdir folder	 - remove a empty directory.
	touch		 - crate files.
	rm   		 - remove files.

3.Listing Files :

	ls   - List files.
	ls - l - details of files.
	ls - a - show hidden files.

4.Nano Editor :

	nano flaie name - open and crate a file 

	cltr + 0 - save the file 

	enter  - confirm the filename 

	cltr + x - exit

5.Copy , move , and rename :

	cp file.txt file_1.txt - copy a file .

	mv file_1.txt file_2.txt - Rename a file.

	mv file.txt folder/ - Move a file.

6.Search Commands :

	find , -name "file.txt" - Search a file.

	grep "hello" file.txt - Search for text  in the file.

	which python3 - find the  commend location 

7.Permission Commands :

	ls -l - Viwe file permission 

	chmod +X file.sh - Give execute permission 

	chmod 644 file.txt - Set Read/Write permission for owners and read only for others.

8. Process Management :

	ps - shoow run proces
 
	top - monitor running process
 
	pgrep firefox -  find process Id by name

	kill PID  - Stop a process using its PID.

9.File viweing  Commands : 

	head file.txt	 - Display first 10 lines .

	tail file.txt	 - Display last 10 lines.

	tail -f file.txt - Monitor new line in a file. 

	less file.txt 	- Viwe file page by page. 

	wc file.txt   	- Count lines , words and charaters.
	
	cat file.txt    - Display file content.

	grep"hello" file.txt - 
10.Network Commands:

	ping google.com  - CHecks netwoks connectivity.

	ip addr - Shows the Ip address informantion.

	hostnaem - show the computer name.
	
	curl https://example.com - Fetch content.
	
	wget https:// example.com - Download a file. 

11. Packages Cmds:

	sudo apt update			 - refresh package lists.

	sudo apt upgrade 	 	 - upgrade installed packages.

	sudo apt install package name 	 - install software.

	sudo apt remove package name	 - remove  software.

	sudo passwd username		 - change another user's password.

	apt search packages_name 	 - search for packages.
-------------------------------------------------------------------------------------------------------------
