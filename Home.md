Welcome to the file_master_online wiki!

**Install VirtualEnv**

`virtualenv myenv`

**Install requirements.txt**

`pip install -r requirements.txt`

**Dump db**

`./dump_local_data db`

## NOTE
modificare l'user del DB per permettere il dump ed il load

autenticarsi come utente POSTGRES

`sudo -u postgres psql`

`postgres=# CREATE ROLE galasso SUPERUSER;`

`postgres=# ALTER DATABASE alfamaster OWNER TO galasso;`

`postgres=# ALTER ROLE "galasso" WITH LOGIN;`