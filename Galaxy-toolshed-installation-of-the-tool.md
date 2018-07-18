1. Git clone Galaxy by following instructions [here](https://galaxyproject.org/admin/get-galaxy/).
2. cd </path/to/galaxy>
3. Configure Galaxy (config/galaxy.yml) with settings below:
   1. admin_users: <your email_id>
   2. conda_prefix: </valid/path/>
   3. conda_auto_install: true
   4. conda_auto_init: true
4. Run Galaxy:
    `sh run.sh`
5. Register and login with your admin email id used in config/galaxy.yml as below:
![Register](imgs/register.png)
6. Go to the Admin tab on the top panel
7. Select Install new tools and select Galaxy Test Tool Shed
![New_tools](imgs/new_tools.png)
8. Search for ctat_metagenomics and install it
![install](imgs/ctat_metagenomics_install.png)
9. Similarly install ctat_centrifuge_indexes_data_manager
![install_dm](imgs/ctat_metagenomics_dm.png)
10. Next download to ctat_metagenomics data resource on your server/machine, click on Local Data (under Admin Tab). Under Data Manager Tools select CTAT metagenomics annotations Data Manager and fill the form as below (this may take a while):
![dm](imgs/ctat_meta_dm_install.png)
11. If install and download was a success then upload fasta/fastq files using the Get Data tool. Some test data is available here.
12. Run the ctat-metagenomics tool, leave all settings to default and select required genome. 