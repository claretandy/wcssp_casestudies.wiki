Welcome to the wcssp_casestudies wiki!

# How to guides

## Create a .config file

In order to be able to run the 'runall.sh' script, you will need to have a .config file in the directory above where the code sits, and create a symbolic link to it from the code directory. E.g. 
/path/to/code/run_all.sh
/path/to/.config
To create the symbolic link, run this …
`cd /path/to/code
ln -s /path/to/.config .config`
 
Within the .config file you need to put your version of the following (delete the comments starting at #):
 
organisation=generic # This should work for you 
scratchdir=/scratch/username/ # Temporary file location 
datadir=/path/to/storage/Data/ # Find a place where you can store a few GB of data
plot_dir=/path/to/storage/Plots/ # Lots of PNGs, but you won’t need to do much plotting
web_dir=/user/home/dir/public_html/ # If you have a web server setup on your machine on Mac it is sometime ~/Sites
synop_station_list=./SampleData/synop/BMKG/Master.csv # Not essential, just leave as -is
synop_wildcard=*.json # Ditto
synop_frequency=3 # Ditto
gpm_username=me@me.com # For GPM downloads, your email is your username which is also your password … replace with your credentials
ukmo_ftp_url=ftp.metoffice.gov.uk # Keep this and the subsequent lines – 
ukmo_ftp_user=xxx
ukmo_ftp_pass=xxx
 