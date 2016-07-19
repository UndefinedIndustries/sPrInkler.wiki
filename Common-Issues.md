===Wont run python scripts?

   in /etc/sudoers add these two lines

   www-data        ALL=(ALL) NOPASSWD: python location/of/install/lib/on.py

   www-data        ALL=(ALL) NOPASSWD: python location/of/install/lib/off.py
 
 Where location/of/install/ is where you installed the sPrInkler repo.