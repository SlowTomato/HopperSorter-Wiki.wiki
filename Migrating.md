
# v2.x.x to v3.x.x
If you were using v2.x.x and want to upgrade to v3.x.x. There are steps you **MUST** follow in order to keep the player's data.

1. Ensure you are at the latest version of v2 installed on your server.
2. execute `/hs export data`
3. Backup the whole `HopperSorter` folder
4. Install latest version of v3 and restart your server
5. Read the output from the HopperSorter when it is updating the configuration files.
    * You will need to change the slot number for the GUI item if you see the output below in your console
        > X in Y.yml has been set to 0 due to the size of inventory is smaller than the default value
6. Once the plugin shows `Finished loading data`, type `/hs import data.json confirm`
    * Note: If you were using `YAML` as database, you will need to change to other type of database in the config.yml
        ```yaml
        database:
          type: SQLITE # or MYSQL
        
        # other configuration....
        ````
7. If your server is using a skyblock plugin (SuperiorSkyblock/BentoBox), remember to execute `/hs recalc *`
8. Enjoy v3!

