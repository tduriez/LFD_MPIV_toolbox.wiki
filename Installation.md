## 1- Clone / Download the repository.

- Use git: 

`git clone https://github.com/tduriez/LFD_MPIV_toolbox.git` 

- Or [download](https://github.com/tduriez/LFD_MPIV_toolbox/archive/master.zip) a zip file. Then, unzip the full folder.

## 2- Add the LFD_MPIV_Tollbox folder to matlab's path:

- Add the route to the toolbox to the path:
`> addpath('/path/to/the/parent/folder/LFD_MPIV_Toolbox')`
- Save the path
`> savepath`

## 3- Check your installation.

- If you have cxd files:
`LFD_MPIV_Commandline('/path/to/your/cxd/file.cxd')`
- Otherwise, download the test directory, adn run:
`LFD_MPIV_Commandline('LFD_MPIV_Toolbox_test.cxd')`




