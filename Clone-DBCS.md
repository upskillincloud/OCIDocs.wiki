Clone of Database

Source Database: testDB
DB Size = 24 Tb

For remote clone: Open_link parameter to 4
for Local clone: Db_files parameter to 2048

## 5 TB Dbsystem clone took 59 Min.
## 5Tb local clone took 3.5 Hrs
## 5Tb remote clone took 3.5 hrs

![image](https://github.com/user-attachments/assets/ea3e991b-dd3c-43fb-9b07-11b1e564d837)

![image](https://github.com/user-attachments/assets/c1c56336-0528-40ba-b753-2c727d7af438)


# Clone:

## Step1:  Click on “clone”

![image](https://github.com/user-attachments/assets/9fdae047-c308-4ae9-b8ee-6009519df4f8)


### Choose the compartment and DB name

![image](https://github.com/user-attachments/assets/135b0364-5c0e-42bc-9280-49b4e3451999)


### Upload the SSH key

![image](https://github.com/user-attachments/assets/143e92b9-1809-450f-bdd6-cfd3733a1f3f)


### Choose the License option and Network option

![image](https://github.com/user-attachments/assets/25989472-e80b-4955-88d0-ba8be844d9c3)


### Maintain the Private IP if required

![image](https://github.com/user-attachments/assets/f38b985b-961a-45f2-a2be-55edbe4b41a2)


### Update the diagnostic option as required

![image](https://github.com/user-attachments/assets/d1ddf520-6782-4323-bbf3-463a0739fa9c)


### Update the Cloned Database details

![image](https://github.com/user-attachments/assets/ec77df22-136a-461f-9c00-e35c10a5d4ba)


### Click on “Clone DB system”

![image](https://github.com/user-attachments/assets/a29032dd-d4cb-4a1d-af41-1c5a427e4e89)


Start Time = 15:47 AST

![image](https://github.com/user-attachments/assets/d2d6305a-1e6f-4b6e-bbc7-783b52955471)




```
alter pluggable database pdbnew close immediate;
alter pluggable database pdbnew rename global_name to pdbrename;





sudo su - 

su - mysql -c "/opt/oracle/mysql_compact/mysql-shell/bin/mysqlsh root@localhost:3306/metastore"
\sql
show tables;
SET FOREIGN_KEY_CHECKS = 0;
truncate pdbstatusinfo;
truncate PDBDetailsSync_pdbStatusInfo;
\quit

systemctl restart initdcsagent

su - mysql -c "/opt/oracle/mysql_compact/mysql-shell/bin/mysqlsh root@localhost:3306/metastore"
\sql
show tables;
select * from pdbstatusinfo;
select * from PDBDetailsSync_pdbStatusInfo;
\quit


dbcli list-database
dbcli list-pdbs -i 1234e5-ere2323-345reer
dbcli list-pdbs-details --dbid 1234e5-ere2323-345reer
vi /opt/oracle/dcs/log/dcs-agent-debug.0.0.log
```
